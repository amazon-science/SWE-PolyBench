# apolloconfig__apollo-4464

Local evaluation result: unresolved.

Submitted patch SHA-256: `51632f2ae41c7bd5042d221c0041474fcc9c75d67fbb099d0ea125ade799ef58`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; grep -rliE "UserService|UserPO|UserInfoController|user-manage|UserManage" --include=* . --exclude-dir=.git --exclude-dir=target | head -80; head -60 CHANGES.md
~~~

**Result 1**

~~~
exit code 0, 0.5s
63c16c11 Fix test case NamespaceServiceTest.testFindNamespace() (#4491)
42724717 fix: Fixed overwrite JSON type configuration being empty (#4486)
4a61fcbb add new pmc member
0f7dc800 Optimize performance of '/apps/{appId}/envs/{env}/clusters/{clusterName}/namespaces' interface queries (#4473)
aaa35619 feature(openapi): Add a new API to load items with pagination (#4468)
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/BeanUtils.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ClusterController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceBranchController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ReleaseController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ItemController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/service/ConsumerService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserInfoHolder.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcAuthenticationSuccessEventListener.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcUserInfoHolder.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/configuration/AuthConfiguration.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/ldap/LdapUserService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/defaultimpl/DefaultUserService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/emailbuilder/ConfigPublishEmailBuilder.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/FavoriteService.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AdditionalUserInfoEnrichServiceImpl.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/PermissionController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java
./apollo-portal/src/main/resources/static/index.html
./apollo-portal/src/main/resources/static/app.html
./apollo-portal/src/main/resources/static/cluster.html
./apollo-portal/src/main/resources/static/views/common/nav.html
./apollo-portal/src/main/resources/static/system-role-manage.html
./apollo-portal/src/main/resources/static/config_export.html
./apollo-portal/src/main/resources/static/config/diff.html
./apollo-portal/src/main/resources/static/config/sync.html
./apollo-portal/src/main/resources/static/config/history.html
./apollo-portal/src/main/resources/static/server_config.html
./apollo-portal/src/main/resources/static/open/manage.html
./apollo-portal/src/main/resources/static/open/add-consumer.html
./apollo-portal/src/main/resources/static/namespace.html
./apollo-portal/src/main/resources/static/user-manage.html
./apollo-portal/src/main/resources/static/config.html
./apollo-portal/src/main/resources/static/namespace/role.html
./apollo-portal/src/main/resources/static/app/access_key.html
./apollo-portal/src/main/resources/static/app/setting.html
./apollo-portal/src/main/resources/static/scripts/services/UserService.js
./apollo-portal/src/main/resources/static/scripts/directive/import-namespace-modal-directive.js
./apollo-portal/src/main/resources/static/scripts/directive/directive.js
./apollo-portal/src/main/resources/static/scripts/directive/delete-namespace-modal-directive.js
./apollo-portal/src/main/resources/static/scripts/directive/namespace-panel-directive.js
./apollo-portal/src/main/resources/static/scripts/controller/role/SystemRoleController.js
./apollo-portal/src/main/resources/static/scripts/controller/role/NamespaceRoleController.js
./apollo-portal/src/main/resources/static/scripts/controller/config/ConfigNamespaceController.js
./apollo-portal/src/main/resources/static/scripts/controller/config/ConfigBaseInfoController.js
./apollo-portal/src/main/resources/static/scripts/controller/AccessKeyController.js
./apollo-portal/src/main/resources/static/scripts/controller/AppController.js
./apollo-portal/src/main/resources/static/scripts/controller/UserController.js
./apollo-portal/src/main/resources/static/scripts/controller/IndexController.js
./apollo-portal/src/main/resources/static/delete_app_cluster_namespace.html
./apollo-portal/src/main/resources/static/i18n/zh-CN.json
./apollo-portal/src/main/resources/static/i18n/en.json
./apollo-portal/src/main/resources/static/system_info.html
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/AppControllerTest.java
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service/ConsumerServiceTest.java
./apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java
./docs/en/development/portal-how-to-implement-user-login-function.md
./docs/zh/development/portal-how-to-implement-user-login-function.md
Changes by Version
==================
Release Notes.

Apollo 2.1.0

------------------
* [Add a config adjust the property source overriden behavior](https://github.com/apolloconfig/apollo/pull/4409)
* [feat(apollo-client): the spi of config service load balancer client](https://github.com/apolloconfig/apollo/pull/4394)
* [add cat-client as optional dependency](https://github.com/apolloconfig/apollo/pull/4414)
* [refactor Functions class with lambda](https://github.com/apolloconfig/apollo/pull/4419)
* [fix:occur a 400 error request when openapi key's parameter contain "a[0]"](https://github.com/apolloconfig/apollo/pull/4424)
* [Upgrade mysql-connector-java version to fix possible transaction rollback failure issue](https://github.com/apolloconfig/apollo/pull/4425)
* [Remove database migration tool Flyway](https://github.com/apolloconfig/apollo/pull/4361)
* [Optimize Spring-Security Firewall Deny Request Response 400](https://github.com/apolloconfig/apollo/pull/4428)
* [Optimize the UI experience of open platform authorization management](https://github.com/apolloconfig/apollo/pull/4436)
* [Allow users to associate multiple public namespaces at a time](https://github.com/apolloconfig/apollo/pull/4437)
* [Move apollo-demo, scripts/docker-quick-start and scripts/apollo-on-kubernetes out of main repository](https://github.com/apolloconfig/apollo/pull/4440)
* [Add search key when comparing Configuration items](https://github.com/apolloconfig/apollo/pull/4459)
* [Optimize performance of '/apps/{appId}/envs/{env}/clusters/{clusterName}/namespaces' interface queries](https://github.com/apolloconfig/apollo/pull/4473)
* [Add a new API to load items with pagination](https://github.com/apolloconfig/apollo/pull/4468)
* [fix(#4474):'openjdk:8-jre-alpine' potentially causing wrong number of cpu cores](https://github.com/apolloconfig/apollo/pull/4475)
* [fix(#4483):Fixed overwrite JSON type configuration being empty](https://github.com/apolloconfig/apollo/pull/4486)
------------------
All issues and pull requests are [here](https://github.com/apolloconfig/apollo/milestone/11?closed=1)

~~~

#### 2. bash

~~~
cd /testbed/apollo-portal/src/main; cat java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java java/com/ctrip/framework/apollo/portal/spi/UserService.java java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java java/com/ctrip/framework/apollo/portal/repository/UserRepository.java; cat java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java; cat resources/static/user-manage.html resources/static/scripts/controller/UserController.js resources/static/scripts/services/UserService.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
/*
 * Copyright 2022 Apollo Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
package com.ctrip.framework.apollo.portal.controller;

import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.core.utils.StringUtils;
import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;
import com.ctrip.framework.apollo.portal.entity.po.UserPO;
import com.ctrip.framework.apollo.portal.spi.LogoutHandler;
import com.ctrip.framework.apollo.portal.spi.UserInfoHolder;
import com.ctrip.framework.apollo.portal.spi.UserService;
import com.ctrip.framework.apollo.portal.spi.springsecurity.SpringSecurityUserService;
import com.ctrip.framework.apollo.portal.util.checker.AuthUserPasswordChecker;
import com.ctrip.framework.apollo.portal.util.checker.CheckResult;
import java.io.IOException;
import java.util.List;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class UserInfoController {

  private final UserInfoHolder userInfoHolder;
  private final LogoutHandler logoutHandler;
  private final UserService userService;
  private final AuthUserPasswordChecker passwordChecker;

  public UserInfoController(
      final UserInfoHolder userInfoHolder,
      final LogoutHandler logoutHandler,
      final UserService userService,
      final AuthUserPasswordChecker passwordChecker) {
    this.userInfoHolder = userInfoHolder;
    this.logoutHandler = logoutHandler;
    this.userService = userService;
    this.passwordChecker = passwordChecker;
  }

  @PreAuthorize(value = "@permissionValidator.isSuperAdmin()")
  @PostMapping("/users")
  public void createOrUpdateUser(@RequestBody UserPO user) {
    if (StringUtils.isContainEmpty(user.getUsername(), user.getPassword())) {
      throw new BadRequestException("Username and password can not be empty.");
    }

    CheckResult pwdCheckRes = passwordChecker.checkWeakPassword(user.getPassword());
    if (!pwdCheckRes.isSuccess()) {
      throw new BadRequestException(pwdCheckRes.getMessage());
    }

    if (userService instanceof SpringSecurityUserService) {
      ((SpringSecurityUserService) userService).createOrUpdate(user);
    } else {
      throw new UnsupportedOperationException("Create or update user operation is unsupported");
    }
  }

  @GetMapping("/user")
  public UserInfo getCurrentUserName() {
    return userInfoHolder.getUser();
  }

  @GetMapping("/user/logout")
  public void logout(HttpServletRequest request, HttpServletResponse response) throws IOException {
    logoutHandler.logout(request, response);
  }

  @GetMapping("/users")
  public List<UserInfo> searchUsersByKeyword(@RequestParam(value = "keyword") String keyword,
      @RequestParam(value = "offset", defaultValue = "0") int offset,
      @RequestParam(value = "limit", defaultValue = "10") int limit) {
    return userService.searchUsers(keyword, offset, limit);
  }

  @GetMapping("/users/{userId}")
  public UserInfo getUserByUserId(@PathVariable String userId) {
    return userService.findByUserId(userId);
  }

}
/*
 * Copyright 2022 Apollo Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
package com.ctrip.framework.apollo.portal.spi;

import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;

import java.util.List;

/**
 * @author Jason Song([email removed])
 */
public interface UserService {
  List<UserInfo> searchUsers(String keyword, int offset, int limit);

  UserInfo findByUserId(String userId);

  List<UserInfo> findByUserIds(List<String> userIds);

}
/*
 * Copyright 2022 Apollo Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
package com.ctrip.framework.apollo.portal.entity.po;

import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

/**
 * @author lepdou 2017-04-08
 */
@Entity
@Table(name = "Users")
public class
...[9933 characters omitted]...
nav>
    <div class="container-fluid apollo-container" ng-controller="UserController">
        <div class="col-md-8 col-md-offset-2 panel">
            <section class="panel-body" ng-show="isRootUser">
                <div class="row">
                    <header class="panel-heading">
                        {{'UserMange.Title' | translate }}
                        <small>
                            {{'UserMange.TitleTips' | translate }}
                        </small>
                    </header>
                    <form class="form-horizontal panel-body" name="appForm"
                          valdr-type="App" ng-submit="createOrUpdateUser()">
                        <div class="form-group" valdr-form-group>
                            <label class="col-sm-2 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                {{'UserMange.UserName' | translate }}
                            </label>
                            <div class="col-sm-5">
                                <input type="text" class="form-control" name="username" ng-model="user.username">
                                <small>{{'UserMange.UserNameTips' | translate }}</small>
                            </div>
                        </div>
                        <div class="form-group" valdr-form-group>
                            <label class="col-sm-2 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                {{'UserMange.UserDisplayName' | translate }}
                            </label>
                            <div class="col-sm-5">
                                <input type="text" class="form-control" name="userDisplayName" ng-model="user.userDisplayName">
                            </div>
                        </div>
                        <div class="form-group" valdr-form-group>
                            <label class="col-sm-2 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                {{'UserMange.Pwd' | translate }}
                            </label>
                            <div class="col-sm-5">
                                <input type="text" class="form-control" name="password" ng-model="user.password">
                            </div>
                        </div>
                        <div class="form-group" valdr-form-group>
                            <label class="col-sm-2 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                {{'UserMange.Email' | translate }}
                            </label>
                            <div class="col-sm-5">
                                <input type="text" class="form-control" name="password" ng-model="user.email">
                            </div>
                        </div>

                        <div class="form-group">
                            <div class="col-sm-offset-2 col-sm-9">

                                <button type="submit" class="btn btn-primary"
                                    ng-disabled="appForm.$invalid || submitBtnDisabled">{{'Common.Submit' | translate }}
                                </button>
                            </div>
                        </div>
                    </form>
                </div>
            </section>
            <section class="panel-body text-center" ng-if="!isRootUser">
                <h4>{{'Common.IsRootUser' | translate }}</h4>
            </section>
        </div>
    </div>

    <div ng-include="'views/common/footer.html'"></div>

    <!--angular-->
    <script src="vendor/angular/angular.min.js"></script>
    <script src="vendor/angular/angular-resource.min.js"></script>
    <script src="vendor/angular/angular-toastr-1.4.1.tpls.min.js"></script>
    <script src="vendor/angular/loading-bar.min.js"></script>
    <script src="vendor/angular/angular-cookies.min.js"></script>

    <script src="vendor/angular/angular-translate.2.18.1/angular-translate.min.js"></script>
    <script src="vendor/angular/angular-translate.2.18.1/angular-translate-loader-static-files.min.js"></script>
    <script src="vendor/angular/angular-translate.2.18.1/angular-translate-storage-cookie.min.js"></script>

    <!-- jquery.js -->
    <script src="vendor/jquery.min.js" type="text/javascript"></script>
    <script src="vendor/select2/select2.min.js" type="text/javascript"></script>

    <!-- bootstrap.js -->
    <script src="vendor/bootstrap/js/bootstrap.min.js" type="text/javascript"></script>

    <!--valdr-->
    <script src="vendor/valdr/valdr.min.js" type="text/javascript"></script>
    <script src="vendor/valdr/valdr-message.min.js" type="text/javascript"></script>

    <script type="application/javascript" src="scripts/app.js"></script>
    <script type="application/javascript" src="scripts/services/AppService.js"></script>
    <script type="application/javascript" src="scripts/services/EnvService.js"></script>
    <script type="application/javascript" src="scripts/services/UserService.js"></script>
    <script type="application/javascript" src="scripts/services/CommonService.js"></script>
    <script type="application/javascript" src="scripts/AppUtils.js"></script>
    <script type="application/javascript" src="scripts/services/OrganizationService.js"></script>
    <script type="application/javascript" src="scripts/directive/directive.js"></script>
    <script type="application/javascript" src="scripts/services/PermissionService.js"></script>

    <script type="application/javascript" src="scripts/controller/UserController.js"></script>

    <script src="scripts/valdr.js" type="text/javascript"></script>
</body>

</html>/*
 * Copyright 2022 Apollo Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
user_module.controller('UserController',
    ['$scope', '$window', '$translate', 'toastr', 'AppUtil', 'UserService', 'PermissionService',
        UserController]);

function UserController($scope, $window, $translate, toastr, AppUtil, UserService, PermissionService) {

    $scope.user = {};

    initPermission();

    function initPermission() {
        PermissionService.has_root_permission()
        .then(function (result) {
            $scope.isRootUser = result.hasPermission;
        })
    }

    $scope.createOrUpdateUser = function () {
        UserService.createOrUpdateUser($scope.user).then(function (result) {
            toastr.success($translate.instant('UserMange.Created'));
        }, function (result) {
            AppUtil.showErrorMsg(result, $translate.instant('UserMange.CreateFailed'));
        })

    }
}
/*
 * Copyright 2022 Apollo Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
appService.service('UserService', ['$resource', '$q', 'AppUtil', function ($resource, $q, AppUtil) {
    var user_resource = $resource('', {}, {
        load_user: {
            method: 'GET',
            url: AppUtil.prefixPath() + '/user'
        },
        find_users: {
            method: 'GET',
            url: AppUtil.prefixPath() + '/users'
        },
        create_or_update_user: {
            method: 'POST',
            url: AppUtil.prefixPath() + '/users'
        }
    });
    return {
        load_user: function () {
            var finished = false;
            var d = $q.defer();
            user_resource.load_user({},
                                    function (result) {
                                        finished = true;
                                        d.resolve(result);
                                    },
                                    function (result) {
                                        finished = true;
                                        d.reject(result);
                                    });
            return d.promise;
        },
        find_users: function (keyword) {
            var d = $q.defer();
            user_resource.find_users({
                                         keyword: keyword
                                     },
                                     function (result) {
                                         d.resolve(result);
                                     },
                                     function (result) {
                                         d.reject(result);
                                     });
            return d.promise;
        },
        createOrUpdateUser: function (user) {
            var d = $q.defer();
            user_resource.create_or_update_user({}, user,
                                     function (result) {
                                         d.resolve(result);
                                     },
                                     function (result) {
                                         d.reject(result);
                                     });
            return d.promise;
        }
    }
}]);

~~~

#### 3. bash

~~~
cd /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal; tail -n +30 entity/po/UserPO.java;  tail -n +18 entity/bo/UserInfo.java; tail -n +17 repository/UserRepository.java; tail -n +17 spi/springsecurity/SpringSecurityUserService.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
 */
@Entity
@Table(name = "Users")
public class UserPO {

  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  @Column(name = "Id")
  private long id;
  @Column(name = "Username", nullable = false)
  private String username;
  @Column(name = "UserDisplayName", nullable = false)
  private String userDisplayName;
  @Column(name = "Password", nullable = false)
  private String password;
  @Column(name = "Email", nullable = false)
  private String email;
  @Column(name = "Enabled", nullable = false)
  private int enabled;

  public long getId() {
    return id;
  }

  public void setId(long id) {
    this.id = id;
  }

  public String getUsername() {
    return username;
  }

  public void setUsername(String username) {
    this.username = username;
  }

  public String getUserDisplayName() {
    return userDisplayName;
  }

  public void setUserDisplayName(String userDisplayName) {
    this.userDisplayName = userDisplayName;
  }

  public String getEmail() {
    return email;
  }

  public void setEmail(String email) {
    this.email = email;
  }

  public String getPassword() {
    return password;
  }

  public void setPassword(String password) {
    this.password = password;
  }

  public int getEnabled() {
    return enabled;
  }

  public void setEnabled(int enabled) {
    this.enabled = enabled;
  }

  public UserInfo toUserInfo() {
    UserInfo userInfo = new UserInfo();
    userInfo.setUserId(this.getUsername());
    userInfo.setName(this.getUserDisplayName());
    userInfo.setEmail(this.getEmail());
    return userInfo;
  }
}

public class UserInfo {

  private String userId;
  private String name;
  private String email;

  public UserInfo() {

  }

  public UserInfo(String userId) {
    this.userId = userId;
  }

  public String getUserId() {
    return userId;
  }

  public void setUserId(String userId) {
    this.userId = userId;
  }

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }

  public String getEmail() {
    return email;
  }

  public void setEmail(String email) {
    this.email = email;
  }

  @Override
  public boolean equals(Object o) {
    if (o instanceof UserInfo) {

      if (o == this){
        return true;
      }

      UserInfo anotherUser = (UserInfo) o;
      return userId.equals(anotherUser.userId);
    }
    return false;

  }
}
package com.ctrip.framework.apollo.portal.repository;

import com.ctrip.framework.apollo.portal.entity.po.UserPO;

import org.springframework.data.repository.PagingAndSortingRepository;

import java.util.List;

/**
 * @author lepdou 2017-04-08
 */
public interface UserRepository extends PagingAndSortingRepository<UserPO, Long> {

  List<UserPO> findFirst20ByEnabled(int enabled);

  List<UserPO> findByUsernameLikeAndEnabled(String username, int enabled);

  List<UserPO> findByUserDisplayNameLikeAndEnabled(String userDisplayName, int enabled);

  UserPO findByUsername(String username);

  List<UserPO> findByUsernameIn(List<String> userNames);
}
package com.ctrip.framework.apollo.portal.spi.springsecurity;

import com.ctrip.framework.apollo.core.utils.StringUtils;
import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;
import com.ctrip.framework.apollo.portal.entity.po.Authority;
import com.ctrip.framework.apollo.portal.entity.po.UserPO;
import com.ctrip.framework.apollo.portal.repository.AuthorityRepository;
import com.ctrip.framework.apollo.portal.repository.UserRepository;
import com.ctrip.framework.apollo.portal.spi.UserService;

import java.util.HashMap;
import java.util.Map;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.stream.Collectors;

/**
 * @author lepdou 2017-03-10
 */
public class SpringSecurityUserService implements UserService {

  private final PasswordEncoder passwordEncoder;

  private final UserRepository userRepository;

  private final AuthorityRepository authorityRepository;

  public SpringSecurityUserService(
      PasswordEncoder passwordEncoder,
      UserRepository userRepository,
      AuthorityRepository authorityRepository) {
    this.passwordEncoder = passwordEncoder;
    this.userRepository = userRepository;
    this.authorityRepository = authorityRepository;
  }

  @Transactional
  public void createOrUpdate(UserPO user) {
    String username = user.getUsername();
    String newPassword = passwordEncoder.encode(user.getPassword());

    UserPO managedUser = userRepository.findByUsername(username);
    if (managedUser == null) {
      user.setPassword(newPassword);
      user.setEnabled(1);
      userRepository.save(user);

      //save authorities
      Authority authority = new Authority();
      authority.setUsername(username);
      authority.setAuthority("ROLE_user");
      authorityRepository.save(authority);
    } else {
      managedUser.setPassword(newPassword);
      managedUser.setEmail(user.getEmail());
      managedUser.setUserDisplayName(user.getUserDisplayName());
      userRepository.save(managedUser);
    }
  }

  @Override
  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
    List<UserPO> users = this.findUsers(keyword);
    if (CollectionUtils.isEmpty(users)) {
      return Collections.emptyList();
    }
    return users.stream().map(UserPO::toUserInfo)
        .collect(Collectors.toList());
  }

  private List<UserPO> findUsers(String keyword) {
    if (StringUtils.isEmpty(keyword)) {
      return userRepository.findFirst20ByEnabled(1);
    }
    Map<Long, UserPO> users = new HashMap<>();
    List<UserPO> byUsername = userRepository
        .findByUsernameLikeAndEnabled("%" + keyword + "%", 1);
    List<UserPO> byUserDisplayName = userRepository
        .findByUserDisplayNameLikeAndEnabled("%" + keyword + "%", 1);
    if (!CollectionUtils.isEmpty(byUsername)) {
      for (UserPO user : byUsername) {
        users.put(user.getId(), user);
      }
    }
    if (!CollectionUtils.isEmpty(byUserDisplayName)) {
      for (UserPO user : byUserDisplayName) {
        users.put(user.getId(), user);
      }
    }
    return new ArrayList<>(users.values());
  }

  @Override
  public UserInfo findByUserId(String userId) {
    UserPO userPO = userRepository.findByUsername(userId);
    return userPO == null ? null : userPO.toUserInfo();
  }

  @Override
  public List<UserInfo> findByUserIds(List<String> userIds) {
    List<UserPO> users = userRepository.findByUsernameIn(userIds);

    if (CollectionUtils.isEmpty(users)) {
      return Collections.emptyList();
    }

    return users.stream().map(UserPO::toUserInfo).collect(Collectors.toList());
  }
}

~~~

#### 4. bash

~~~
cd /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal; tail -n +17 spi/oidc/OidcLocalUserServiceImpl.java; tail -n +17 spi/oidc/OidcLocalUserService.java; tail -n +17 spi/defaultimpl/DefaultUserService.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
package com.ctrip.framework.apollo.portal.spi.oidc;

import com.ctrip.framework.apollo.core.utils.StringUtils;
import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;
import com.ctrip.framework.apollo.portal.entity.po.UserPO;
import com.ctrip.framework.apollo.portal.repository.UserRepository;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Collections;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.crypto.password.DelegatingPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.JdbcUserDetailsManager;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;

/**
 * @author vdisk <[email removed]>
 */
public class OidcLocalUserServiceImpl implements OidcLocalUserService {

  private final Collection<? extends GrantedAuthority> authorities = Collections
      .singletonList(new SimpleGrantedAuthority("ROLE_USER"));

  private final PasswordEncoder placeholderDelegatingPasswordEncoder = new DelegatingPasswordEncoder(
      PlaceholderPasswordEncoder.ENCODING_ID, Collections
      .singletonMap(PlaceholderPasswordEncoder.ENCODING_ID, new PlaceholderPasswordEncoder()));

  private final JdbcUserDetailsManager userDetailsManager;

  private final UserRepository userRepository;

  public OidcLocalUserServiceImpl(
      JdbcUserDetailsManager userDetailsManager,
      UserRepository userRepository) {
    this.userDetailsManager = userDetailsManager;
    this.userRepository = userRepository;
  }

  @Transactional(rollbackFor = Exception.class)
  @Override
  public void createLocalUser(UserInfo newUserInfo) {
    UserDetails user = new User(newUserInfo.getUserId(),
        this.placeholderDelegatingPasswordEncoder.encode(""), authorities);
    userDetailsManager.createUser(user);
    this.updateUserInfoInternal(newUserInfo);
  }

  private void updateUserInfoInternal(UserInfo newUserInfo) {
    UserPO managedUser = userRepository.findByUsername(newUserInfo.getUserId());
    if (!StringUtils.isBlank(newUserInfo.getEmail())) {
      managedUser.setEmail(newUserInfo.getEmail());
    }
    if (!StringUtils.isBlank(newUserInfo.getName())) {
      managedUser.setUserDisplayName(newUserInfo.getName());
    }
    userRepository.save(managedUser);
  }

  @Transactional(rollbackFor = Exception.class)
  @Override
  public void updateUserInfo(UserInfo newUserInfo) {
    this.updateUserInfoInternal(newUserInfo);
  }

  @Override
  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
    List<UserPO> users = this.findUsers(keyword);
    if (CollectionUtils.isEmpty(users)) {
      return Collections.emptyList();
    }
    return users.stream().map(UserPO::toUserInfo)
        .collect(Collectors.toList());
  }

  private List<UserPO> findUsers(String keyword) {
    if (StringUtils.isEmpty(keyword)) {
      return userRepository.findFirst20ByEnabled(1);
    }
    Map<Long, UserPO> users = new HashMap<>();
    List<UserPO> byUsername = userRepository
        .findByUsernameLikeAndEnabled("%" + keyword + "%", 1);
    List<UserPO> byUserDisplayName = userRepository
        .findByUserDisplayNameLikeAndEnabled("%" + keyword + "%", 1);
    if (!CollectionUtils.isEmpty(byUsername)) {
      for (UserPO user : byUsername) {
        users.put(user.getId(), user);
      }
    }
    if (!CollectionUtils.isEmpty(byUserDisplayName)) {
      for (UserPO user : byUserDisplayName) {
        users.put(user.getId(), user);
      }
    }
    return new ArrayList<>(users.values());
  }

  @Override
  public UserInfo findByUserId(String userId) {
    UserPO userPO = userRepository.findByUsername(userId);
    return userPO == null ? null : userPO.toUserInfo();
  }

  @Override
  public List<UserInfo> findByUserIds(List<String> userIds) {
    List<UserPO> users = userRepository.findByUsernameIn(userIds);
    if (CollectionUtils.isEmpty(users)) {
      return Collections.emptyList();
    }
    return users.stream().map(UserPO::toUserInfo)
        .collect(Collectors.toList());
  }
}
package com.ctrip.framework.apollo.portal.spi.oidc;

import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;
import com.ctrip.framework.apollo.portal.spi.UserService;

/**
 * @author vdisk <[email removed]>
 */
public interface OidcLocalUserService extends UserService {

  /**
   * create local user info related to the oidc user
   *
   * @param newUserInfo the oidc user's info
   */
  void createLocalUser(UserInfo newUserInfo);

  /**
   * update user's info
   *
   * @param newUserInfo the new user's info
   */
  void updateUserInfo(UserInfo newUserInfo);
}
package com.ctrip.framework.apollo.portal.spi.defaultimpl;

import com.google.common.collect.Lists;

import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;
import com.ctrip.framework.apollo.portal.spi.UserService;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

/**
 * @author Jason Song([email removed])
 */
public class DefaultUserService implements UserService {

  @Override
  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
    return Collections.singletonList(assembleDefaultUser());
  }

  @Override
  public UserInfo findByUserId(String userId) {
    if (userId.equals("apollo")) {
      return assembleDefaultUser();
    }
    return null;
  }

  @Override
  public List<UserInfo> findByUserIds(List<String> userIds) {
    if (userIds.contains("apollo")) {
      return Lists.newArrayList(assembleDefaultUser());
    }
    return null;
  }

  private UserInfo assembleDefaultUser() {
    UserInfo defaultUser = new UserInfo();
    defaultUser.setUserId("apollo");
    defaultUser.setName("apollo");
    defaultUser.setEmail("[email removed]");

    return defaultUser;
  }
}

~~~

#### 5. bash

~~~
cd /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal; tail -n +17 spi/ldap/LdapUserService.java; grep -rnE "searchUsers|createOrUpdate\(|findByUsername|find_users|UserInfo\(|toUserInfo|setEnabled|getEnabled" /testbed --include=*.java --include=*.js --include=*.html | grep -v /target/
~~~

**Result 5**

~~~
exit code 0, 0.3s
package com.ctrip.framework.apollo.portal.spi.ldap;

import static java.util.stream.Collectors.collectingAndThen;
import static java.util.stream.Collectors.toCollection;
import static org.springframework.ldap.query.LdapQueryBuilder.query;

import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;
import com.ctrip.framework.apollo.portal.spi.UserService;
import com.ctrip.framework.apollo.portal.spi.configuration.LdapExtendProperties;
import com.ctrip.framework.apollo.portal.spi.configuration.LdapProperties;
import com.google.common.base.Strings;
import com.google.common.collect.Sets;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;
import javax.naming.directory.Attribute;
import javax.naming.ldap.LdapName;
import org.apache.commons.lang3.StringUtils;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.dao.EmptyResultDataAccessException;
import org.springframework.ldap.core.AttributesMapper;
import org.springframework.ldap.core.ContextMapper;
import org.springframework.ldap.core.DirContextAdapter;
import org.springframework.ldap.core.LdapTemplate;
import org.springframework.ldap.query.ContainerCriteria;
import org.springframework.ldap.query.SearchScope;
import org.springframework.ldap.support.LdapUtils;
import org.springframework.util.CollectionUtils;

/**
 * Ldap user spi service
 *
 * Support OpenLdap,ApacheDS,ActiveDirectory use {@link LdapTemplate} as underlying implementation
 *
 * @author xm.lin [email removed]
 * @author idefav
 * @Description ldap user service
 * @date 18-8-9 下午4:42
 */
public class LdapUserService implements UserService {

  @Autowired
  private LdapProperties ldapProperties;

  @Autowired
  private LdapExtendProperties ldapExtendProperties;

  /**
   * ldap search base
   */
  @Value("${spring.ldap.base}")
  private String base;

  /**
   * user objectClass
   */
  @Value("${ldap.mapping.objectClass}")
  private String objectClassAttrName;

  /**
   * user LoginId
   */
  @Value("${ldap.mapping.loginId}")
  private String loginIdAttrName;

  /**
   * user displayName
   */
  @Value("${ldap.mapping.userDisplayName}")
  private String userDisplayNameAttrName;

  /**
   * email
   */
  @Value("${ldap.mapping.email}")
  private String emailAttrName;

  /**
   * rdn
   */
  @Value("${ldap.mapping.rdnKey:}")
  private String rdnKey;

  /**
   * memberOf
   */
  @Value("#{'${ldap.filter.memberOf:}'.split('\\|')}")
  private String[] memberOf;

  /**
   * group search base
   */
  @Value("${ldap.group.groupBase:}")
  private String groupBase;

  /**
   * group filter eg. (&(cn=apollo-admins)(&(member=*)))
   */
  @Value("${ldap.group.groupSearch:}")
  private String groupSearch;

  /**
   * group memberShip eg. member
   */
  @Value("${ldap.group.groupMembership:}")
  private String groupMembershipAttrName;


  @Autowired
  private LdapTemplate ldapTemplate;

  private static final String MEMBER_OF_ATTR_NAME = "memberOf";
  private static final String MEMBER_UID_ATTR_NAME = "memberUid";

  /**
   * 用户信息Mapper
   */
  private final ContextMapper<UserInfo> ldapUserInfoMapper = (ctx) -> {
    DirContextAdapter contextAdapter = (DirContextAdapter) ctx;
    UserInfo userInfo = new UserInfo();
    userInfo.setUserId(contextAdapter.getStringAttribute(loginIdAttrName));
    userInfo.setName(contextAdapter.getStringAttribute(userDisplayNameAttrName));
    userInfo.setEmail(contextAdapter.getStringAttribute(emailAttrName));
    return userInfo;
  };

  /**
   * 查询条件
   */
  private ContainerCriteria ldapQueryCriteria() {
    ContainerCriteria criteria = query()
        .searchScope(SearchScope.SUBTREE)
        .where("objectClass").is(objectClassAttrName);
    if (memberOf.length > 0 && !StringUtils.isEmpty(memberOf[0])) {
      ContainerCriteria memberOfFilters = query().where(MEMBER_OF_ATTR_NAME).is(memberOf[0]);
      Arrays.stream(memberOf).skip(1)
          .forEach(filter -> memberOfFilters.or(MEMBER_OF_ATTR_NAME).is(filter));
      criteria.and(memberOfFilters);
    }
    return criteria;
  }

  /**
   * 根据entryDN查找用户信息
   *
   * @param member ldap EntryDN
   * @param userIds 用户ID列表
   */
  private UserInfo lookupUser(String member, List<String> userIds) {
    return ldapTemplate.lookup(member, (AttributesMapper<UserInfo>) attributes -> {
      UserInfo tmp = new UserInfo();
      Attribute emailAttribute = attributes.get(emailAttrName);
      if (emailAttribute != null && emailAttribute.get() != null) {
        tmp.setEmail(emailAttribute.get().toString());
      }
      Attribute loginIdAttribute = attributes.get(loginIdAttrName);
      if (loginIdAttribute != null && loginIdAttribute.get() != null) {
        tmp.setUserId(loginIdAttribute.get().toString());
      }
      Attribute userDisplayNameAttribute = attributes.get(userDisplayNameAttrName);
      if (userDisplayNameAttribute != null && userDisplayNameAttribute.get() != null) {
        tmp.setName(userDisplayNameAttribute.get().toString());
      }

      if (userIds != null) {
        if (userIds.stream().anyMatch(c -> c.equals(tmp.getUserId()))) {
          return tmp;
        }
        return null;
      }
      return tmp;

    });
  }

  private UserInfo searchUserById(String userId) {
    try {
      return ldapTemplate.searchForObject(query().where(loginIdAttrName).is(userId),
          ctx -> {
            UserInfo userInfo = new UserInfo();
            DirContextAdapter contextAdapter = (DirContextAdapter) ctx;
            userInfo.setEmail(contextAdapter.getStringAttribute(emailAttrName));
            userInfo.setName(contextAdapter.getStringAttribute(userDisplayNameAttrName));
            userInfo.setUserId(contextAdapter.getStringAttribute(loginIdAttrName));
            return userInfo;
          });
    } catch (EmptyResultDataAccessException ex) {
      // EmptyResultDataAccessException means n
...[27225 characters omitted]...
ddClass(e.state.selected?"node-selected":"").addClass(e.searchResult?"search-result":"").attr("data-nodeid",e.nodeId).attr("style",d.buildStyleOverride(e)),g=0;c-1>g;g++)f.append(d.template.indent);var h=[];if(e.nodes?(h.push("expand-icon"),h.push(e.state.expanded?d.options.collapseIcon:d.options.expandIcon)):h.push(d.options.emptyIcon),f.append(a(d.template.icon).addClass(h.join(" "))),d.options.showIcon){var h=["node-icon"];h.push(e.icon||d.options.nodeIcon),e.state.selected&&(h.pop(),h.push(e.selectedIcon||d.options.selectedIcon||e.icon||d.options.nodeIcon)),f.append(a(d.template.icon).addClass(h.join(" ")))}if(d.options.showCheckbox){var h=["check-icon"];h.push(e.state.checked?d.options.checkedIcon:d.options.uncheckedIcon),f.append(a(d.template.icon).addClass(h.join(" ")))}return f.append(d.options.enableLinks?a(d.template.link).attr("href",e.href).append(e.text):e.text),d.options.showTags&&e.tags&&a.each(e.tags,function(b,c){f.append(a(d.template.badge).append(c))}),d.$wrapper.append(f),e.nodes&&e.state.expanded&&!e.state.disabled?d.buildTree(e.nodes,c):void 0})}},g.prototype.buildStyleOverride=function(a){if(a.state.disabled)return"";var b=a.color,c=a.backColor;return this.options.highlightSelected&&a.state.selected&&(this.options.selectedColor&&(b=this.options.selectedColor),this.options.selectedBackColor&&(c=this.options.selectedBackColor)),this.options.highlightSearchResults&&a.searchResult&&!a.state.disabled&&(this.options.searchResultColor&&(b=this.options.searchResultColor),this.options.searchResultBackColor&&(c=this.options.searchResultBackColor)),"color:"+b+";background-color:"+c+";"},g.prototype.injectStyle=function(){this.options.injectStyle&&!c.getElementById(this.styleId)&&a('<style type="text/css" id="'+this.styleId+'"> '+this.buildStyle()+" </style>").appendTo("head")},g.prototype.buildStyle=function(){var a=".node-"+this.elementId+"{";return this.options.color&&(a+="color:"+this.options.color+";"),this.options.backColor&&(a+="background-color:"+this.options.backColor+";"),this.options.showBorder?this.options.borderColor&&(a+="border:1px solid "+this.options.borderColor+";"):a+="border:none;",a+="}",this.options.onhoverColor&&(a+=".node-"+this.elementId+":not(.node-disabled):hover{background-color:"+this.options.onhoverColor+";}"),this.css+a},g.prototype.template={list:'<ul class="list-group"></ul>',item:'<li class="list-group-item"></li>',indent:'<span class="indent"></span>',icon:'<span class="icon"></span>',link:'<a href="#" style="color:inherit;"></a>',badge:'<span class="badge"></span>'},g.prototype.css=".treeview .list-group-item{cursor:pointer}.treeview span.indent{margin-left:10px;margin-right:10px}.treeview span.icon{width:12px;margin-right:5px}.treeview .node-disabled{color:silver;cursor:not-allowed}",g.prototype.getNode=function(a){return this.nodes[a]},g.prototype.getParent=function(a){var b=this.identifyNode(a);return this.nodes[b.parentId]},g.prototype.getSiblings=function(a){var b=this.identifyNode(a),c=this.getParent(b),d=c?c.nodes:this.tree;return d.filter(function(a){return a.nodeId!==b.nodeId})},g.prototype.getSelected=function(){return this.findNodes("true","g","state.selected")},g.prototype.getUnselected=function(){return this.findNodes("false","g","state.selected")},g.prototype.getExpanded=function(){return this.findNodes("true","g","state.expanded")},g.prototype.getCollapsed=function(){return this.findNodes("false","g","state.expanded")},g.prototype.getChecked=function(){return this.findNodes("true","g","state.checked")},g.prototype.getUnchecked=function(){return this.findNodes("false","g","state.checked")},g.prototype.getDisabled=function(){return this.findNodes("true","g","state.disabled")},g.prototype.getEnabled=function(){return this.findNodes("false","g","state.disabled")},g.prototype.selectNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setSelectedState(a,!0,b)},this)),this.render()},g.prototype.unselectNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setSelectedState(a,!1,b)},this)),this.render()},g.prototype.toggleNodeSelected=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.toggleSelectedState(a,b)},this)),this.render()},g.prototype.collapseAll=function(b){var c=this.findNodes("true","g","state.expanded");this.forEachIdentifier(c,b,a.proxy(function(a,b){this.setExpandedState(a,!1,b)},this)),this.render()},g.prototype.collapseNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setExpandedState(a,!1,b)},this)),this.render()},g.prototype.expandAll=function(b){if(b=a.extend({},f.options,b),b&&b.levels)this.expandLevels(this.tree,b.levels,b);else{var c=this.findNodes("false","g","state.expanded");this.forEachIdentifier(c,b,a.proxy(function(a,b){this.setExpandedState(a,!0,b)},this))}this.render()},g.prototype.expandNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setExpandedState(a,!0,b),a.nodes&&b&&b.levels&&this.expandLevels(a.nodes,b.levels-1,b)},this)),this.render()},g.prototype.expandLevels=function(b,c,d){d=a.extend({},f.options,d),a.each(b,a.proxy(function(a,b){this.setExpandedState(b,c>0?!0:!1,d),b.nodes&&this.expandLevels(b.nodes,c-1,d)},this))},g.prototype.revealNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){for(var c=this.getParent(a);c;)this.setExpandedState(c,!0,b),c=this.getParent(c)},this)),this.render()},g.prototype.toggleNodeExpanded=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.toggleExpandedState(a,b)},this)),this.render()},g.prototype.checkAll=function(b){var c=this.findNodes("false","g","state.checked");this.forEachIdentifier(c,b,a.proxy(function(a,b){this.setCheckedState(a,!0,b)},this)),this.render()},g.prototype.checkNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setCheckedState(a,!0,b)},this)),this.render()},g.prototype.uncheckAll=function(b){var c=this.findNodes("true","g","state.checked");this.forEachIdentifier(c,b,a.proxy(function(a,b){this.setCheckedState(a,!1,b)},this)),this.render()},g.prototype.uncheckNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setCheckedState(a,!1,b)},this)),this.render()},g.prototype.toggleNodeChecked=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.toggleCheckedState(a,b)},this)),this.render()},g.prototype.disableAll=function(b){var c=this.findNodes("false","g","state.disabled");this.forEachIdentifier(c,b,a.proxy(function(a,b){this.setDisabledState(a,!0,b)},this)),this.render()},g.prototype.disableNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setDisabledState(a,!0,b)},this)),this.render()},g.prototype.enableAll=function(b){var c=this.findNodes("true","g","state.disabled");this.forEachIdentifier(c,b,a.proxy(function(a,b){this.setDisabledState(a,!1,b)},this)),this.render()},g.prototype.enableNode=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setDisabledState(a,!1,b)},this)),this.render()},g.prototype.toggleNodeDisabled=function(b,c){this.forEachIdentifier(b,c,a.proxy(function(a,b){this.setDisabledState(a,!a.state.disabled,b)},this)),this.render()},g.prototype.forEachIdentifier=function(b,c,d){c=a.extend({},f.options,c),b instanceof Array||(b=[b]),a.each(b,a.proxy(function(a,b){d(this.identifyNode(b),c)},this))},g.prototype.identifyNode=function(a){return"number"==typeof a?this.nodes[a]:a},g.prototype.search=function(b,c){c=a.extend({},f.searchOptions,c),this.clearSearch({render:!1});var d=[];if(b&&b.length>0){c.exactMatch&&(b="^"+b+"$");var e="g";c.ignoreCase&&(e+="i"),d=this.findNodes(b,e),a.each(d,function(a,b){b.searchResult=!0})}return c.revealResults?this.revealNode(d):this.render(),this.$element.trigger("searchComplete",a.extend(!0,{},d)),d},g.prototype.clearSearch=function(b){b=a.extend({},{render:!0},b);var c=a.each(this.findNodes("true","g","searchResult"),function(a,b){b.searchResult=!1});b.render&&this.render(),this.$element.trigger("searchCleared",a.extend(!0,{},c))},g.prototype.findNodes=function(b,c,d){c=c||"g",d=d||"text";var e=this;return a.grep(this.nodes,function(a){var f=e.getNodeValue(a,d);return"string"==typeof f?f.match(new RegExp(b,c)):void 0})},g.prototype.getNodeValue=function(a,b){var c=b.indexOf(".");if(c>0){var e=a[b.substring(0,c)],f=b.substring(c+1,b.length);return this.getNodeValue(e,f)}return a.hasOwnProperty(b)?a[b].toString():d};var h=function(a){b.console&&b.console.error(a)};a.fn[e]=function(b,c){var d;return this.each(function(){var f=a.data(this,e);"string"==typeof b?f?a.isFunction(f[b])&&"_"!==b.charAt(0)?(c instanceof Array||(c=[c]),d=f[b].apply(f,c)):h("No such method : "+b):h("Not initialized, can not call method : "+b):"boolean"==typeof b?d=f:a.data(this,e,new g(this,a.extend(!0,{},b)))}),d||this}}(jQuery,window,document);
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service/ConsumerServiceTest.java:255:    UserInfo userInfo = new UserInfo();
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/defaultImpl/RoleInitializationServiceTest.java:165:    UserInfo userInfo = new UserInfo();
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/ConfigServiceTest.java:91:    UserInfo userInfo = new UserInfo();
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/ConfigServiceTest.java:132:    UserInfo userInfo = new UserInfo();
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/ConfigServiceTest.java:164:    UserInfo userInfo = new UserInfo();
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/ConfigServiceTest.java:207:    UserInfo userInfo = new UserInfo();
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/ConfigsExportServiceTest.java:256:    UserInfo userInfo = new UserInfo();
/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/NamespaceServiceTest.java:254:    UserInfo instance = new UserInfo();

~~~

#### 6. bash

~~~
cd /testbed/apollo-portal/src; tail -n +17 test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java; ls test/java/com/ctrip/framework/apollo/portal/* | head -120; grep -rnE "UserMange|\"Common\.(IsRoot|Add|Edit|Cancel|Submit|Operation|Create|Save)" main/resources/static/i18n; ls test/resources test/resources/sql; grep -rn "Users" /testbed/scripts/sql /testbed/apollo-portal/src/test --include=*.sql | head -20; ls /testbed/scripts/sql -R | head -40; git log --oneline -8 -- main/resources/static/user-manage.html main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
~~~

**Result 6**

~~~
exit code 0, 0.3s
package com.ctrip.framework.apollo.portal.controller;

import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.portal.entity.po.UserPO;
import com.ctrip.framework.apollo.portal.spi.springsecurity.SpringSecurityUserService;
import com.ctrip.framework.apollo.portal.util.checker.AuthUserPasswordChecker;
import com.ctrip.framework.apollo.portal.util.checker.CheckResult;
import org.junit.Assert;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.Mockito;
import org.mockito.junit.MockitoJUnitRunner;

@RunWith(MockitoJUnitRunner.class)
public class UserInfoControllerTest {

  @InjectMocks
  private UserInfoController userInfoController;
  @Mock
  private SpringSecurityUserService userService;
  @Mock
  private AuthUserPasswordChecker userPasswordChecker;

  @Test
  public void testCreateOrUpdateUser() {
    UserPO user = new UserPO();
    user.setUsername("username");
    user.setPassword("password");

    Mockito.when(userPasswordChecker.checkWeakPassword(Mockito.anyString()))
        .thenReturn(new CheckResult(Boolean.TRUE, ""));

    userInfoController.createOrUpdateUser(user);
  }

  @Test(expected = BadRequestException.class)
  public void testCreateOrUpdateUserFailed() {
    UserPO user = new UserPO();
    user.setUsername("username");
    user.setPassword("password");

    String msg = "fake error message";

    Mockito.when(userPasswordChecker.checkWeakPassword(Mockito.anyString()))
        .thenReturn(new CheckResult(Boolean.FALSE, msg));

    try {
      userInfoController.createOrUpdateUser(user);
    } catch (BadRequestException e) {
      Assert.assertEquals(msg, e.getMessage());
      throw e;
    }
  }

}test/java/com/ctrip/framework/apollo/portal/AbstractIntegrationTest.java
test/java/com/ctrip/framework/apollo/portal/AbstractUnitTest.java
test/java/com/ctrip/framework/apollo/portal/RetryableRestTemplateTest.java
test/java/com/ctrip/framework/apollo/portal/ServiceExceptionTest.java

test/java/com/ctrip/framework/apollo/portal/component:
txtresolver

test/java/com/ctrip/framework/apollo/portal/config:
ConfigTest.java

test/java/com/ctrip/framework/apollo/portal/controller:
CommitControllerTest.java
ItemControllerTest.java
SearchControllerTest.java
ServerConfigControllerTest.java
UserInfoControllerTest.java

test/java/com/ctrip/framework/apollo/portal/environment:
BaseIntegrationTest.java
DatabasePortalMetaServerProviderTest.java
DefaultPortalMetaServerProviderTest.java
EnvTest.java
PortalMetaDomainServiceTest.java

test/java/com/ctrip/framework/apollo/portal/service:
AppNamespaceServiceTest.java
ConfigServiceTest.java
ConfigsExportServiceTest.java
FavoriteServiceTest.java
NamespaceServiceTest.java

test/java/com/ctrip/framework/apollo/portal/spi:
defaultImpl

test/java/com/ctrip/framework/apollo/portal/util:
AuthUserPasswordCheckerTest.java
ConfigFileUtilsTest.java
KeyValueUtilsTest.java
RoleUtilsTest.java
main/resources/static/i18n/zh-CN.json:27:  "Common.Submit": "提交",
main/resources/static/i18n/zh-CN.json:28:  "Common.Save": "保存",
main/resources/static/i18n/zh-CN.json:29:  "Common.Created": "创建成功",
main/resources/static/i18n/zh-CN.json:30:  "Common.CreateFailed": "创建失败",
main/resources/static/i18n/zh-CN.json:34:  "Common.Cancel": "取消",
main/resources/static/i18n/zh-CN.json:37:  "Common.IsRootUser": "当前页面只对 Apollo 管理员开放",
main/resources/static/i18n/zh-CN.json:41:  "Common.Operation": "操作",
main/resources/static/i18n/zh-CN.json:563:  "UserMange.Title": "用户管理",
main/resources/static/i18n/zh-CN.json:564:  "UserMange.TitleTips": "（仅对默认的 Spring Security 简单认证方式有效: -Dapollo_profile=github,auth）",
main/resources/static/i18n/zh-CN.json:565:  "UserMange.UserName": "用户登录账户",
main/resources/static/i18n/zh-CN.json:566:  "UserMange.UserDisplayName": "用户名称",
main/resources/static/i18n/zh-CN.json:567:  "UserMange.UserNameTips": "输入的用户名如果不存在，则新建。若已存在，则更新。",
main/resources/static/i18n/zh-CN.json:568:  "UserMange.Pwd": "密码",
main/resources/static/i18n/zh-CN.json:569:  "UserMange.Email": "邮箱",
main/resources/static/i18n/zh-CN.json:570:  "UserMange.Created": "创建用户成功",
main/resources/static/i18n/zh-CN.json:571:  "UserMange.CreateFailed": "创建用户失败",
main/resources/static/i18n/en.json:27:  "Common.Submit": "Submit",
main/resources/static/i18n/en.json:28:  "Common.Save": "Save",
main/resources/static/i18n/en.json:29:  "Common.Created": "Create Successfully",
main/resources/static/i18n/en.json:30:  "Common.CreateFailed": "Fail to Create",
main/resources/static/i18n/en.json:34:  "Common.Cancel": "Cancel",
main/resources/static/i18n/en.json:37:  "Common.IsRootUser": "Current page is only accessible to Apollo administrator.",
main/resources/static/i18n/en.json:41:  "Common.Operation": "Operation",
main/resources/static/i18n/en.json:563:  "UserMange.Title": "User Management",
main/resources/static/i18n/en.json:564:  "UserMange.TitleTips": "(Only valid for the default Spring Security simple authentication method: - Dapollo_profile = github,auth)",
main/resources/static/i18n/en.json:565:  "UserMange.UserName": "User Login Name",
main/resources/static/i18n/en.json:566:  "UserMange.UserDisplayName": "User Display Name",
main/resources/static/i18n/en.json:567:  "UserMange.UserNameTips": "If the user name entered does not exist, will create a new one. If it already exists, then it will be updated.",
main/resources/static/i18n/en.json:568:  "UserMange.Pwd": "Password",
main/resources/static/i18n/en.json:569:  "UserMange.Email": "Email",
main/resources/static/i18n/en.json:570:  "UserMange.Created": "Create user successfully",
main/resources/static/i18n/en.json:571:  "UserMange.CreateFailed": "Failed to create user",
test/resources:
application.properties
application.yml
import.sql
logback-test.xml
sql
yaml

test/resources/sql:
appnamespaceservice
cleanup.sql
favorites
openapi
permission
/testbed/scripts/sql/apolloportaldb.sql:304:# Dump of table Users
/testbed/scripts/sql/apolloportaldb.sql:307:DROP TABLE IF EXISTS `Users`;
/testbed/scripts/sql/apolloportaldb.sql:309:CREATE TABLE `Users` (
/testbed/scripts/sql/apolloportaldb.sql:348:INSERT INTO `Users` (`Username`, `Password`, `UserDisplayName`, `Email`, `Enabled`)
/testbed/scripts/sql/delta/v180-v190/apolloportaldb-v180-v190.sql:64:ALTER TABLE `Users`
/testbed/scripts/sql/delta/v180-v190/apolloportaldb-v180-v190.sql:67:UPDATE `Users` SET `UserDisplayName`=`Username` WHERE `UserDisplayName` = 'default';
/testbed/scripts/sql/delta/v180-v190/apolloportaldb-v180-v190.sql:69:ALTER TABLE `Users`
/testbed/scripts/sql/delta/v180-v190/apolloportaldb-v180-v190.sql:71:UPDATE `Users` SET `Password` = REPLACE(`Password`, '{nonsensical}', '{placeholder}') WHERE `Password` LIKE '{nonsensical}%';
/testbed/scripts/sql/delta/v180-v190/apolloportaldb-v180-v190.sql:72:-- note: add the {bcrypt} prefix for `Users`.`Password` is not mandatory, and it may break the old version of apollo-portal while upgrading.
/testbed/scripts/sql/delta/v180-v190/apolloportaldb-v180-v190.sql:73:-- 注意: 向 `Users`.`Password` 添加 {bcrypt} 是非必须操作, 并且这个操作会导致升级 apollo-portal 集群的过程中旧版的 apollo-portal 无法使用.
/testbed/scripts/sql/delta/v180-v190/apolloportaldb-v180-v190.sql:74:-- UPDATE `Users` SET `Password` = CONCAT('{bcrypt}', `Password`) WHERE `Password` NOT LIKE '{%}%';
/testbed/scripts/sql/delta/v080-v090/apolloportaldb-v080-v090.sql:20:CREATE TABLE `Users` (
/testbed/scripts/sql/delta/v080-v090/apolloportaldb-v080-v090.sql:36:INSERT INTO `Users` (`Username`, `Password`, `Email`, `Enabled`)
/testbed/scripts/sql/delta/v190-v200/apolloportaldb-v190-v200-after.sql:78:ALTER TABLE `Users`
/testbed/apollo-portal/src/test/resources/sql/cleanup.sql:29:DELETE FROM `Users`;
/testbed/apollo-portal/src/test/resources/sql/openapi/ConsumerServiceIntegrationTest.commonData.sql:257:/*!40000 ALTER TABLE `Users` DISABLE KEYS */;
/testbed/apollo-portal/src/test/resources/sql/openapi/ConsumerServiceIntegrationTest.commonData.sql:258:INSERT INTO `Users` (`Id`, `Username`, `Password`, `UserDisplayName`, `Email`, `Enabled`) VALUES
/testbed/apollo-portal/src/test/resources/sql/openapi/ConsumerServiceIntegrationTest.commonData.sql:260:/*!40000 ALTER TABLE `Users` ENABLE KEYS */;
/testbed/apollo-portal/src/test/resources/sql/openapi/NamespaceControllerTest.testCreateAppNamespace.sql:215:/*!40000 ALTER TABLE `Users` DISABLE KEYS */;
/testbed/apollo-portal/src/test/resources/sql/openapi/NamespaceControllerTest.testCreateAppNamespace.sql:216:INSERT INTO `Users` (`Id`, `Username`, `Password`, `UserDisplayName`, `Email`, `Enabled`) VALUES
/testbed/scripts/sql:
apolloconfigdb.sql
apolloportaldb.sql
delta

/testbed/scripts/sql/delta:
v040-v050
v060-v062
v080-v090
v151-v160
v170-v180
v180-v190
v190-v200

/testbed/scripts/sql/delta/v040-v050:
apolloconfigdb-v040-v050.sql
apolloportaldb-v040-v050.sql

/testbed/scripts/sql/delta/v060-v062:
apolloconfigdb-v060-v062.sql
apolloportaldb-v060-v062.sql

/testbed/scripts/sql/delta/v080-v090:
apolloportaldb-v080-v090.sql

/testbed/scripts/sql/delta/v151-v160:
apolloconfigdb-v151-v160.sql

/testbed/scripts/sql/delta/v170-v180:
apolloconfigdb-v170-v180.sql
apolloportaldb-v170-v180.sql

/testbed/scripts/sql/delta/v180-v190:
apolloconfigdb-v180-v190.sql
apolloportaldb-v180-v190.sql

/testbed/scripts/sql/delta/v190-v200:
apolloconfigdb-v190-v200-after.sql
apolloconfigdb-v190-v200.sql
apolloportaldb-v190-v200-after.sql
f929541b fix search user duplication issue (#4371)
c5206d5c fix update user password failure bug
d15331b2 Change Copy Right year to 2022 (#4202)
72a04989 feature: add the delegating password encoder for apollo-portal simple auth (#3804)
150955f0 add Oidc preferred username (#3629)
352311e5 Add license headers and add license check to Ci
a5a2c068 add system administrator permission check for user manage and server config page
aee511ba init i18n support

~~~

#### 7. bash

~~~
cd /testbed/apollo-portal/src/main/resources/static; cat open/manage.html; tail -n +17 scripts/controller/open/OpenManageController.js; grep -n -i "user" scripts/directive/directive.js views/common/nav.html; grep -rn "Users\b" /testbed/scripts/sql/apolloportaldb.sql; grep -n -A14 'TABLE `Users`' /testbed/scripts/sql/apolloportaldb.sql; cat scripts/valdr.js | head -80; grep -n "user" /testbed/docs/*/deployment/*.md /testbed/docs/*/usage/*.md /testbed/docs/*/development/*.md| grep -i "manage" | head -40
~~~

**Result 7**

~~~
exit code 0, 0.2s
<!--
  ~ Copyright 2022 Apollo Authors
  ~
  ~ Licensed under the Apache License, Version 2.0 (the "License");
  ~ you may not use this file except in compliance with the License.
  ~ You may obtain a copy of the License at
  ~
  ~ http://www.apache.org/licenses/LICENSE-2.0
  ~
  ~ Unless required by applicable law or agreed to in writing, software
  ~ distributed under the License is distributed on an "AS IS" BASIS,
  ~ WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  ~ See the License for the specific language governing permissions and
  ~ limitations under the License.
  ~
-->
<!doctype html>
<html ng-app="open_manage">

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <link rel="icon" href="../img/config.png">
    <!-- styles -->
    <link rel="stylesheet" type="text/css" href="../vendor/bootstrap/css/bootstrap.min.css">
    <link rel="stylesheet" type="text/css" href="../vendor/angular/angular-toastr-1.4.1.min.css">
    <link rel="stylesheet" type="text/css" media='all' href="../vendor/angular/loading-bar.min.css">
    <link rel="stylesheet" type="text/css" href="../styles/common-style.css">
    <link rel="stylesheet" type="text/css" href="../vendor/select2/select2.min.css">
    <link rel="stylesheet" type="text/css" href="../vendor/iconfont/iconfont.css">
    <title>{{'Open.Manage.Title' | translate }}</title>
</head>

<body>

    <apollonav></apollonav>

    <div id="consumer-list" class="container-fluid" ng-controller="OpenManageController">
        <div class="col-md-10 col-md-offset-1 panel">

            <section class="panel-body" ng-show="isRootUser">
                <!--project admin-->
                <section class="row">
                    <div class="row">
                        <div class="col-md-6">
                            <h5>{{'Open.Manage.CreateThirdApp' | translate }}
                                <small>
                                    {{'Open.Manage.CreateThirdAppTips' | translate }}
                                </small>
                            </h5>
                        </div>
                        <div class="col-md-6">
                            <a class="btn btn-primary btn-md create-btn pull-right"
                               href="{{ '/open/add-consumer.html' | prefixPath }}" target="_blank">
                                <img src="../img/plus.png"/>
                                {{'Open.Manage.CreateConsumer.Button' | translate }}
                            </a>
                        </div>
                    </div>
                    <div class="row margin-top10" >
                        <table class="table">
                            <tr>
                                <th style="width: 10%">{{'Common.AppId' | translate }}</th>
                                <th style="width: 15%">{{'Common.AppName' | translate }}</th>
                                <th style="width: 15%">{{'Common.AppOwner' | translate }}</th>
                                <th style="width: 20%">{{'Common.Department' | translate }}</th>
                                <th style="width: 20%">{{'Common.Email' | translate }}</th>
                                <th style="width: 20%">{{'Common.Operation' | translate}}</th>
                            </tr>
                            <tr ng-repeat="app in consumerList" href="#">
                                <td style="width: 10%">{{ app.appId }}</td>
                                <td style="width: 15%">{{ app.name }}</td>
                                <td style="width: 15%">{{ app.ownerName }}</td>
                                <td style="width: 20%">{{ app.orgName + '(' + app.orgId + ')' }}</td>
                                <td style="width: 20%">{{ app.ownerEmail }}</td>
                                <td style="width: 20%;">
                                    <button class="btn btn-default btn-md" ng-click="preGrantPermission(app)">
                                        <img class="more-img" src="../img/edit.png" data-tooltip="tooltip"
                                             data-placement="bottom">{{'Open.Manage.ViewAndGrantPermission' | translate}}
                                    </button>

                                    <button class="btn btn-default btn-md" ng-click="preDeleteConsumer(app)">
                                        <img class="more-img" style="margin-left: 5px;" src="../img/cancel.png" data-tooltip="tooltip"
                                             data-placement="bottom">{{'Common.Delete' | translate}}
                                    </button>

                                </td>
                            </tr>

                        </table>
                    </div>
                    <div ng-show="!hasMoreconsumerList" style="height: 15px"></div>
                    <div class="homepage-loading-more-panel" ng-show="hasMoreconsumerList"
                         ng-click="getConsumerList()">
                        <div href="#" class="thumbnail hover cursor-pointer"
                             style="display: flex;justify-content: center;align-items: center">
                            <div><img class="more-img" src="../img/more.png" /></div>
                            <div style="margin-left: 5px"><h5>{{'Index.LoadMore' | translate }}</h5></div>
                        </div>
                    </div>
                    <apolloconfirmdialog apollo-dialog-id="'deleteConsumerDialog'"
                                         apollo-title="'Delete.DeleteApp' | translate"
                                         apollo-detail="'Open.Manage.DeleteConsumer.Confirm' | translate:this" apollo-show-cancel-btn="true"
                                         apollo-confirm="deleteConsumer"></apolloconfirmdialog>

                    <grantpermissionmodal consumer-role="consumerRole" assign-role-to-consumer="assignRoleToConsumer">
                    </grantpermissionmodal
...[7844 characters omitted]...
AppUtil.showErrorMsg(response);
            });
    }

    function createConsumer() {
        $scope.submitBtnDisabled = true;

        if (!$scope.consumer.appId) {
            toastr.warning($translate.instant('Open.Manage.PleaseEnterAppId'));
            return;
        }
        var selectedOrg = $orgWidget.select2('data')[0];

        if (!selectedOrg.id) {
            toastr.warning($translate.instant('Common.PleaseChooseDepartment'));
            return;
        }

        $scope.consumer.orgId = selectedOrg.id;
        $scope.consumer.orgName = selectedOrg.name;

        // owner
        var owner = $('.ownerSelector').select2('data')[0];
        if (!owner) {
            toastr.warning($translate.instant('Common.PleaseChooseOwner'));
            return;
        }
        $scope.consumer.ownerName = owner.id;

        ConsumerService.createConsumer($scope.consumer)
            .then(function (consumerToken) {
                toastr.success($translate.instant('Common.Created'));
                $scope.consumerToken = consumerToken;
                $scope.consumerRole.token = consumerToken.token;
                $scope.submitBtnDisabled = false;
                $scope.consumer = {};
            }, function (response) {
                AppUtil.showErrorMsg(response, $translate.instant('Common.CreateFailed'));
                $scope.submitBtnDisabled = false;
            })

    }

    function preGrantPermission(app){
        $scope.consumer.appId = app.appId;
        getTokenByAppId();
        AppUtil.showModal('#grantPermissionModal');
    }

    function assignRoleToConsumer() {
        ConsumerService.assignRoleToConsumer($scope.consumerRole.token,
            $scope.consumerRole.type,
            $scope.consumerRole.appId,
            $scope.consumerRole.namespaceName,
            $scope.envsChecked)
            .then(function (consumerRoles) {
                toastr.success($translate.instant('Open.Manage.GrantSuccessfully'));
            }, function (response) {
                AppUtil.showErrorMsg(response, $translate.instant('Open.Manage.GrantFailed'));
            })
    }

    init();
}
scripts/directive/directive.js:20:        UserService, CommonService, PermissionService) {
scripts/directive/directive.js:123:                UserService.load_user().then(function (result) {
scripts/directive/directive.js:124:                    scope.userName = result.userId;
scripts/directive/directive.js:125:                    scope.userDisplayName = result.name;
scripts/directive/directive.js:293:directive_module.directive('apollouserselector', function ($compile, $window,AppUtil) {
scripts/directive/directive.js:296:        templateUrl: AppUtil.prefixPath() + '/views/component/user-selector.html',
scripts/directive/directive.js:309:                    url: AppUtil.prefixPath() + '/users',
scripts/directive/directive.js:319:                        var users = [];
scripts/directive/directive.js:320:                        data.forEach(function (user) {
scripts/directive/directive.js:321:                            users.push({
scripts/directive/directive.js:322:                                id: user.userId,
scripts/directive/directive.js:323:                                text: user.userId + " | " + user.name + " | " + user.email
scripts/directive/directive.js:327:                            results: users
scripts/directive/directive.js:345:directive_module.directive('apollomultipleuserselector', function ($compile, $window,AppUtil) {
scripts/directive/directive.js:348:        templateUrl: AppUtil.prefixPath() + '/views/component/multiple-user-selector.html',
scripts/directive/directive.js:358:            var searchUsersAjax = {
scripts/directive/directive.js:360:                    url: AppUtil.prefixPath() + '/users',
scripts/directive/directive.js:370:                        var users = [];
scripts/directive/directive.js:371:                        data.forEach(function (user) {
scripts/directive/directive.js:372:                            users.push({
scripts/directive/directive.js:373:                                id: user.userId,
scripts/directive/directive.js:374:                                text: user.userId + " | " + user.name + " | " + user.email
scripts/directive/directive.js:378:                            results: users
scripts/directive/directive.js:388:                $('.' + scope.id).select2(searchUsersAjax);
views/common/nav.html:61:                        <li><a ng-href="{{ '/user-manage.html' | prefixPath }}" target="_blank">{{'Common.Nav.UserManage' | translate }}</a></li>
views/common/nav.html:73:                        <span class="glyphicon glyphicon-user"></span>&nbsp;{{userDisplayName}}({{userName}})
views/common/nav.html:76:                        <li><a href="{{ '/user/logout' | prefixPath }}">{{'Common.Nav.Logout' | translate }}</a></li>
304:# Dump of table Users
307:DROP TABLE IF EXISTS `Users`;
309:CREATE TABLE `Users` (
348:INSERT INTO `Users` (`Username`, `Password`, `UserDisplayName`, `Email`, `Enabled`)
309:CREATE TABLE `Users` (
310-  `Id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT '自增Id',
311-  `Username` varchar(64) NOT NULL DEFAULT 'default' COMMENT '用户登录账户',
312-  `Password` varchar(512) NOT NULL DEFAULT 'default' COMMENT '密码',
313-  `UserDisplayName` varchar(512) NOT NULL DEFAULT 'default' COMMENT '用户名称',
314-  `Email` varchar(64) NOT NULL DEFAULT 'default' COMMENT '邮箱地址',
315-  `Enabled` tinyint(4) DEFAULT NULL COMMENT '是否有效',
316-  PRIMARY KEY (`Id`),
317-  UNIQUE KEY `UK_Username` (`Username`)
318-) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
319-
320-
321-# Dump of table Authorities
322-# ------------------------------------------------------------
323-
/*
 * Copyright 2022 Apollo Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
app_module.config(appValdr);
setting_module.config(appValdr);

function appValdr(valdrProvider) {
    valdrProvider.addConstraints({
        'App': {
            'appId': {
                'size': {
                    'max': 64,
                    'message': 'Valdr.App.AppId.Size'
                },
                'required': {
                    'message': 'Valdr.App.AppId.Required'
                }
            },
            'appName': {
                'size': {
                    'max': 128,
                    'message': 'Valdr.App.appName.Size'
                },
                'required': {
                    'message': 'Valdr.App.appName.Required'
                }
            }
        }
    })
}

cluster_module.config(function (valdrProvider) {
    valdrProvider.addConstraints({
        'Cluster': {
            'clusterName': {
                'size': {
                    'max': 32,
                    'message': 'Valdr.Cluster.ClusterName.Size'
                },
                'required': {
                    'message': 'Valdr.Cluster.ClusterName.Required'
                }
            }
        }
    })
});

namespace_module.config(function (valdrProvider) {
    valdrProvider.addConstraints({
        'AppNamespace': {
            'namespaceName': {
                'size': {
                    'max': 32,
                    'message': 'Valdr.AppNamespace.NamespaceName.Size'
                },
                'required': {
                    'message': 'Valdr.AppNamespace.NamespaceName.Required'
                }
            },
            'comment': {
                'size': {
                    'max': 64,
                    'message': 'Valdr.AppNamespace.Comment.Size'
                }
            }
        }
    })
/testbed/docs/en/deployment/distributed-deployment-guide.md:1280:If set to true, only super administrators and accounts with create-application privileges can create projects. Super administrators can assign project creation privileges to users via `Administrator Tools - System Rights Management`.
/testbed/docs/en/deployment/distributed-deployment-guide.md:1288:If set to true, only super administrators and accounts with project administrator assignment privileges can add/remove administrators for a specific project, and super administrators can assign project-specific administrator assignment privileges to users via `Administrator Tools - System Rights Management
/testbed/docs/en/deployment/third-party-tool-rainbond.md:7:Current documentation describes how to install a high availability Apollo cluster with one-click through [Rainbond](https://www.rainbond.com/?channel=apollo), a cloud native application management platform. This approach is suitable for users who are less familiar with Kubernetes, containerization and other complex technologies, and lowers the barrier to deploy Apollo in Kubernetes.
/testbed/docs/en/development/portal-how-to-implement-user-login-function.md:1:Apollo is a configuration management system and will provide authority management (Authorization), theoretically it is not responsible for the implementation of user login authentication function (Authentication).
/testbed/docs/en/development/portal-how-to-implement-user-login-function.md:27:Super Administrator can add users by opening `Administrator Tools - User Management` after logging into the system.
/testbed/docs/en/development/portal-how-to-implement-user-login-function.md:31:After logging in, open `Administrator Tools - User Management` and enter the user name and password to change the user's password, we recommend changing the password of super administrator apollo at the same time.

~~~

#### 8. bash

~~~
cd /testbed; grep -rnE "searchUsers|createOrUpdate\(|find_users|createOrUpdateUser|UserMange|user_module" apollo-portal/src docs --include=*.java --include=*.js --include=*.html --include=*.md --exclude-dir=vendor| cut -c1-220; sed -n 15,110p docs/en/development/portal-how-to-implement-user-login-function.md; sed -n 15,45p docs/zh/development/portal-how-to-implement-user-login-function.md; grep -n "UserService" docs/*/development/portal-how*.md; grep -rnE "Users|isEnabled|loadUserBy|DetailsManager" apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/configuration/AuthConfiguration.java
~~~

**Result 8**

~~~
exit code 0, 0.2s
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java:59:  public void createOrUpdate(UserPO user) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java:83:  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java:90:  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java:27:  List<UserInfo> searchUsers(String keyword, int offset, int limit);
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/ldap/LdapUserService.java:272:  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/defaultimpl/DefaultUserService.java:34:  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ServerConfigController.java:49:  public ServerConfig createOrUpdate(@Valid @RequestBody ServerConfig serverConfig) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java:62:  public void createOrUpdateUser(@RequestBody UserPO user) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java:73:      ((SpringSecurityUserService) userService).createOrUpdate(user);
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java:90:  public List<UserInfo> searchUsersByKeyword(@RequestParam(value = "keyword") String keyword,
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java:93:    return userService.searchUsers(keyword, offset, limit);
apollo-portal/src/main/resources/static/user-manage.html:30:    <title>{{'UserMange.Title' | translate }}</title>
apollo-portal/src/main/resources/static/user-manage.html:41:                        {{'UserMange.Title' | translate }}
apollo-portal/src/main/resources/static/user-manage.html:43:                            {{'UserMange.TitleTips' | translate }}
apollo-portal/src/main/resources/static/user-manage.html:47:                          valdr-type="App" ng-submit="createOrUpdateUser()">
apollo-portal/src/main/resources/static/user-manage.html:51:                                {{'UserMange.UserName' | translate }}
apollo-portal/src/main/resources/static/user-manage.html:55:                                <small>{{'UserMange.UserNameTips' | translate }}</small>
apollo-portal/src/main/resources/static/user-manage.html:61:                                {{'UserMange.UserDisplayName' | translate }}
apollo-portal/src/main/resources/static/user-manage.html:70:                                {{'UserMange.Pwd' | translate }}
apollo-portal/src/main/resources/static/user-manage.html:79:                                {{'UserMange.Email' | translate }}
apollo-portal/src/main/resources/static/scripts/app.js:78:var user_module = angular.module('user', ['apollo.directive', 'toastr', 'app.service', 'app.util', 'angular-loading-bar', 'valdr']);
apollo-portal/src/main/resources/static/scripts/services/UserService.js:23:        find_users: {
apollo-portal/src/main/resources/static/scripts/services/UserService.js:47:        find_users: function (keyword) {
apollo-portal/src/main/resources/static/scripts/services/UserService.js:49:            user_resource.find_users({
apollo-portal/src/main/resources/static/scripts/services/UserService.js:60:        createOrUpdateUser: function (user) {
apollo-portal/src/main/resources/static/scripts/directive/directive.js:358:            var searchUsersAjax = {
apollo-portal/src/main/resources/static/scripts/directive/directive.js:388:                $('.' + scope.id).select2(searchUsersAjax);
apollo-portal/src/main/resources/static/scripts/controller/UserController.js:17:user_module.controller('UserController',
apollo-portal/src/main/resources/static/scripts/controller/UserController.js:34:    $scope.createOrUpdateUser = function () {
apollo-portal/src/main/resources/static/scripts/controller/UserController.js:35:        UserService.createOrUpdateUser($scope.user).then(function (result) {
apollo-portal/src/main/resources/static/scripts/controller/UserController.js:36:            toastr.success($translate.instant('UserMange.Created'));
apollo-portal/src/main/resources/static/scripts/controller/UserController.js:38:            AppUtil.showErrorMsg(result, $translate.instant('UserMange.CreateFailed'));
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java:51:    userInfoController.createOrUpdateUser(user);
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java:66:      userInfoController.createOrUpdateUser(user);
Checking ApolloPortalDB, the `Users` table should already exist and have an initial record. The initial user name is apollo and the password is admin.

| Id   | Username | Password                                                     | Email           | Enabled |
| ---- | -------- | ------------------------------------------------------------ | --------------- | ------- |
| 1    | apollo   | $2a$10$7r20uS.BQ9uBpf3Baj3uQOZvMVvB1RN3PYoKE94gtz2.WAOuiiwXS | [email removed] | 1       |

### 2. Reboot the Portal

Make sure `-Dapollo_profile=github,auth` if it is started by IDE

### 3. Add users

Super Administrator can add users by opening `Administrator Tools - User Management` after logging into the system.

### 4. Change user password

After logging in, open `Administrator Tools - User Management` and enter the user name and password to change the user's password, we recommend changing the password of super administrator apollo at the same time.

## Implementation 2: Access to LDAP

Starting from version 1.2.0, Apollo supports ldap protocol login, which can be configured as follows.

> If you use helm chart deployment method, it is recommended to implement it by configuration method without modifying the image, you can refer to [Enable LDAP support](en/deployment/distributed-deployment-guide?id=_241449-enable-ldap-support)

### 1. OpenLDAP access method

#### 1.1 Configure `application-ldap.yml`

After unpacking `apollo-portal-x.x.x-github.zip`, create `application-ldap.yml` in the `config` directory with the following reference ([sample](https://github.com/apolloconfig/apollo/blob/master/apollo-portal/src/main/config/application-ldap-openldap-sample.yml)) , the relevant content needs to be adjusted according to the specific situation:

```yml
spring:
  ldap:
    base: "dc=example,dc=org"
    username: "cn=admin,dc=example,dc=org" # Configure administrator account for searching and matching users
    password: "password"
    searchFilter: "(uid={0})" # user filter, use this filter to search for users when logging in
    urls:
    - "ldap://localhost:389"

ldap:
  mapping: # Configure the ldap attribute
    objectClass: "inetOrgPerson" # ldap user objectClass configuration
    loginId: "uid" # ldap user unique id, used as the login id
    userDisplayName: "cn" # ldap user name, used as display name
    email: "mail" # ldap mailbox attribute
```

##### 1.1.1 Filtering users based on memberOf

With OpenLDAP [memberOf feature enabled](https://myanbin.github.io/post/enable-memberof-in-openldap.html), the filter can be configured to narrow down the users to search for.

```yml
spring:
  ldap:
    base: "dc=example,dc=org"
    username: "cn=admin,dc=example,dc=org" # Configure admin account for searching and matching users
    password: "password"
    searchFilter: "(uid={0})" # user filter, use this filter to search for users when logging in
    urls:
    - "ldap://localhost:389"

ldap:
  mapping: # Configure the ldap attribute
    objectClass: "inetOrgPerson" # ldap user objectClass configuration
    loginId: "uid" # ldap user unique id, used as the login id
    userDisplayName: "cn" # ldap user name, used as display name
    email: "mail" # ldap mailbox attribute
  filter: # Configuration filter, currently only memberOf is supported
    memberOf: "cn=ServiceDEV,ou=DEV,dc=example,dc=org|cn=WebDEV,ou=DEV,dc=example,dc=org" # Only allow users with memberOf attribute of ServiceDEV and WebDEV to access
```

##### 1.1.2 Filtering users based on Group

Starting with version 1.3.0, we support filtering users based on Group, which allows you to control that only users of a specific Group can log in and use apollo.

```yml
spring:
  ldap:
    base: "dc=example,dc=org"
    username: "cn=admin,dc=example,dc=org" # Configure admin account for searching and matching users
    password: "password"
    searchFilter: "(uid={0})" # user filter, use this filter to search for users when logging in
    urls:
    - "ldap://localhost:389"

ldap:
  mapping: # Configure the ldap attribute
    objectClass: "inetOrgPerson" # ldap user objectClass configuration
    loginId: "uid" # ldap user unique id, used as login id
    rdnKey: "uid" # ldap rdn key
    userDisplayName: "cn" # ldap user name, used as display name
    email: "mail" # ldap mailbox attribute
  group: # enable group search, only users of a specific group can login to apollo after enabling
    objectClass: "posixGroup" # Configure groupClassName
    groupBase: "ou=group" # group search base
|Id|Username|Password|Email|Enabled|
|-|-|-|-|-|
|1|apollo|$2a$10$7r20uS.BQ9uBpf3Baj3uQOZvMVvB1RN3PYoKE94gtz2.WAOuiiwXS|[email removed]|1|

### 2. 重启Portal
如果是IDE启动的话，确保`-Dapollo_profile=github,auth`

### 3. 添加用户
超级管理员登录系统后打开`管理员工具 - 用户管理`即可添加用户。

### 4. 修改用户密码

超级管理员登录系统后打开`管理员工具 - 用户管理`，输入用户名和密码后即可修改用户密码，建议同时修改超级管理员apollo的密码。

## 实现方式二： 接入LDAP

从1.2.0版本开始，Apollo支持了ldap协议的登录，按照如下方式配置即可。

> 如果采用helm chart部署方式，建议通过配置方式实现，不用修改镜像，可以参考[启用 LDAP 支持](zh/deployment/distributed-deployment-guide#_241449-启用-ldap-支持)

### 1. OpenLDAP接入方式

#### 1.1 配置`application-ldap.yml`

解压`apollo-portal-x.x.x-github.zip`后，在`config`目录下创建`application-ldap.yml`，内容参考如下（[样例](https://github.com/apolloconfig/apollo/blob/master/apollo-portal/src/main/config/application-ldap-openldap-sample.yml)），相关的内容需要按照具体情况调整：

```yml
spring:
  ldap:
    base: "dc=example,dc=org"
    username: "cn=admin,dc=example,dc=org" # 配置管理员账号，用于搜索、匹配用户
docs/en/development/portal-how-to-implement-user-login-function.md:408:This approach assumes that the company already has a unified login authentication system, such as SSO and LDAP. The following SPI must be implemented to access the system, including UserService and UserInfoHolder.
docs/en/development/portal-how-to-implement-user-login-function.md:412:* UserService (Required): User service, used to provide user search-related functions to the Portal
docs/zh/development/portal-how-to-implement-user-login-function.md:396:这种实现方式的前提是公司已经有统一的登录认证系统，最常见的比如SSO、LDAP等。接入时，实现以下SPI。其中UserService和UserInfoHolder是必须要实现的。
docs/zh/development/portal-how-to-implement-user-login-function.md:399:* UserService（Required）：用户服务，用来给Portal提供用户搜索相关功能
72:import org.springframework.security.provisioning.JdbcUserDetailsManager;
114:    public static JdbcUserDetailsManager jdbcUserDetailsManager(PasswordEncoder passwordEncoder,
116:      JdbcUserDetailsManager jdbcUserDetailsManager = auth.jdbcAuthentication()
118:          .usersByUsernameQuery("select Username,Password,Enabled from `Users` where Username = ?")
123:      jdbcUserDetailsManager.setUserExistsSql("select Username from `Users` where Username = ?");
124:      jdbcUserDetailsManager
125:          .setCreateUserSql("insert into `Users` (Username, Password, Enabled) values (?,?,?)");
126:      jdbcUserDetailsManager
127:          .setUpdateUserSql("update `Users` set Password = ?, Enabled = ? where id = (select u.id from (select id from `Users` where Username = ?) as u)");
128:      jdbcUserDetailsManager.setDeleteUserSql("delete from `Users` where id = (select u.id from (select id from `Users` where Username = ?) as u)");
129:      jdbcUserDetailsManager
131:      jdbcUserDetailsManager
133:      jdbcUserDetailsManager
134:          .setChangePasswordSql("update `Users` set Password = ? where id = (select u.id from (select id from `Users` where Username = ?) as u)");
136:      return jdbcUserDetailsManager;
140:    @DependsOn("jdbcUserDetailsManager")
342:    @ConditionalOnMissingBean(JdbcUserDetailsManager.class)
343:    public JdbcUserDetailsManager jdbcUserDetailsManager(PasswordEncoder passwordEncoder,
346:          .jdbcUserDetailsManager(passwordEncoder, auth, datasource);
351:    public OidcLocalUserService oidcLocalUserService(JdbcUserDetailsManager userDetailsManager,
353:      return new OidcLocalUserServiceImpl(userDetailsManager, userRepository);

~~~

#### 9. bash

~~~
cd /testbed/apollo-portal/src; sed -n 17,65p main/resources/static/user-manage.html; sed -n 20,60p main/resources/static/i18n/en.json; sed -n 555,580p main/resources/static/i18n/en.json; sed -n 20,60p main/resources/static/i18n/zh-CN.json; sed -n 555,580p main/resources/static/i18n/zh-CN.json; grep -rniE '"[^"]*(enable|disable|LoadMore)[^"]*":' main/resources/static/i18n/en.json; sed -n 20,70p main/resources/static/scripts/app.js; ls main/resources/static/img; ls ../src/main/resources/static/vendor/angular
~~~

**Result 9**

~~~
exit code 0, 0.2s
<!doctype html>
<html ng-app="user">

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <link rel="icon" href="./img/config.png">
    <!-- styles -->
    <link rel="stylesheet" type="text/css" href="vendor/bootstrap/css/bootstrap.min.css">
    <link rel="stylesheet" type="text/css" href="vendor/angular/angular-toastr-1.4.1.min.css">
    <link rel="stylesheet" type="text/css" href="vendor/select2/select2.min.css">
    <link rel="stylesheet" type="text/css" media='all' href="vendor/angular/loading-bar.min.css">
    <link rel="stylesheet" type="text/css" href="styles/common-style.css">

    <title>{{'UserMange.Title' | translate }}</title>
</head>

<body>

    <apollonav></apollonav>
    <div class="container-fluid apollo-container" ng-controller="UserController">
        <div class="col-md-8 col-md-offset-2 panel">
            <section class="panel-body" ng-show="isRootUser">
                <div class="row">
                    <header class="panel-heading">
                        {{'UserMange.Title' | translate }}
                        <small>
                            {{'UserMange.TitleTips' | translate }}
                        </small>
                    </header>
                    <form class="form-horizontal panel-body" name="appForm"
                          valdr-type="App" ng-submit="createOrUpdateUser()">
                        <div class="form-group" valdr-form-group>
                            <label class="col-sm-2 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                {{'UserMange.UserName' | translate }}
                            </label>
                            <div class="col-sm-5">
                                <input type="text" class="form-control" name="username" ng-model="user.username">
                                <small>{{'UserMange.UserNameTips' | translate }}</small>
                            </div>
                        </div>
                        <div class="form-group" valdr-form-group>
                            <label class="col-sm-2 control-label">
                                <apollorequiredfield></apollorequiredfield>
                                {{'UserMange.UserDisplayName' | translate }}
                            </label>
                            <div class="col-sm-5">
                                <input type="text" class="form-control" name="userDisplayName" ng-model="user.userDisplayName">
                            </div>
  "Common.AppId": "App Id",
  "Common.Namespace": "Namespace",
  "Common.AppName": "App Name",
  "Common.AppOwner": "App Owner",
  "Common.AppOwnerLong": "App Owner",
  "Common.AppAdmin": "App Administrators",
  "Common.ClusterName": "Cluster Name",
  "Common.Submit": "Submit",
  "Common.Save": "Save",
  "Common.Created": "Create Successfully",
  "Common.CreateFailed": "Fail to Create",
  "Common.Deleted": "Delete Successfully",
  "Common.DeleteFailed": "Fail to Delete",
  "Common.ReturnToIndex": "Return to project page",
  "Common.Cancel": "Cancel",
  "Common.Ok": "OK",
  "Common.Search": "Query",
  "Common.IsRootUser": "Current page is only accessible to Apollo administrator.",
  "Common.PleaseChooseDepartment": "Please select department",
  "Common.PleaseChooseOwner": "Please select app owner",
  "Common.LoginExpiredTips": "Your login is expired. Please refresh the page and try again.",
  "Common.Operation": "Operation",
  "Common.Delete": "Delete",
  "Component.DeleteNamespace.Title": "Delete Namespace",
  "Component.DeleteNamespace.PublicContent": "Deleting namespace will cause the instances unable to get the configuration of this namespace. Are you sure to delete it?",
  "Component.DeleteNamespace.PrivateContent": "Deleting a private Namespace will cause the instances unable to get the configuration of this namespace, and the page will prompt 'missing namespace' (unless the AppNamespace is deleted by admin tool). Are you sure to delete it?",
  "Component.GrayscalePublishRule.Title": "Edit Grayscale Rule",
  "Component.GrayscalePublishRule.AppId": "Grayscale AppId",
  "Component.GrayscalePublishRule.AcceptRule": "Grayscale Application Rule",
  "Component.GrayscalePublishRule.AcceptPartInstance": "Apply to some instances",
  "Component.GrayscalePublishRule.AcceptAllInstance": "Apply to all instances",
  "Component.GrayscalePublishRule.IP": "Grayscale IP",
  "Component.GrayscalePublishRule.Label": "Grayscale Label",
  "Component.GrayscalePublishRule.AppIdFilterTips": "(The list of instances are filtered by the typed AppId automatically)",
  "Component.GrayscalePublishRule.IpTips": "Can't find the IP you want? You may ",
  "Component.GrayscalePublishRule.EnterIp": "enter IP manually",
  "Component.GrayscalePublishRule.EnterIpTips": "Enter the list of IP, using ',' as the separator, and then click the Add button.",
  "Component.GrayscalePublishRule.EnterLabelTips": "Enter the list of Label, using ',' as the separator, and then click the Add button.",
  "Component.GrayscalePublishRule.Add": "Add",
  "Component.ConfigItem.Title": "Add Configuration",
  "Component.ConfigItem.TitleTips": "(Reminder: Configuration can be added in batch via text mode)",
  "SystemRole.GetCanCreateProjectUsersError": "Error getting user list with create project permission",
  "SystemRole.PleaseEnterAppId": "Please enter appId",
  "SystemRole.AppIdNotFound": "AppId: '{{appId}}' does not exist!",
  "SystemRole.AppInfoContent": "Application name: '{{appName}}' department: '{{departmentName}}({{departmentId}})' owner: '{{ownerName}}'",
  "SystemRole.DeleteMasterAssignRoleTips": "Are you sure to disallow the user '{{userId}}' to add Master as an administrator for AppId:'{{appId}}'?",
  "SystemRole.DeletedMasterAssignRoleTips": "Disallow the user '{{userId}}' to add Master as an administrator for AppId:'{{appId}}' Successfully",
  "SystemRole.AllowAppMasterAssignRoleTips": "Are you sure to allow the user '{{userId}}' to add Master as an administrator for AppId:'{{appId}}'?",
  "SystemRole.AllowedAppMasterAssignRoleTips": "Allow the user '{{userId}}' to add Master as an administrator for AppId:'{{appId}}' Successfully",
  "UserMange.Title": "User Management",
  "UserMange.TitleTips": "(Only valid for the default Spring Security simple authentication method: - Dapollo_profile = github,auth)",
  "UserMange.UserName": "User Login Name",
  "UserMange.UserDisplayName": "User Display Name",
  "UserMange.UserNameTips": "If the user name entered does not exist, will create a new one. If it already exists, then it will be updated.",
  "UserMange.Pwd": "Password",
  "UserMange.Email": "Email",
  "UserMange.Created": "Create user successfully",
  "UserMange.CreateFailed": "Failed to create user",
  "Open.Manage.Title": "Open Platform",
  "Open.Manage.CreateThirdApp": "Create third-party applications",
  "Open.Manage.CreateThirdAppTips": "(Note: Third-party applications can manage configuration through Apollo Open Platform)",
  "Open.Manage.ThirdAppId": "Third party appId",
  "Open.Manage.ThirdAppIdTips": "(Please check if the third-party application has already exists first)",
  "Open.Manage.ThirdAppName": "Third party application name",
  "Open.Manage.ThirdAppNameTips": "(Suggested format xx-yy-zz e.g. apollo-server)",
  "Open.Manage.ProjectOwner": "Owner",
  "Open.Manage.Create": "Create",
  "Common.AppId": "AppId",
  "Common.Namespace": "Namespace",
  "Common.AppName": "应用名称",
  "Common.AppOwner": "负责人",
  "Common.AppOwnerLong": "应用负责人",
  "Common.AppAdmin": "应用管理员",
  "Common.ClusterName": "集群名称",
  "Common.Submit": "提交",
  "Common.Save": "保存",
  "Common.Created": "创建成功",
  "Common.CreateFailed": "创建失败",
  "Common.Deleted": "删除成功",
  "Common.DeleteFailed": "删除失败",
  "Common.ReturnToIndex": "返回到应用首页",
  "Common.Cancel": "取消",
  "Common.Ok": "确定",
  "Common.Search": "查询",
  "Common.IsRootUser": "当前页面只对 Apollo 管理员开放",
  "Common.PleaseChooseDepartment": "请选择部门",
  "Common.PleaseChooseOwner": "请选择应用负责人",
  "Common.LoginExpiredTips": "您的登录信息已过期,请刷新页面后重试",
  "Common.Operation": "操作",
  "Common.Delete": "删除",
  "Component.DeleteNamespace.Title": "删除 Namespace",
  "Component.DeleteNamespace.PublicContent": "删除 Namespace 将导致实例获取不到此 Namespace 的配置，确定要删除吗?",
  "Component.DeleteNamespace.PrivateContent": "删除私有 Namespace 将导致实例获取不到此 Namespace 的配置，且页面会提示缺失 Namespace（除非使用管理员工具删除 AppNamespace），确定要删除吗?",
  "Component.GrayscalePublishRule.Title": "编辑灰度规则",
  "Component.GrayscalePublishRule.AppId": "灰度的 AppId",
  "Component.GrayscalePublishRule.AcceptRule": "灰度应用规则",
  "Component.GrayscalePublishRule.AcceptPartInstance": "应用到部分实例",
  "Component.GrayscalePublishRule.AcceptAllInstance": "应用到所有的实例",
  "Component.GrayscalePublishRule.IP": "灰度的 IP",
  "Component.GrayscalePublishRule.Label": "灰度的标签",
  "Component.GrayscalePublishRule.AppIdFilterTips": "（实例列表会根据输入的 AppId 自动过滤）",
  "Component.GrayscalePublishRule.IpTips": "没找到你想要的 IP？可以",
  "Component.GrayscalePublishRule.EnterIp": "手动输入 IP",
  "Component.GrayscalePublishRule.EnterIpTips": "输入 IP 列表，英文逗号隔开，输入完后点击添加按钮",
  "Component.GrayscalePublishRule.EnterLabelTips": "输入标签列表，英文逗号隔开，输入完后点击添加按钮",
  "Component.GrayscalePublishRule.Add": "添加",
  "Component.ConfigItem.Title": "添加配置项",
  "Component.ConfigItem.TitleTips": "（温馨提示: 可以通过文本模式批量添加配置）",
  "SystemRole.GetCanCreateProjectUsersError": "获取拥有创建应用权限的用户列表出错",
  "SystemRole.PleaseEnterAppId": "请输入 AppId",
  "SystemRole.AppIdNotFound": "AppId: '{{appId}}' 不存在！",
  "SystemRole.AppInfoContent": "应用名：'{{appName}}' 部门：'{{departmentName}}（{{departmentId}}）' 负责人：'{{ownerName}}",
  "SystemRole.DeleteMasterAssignRoleTips": "确认删除 AppId: '{{appId}}' 的用户: '{{userId}}' 分配应用管理员的权限？",
  "SystemRole.DeletedMasterAssignRoleTips": "删除 AppId: '{{appId}}' 的用户: '{{userId}}' 分配应用管理员的权限成功",
  "SystemRole.AllowAppMasterAssignRoleTips": "确认添加 AppId: '{{appId}}' 的用户: '{{userId}}' 分配应用管理员的权限？",
  "SystemRole.AllowedAppMasterAssignRoleTips": "添加 AppId: '{{appId}}' 的用户: '{{userId}}' 分配应用管理员的权限成功",
  "UserMange.Title": "用户管理",
  "UserMange.TitleTips": "（仅对默认的 Spring Security 简单认证方式有效: -Dapollo_profile=github,auth）",
  "UserMange.UserName": "用户登录账户",
  "UserMange.UserDisplayName": "用户名称",
  "UserMange.UserNameTips": "输入的用户名如果不存在，则新建。若已存在，则更新。",
  "UserMange.Pwd": "密码",
  "UserMange.Email": "邮箱",
  "UserMange.Created": "创建用户成功",
  "UserMange.CreateFailed": "创建用户失败",
  "Open.Manage.Title": "开放平台",
  "Open.Manage.CreateThirdApp": "创建第三方应用",
  "Open.Manage.CreateThirdAppTips": "（说明: 第三方应用可以通过 Apollo 开放平台来对配置进行管理）",
  "Open.Manage.ThirdAppId": "第三方应用ID",
  "Open.Manage.ThirdAppIdTips": "（创建前请先查询第三方应用是否已经申请过）",
  "Open.Manage.ThirdAppName": "第三方应用名称",
  "Open.Manage.ThirdAppNameTips": "（建议格式 xx-yy-zz 例:apollo-server）",
  "Open.Manage.ProjectOwner": "应用负责人",
  "Open.Manage.Create": "创建",
142:  "Component.Namespace.Branch.Instance.LoadMore": "Refresh list",
152:  "Component.Namespace.Branch.History.LoadMore": "Load more",
247:  "Component.Namespace.Master.Items.Body.HistoryView.LoadMore": "Load more",
257:  "Component.Namespace.Master.Items.Body.Instance.LoadMore": "Load more",
317:  "Index.LoadMore": "Load more",
499:  "AccessKey.Operator.Disable": "Disable",
500:  "AccessKey.Operator.Enable": "Enable",
501:  "AccessKey.Operator.Disabled": "Disabled",
502:  "AccessKey.Operator.Enabled": "Enabled",
505:  "AccessKey.Operator.DisabledSuccess": "Access key disabled successfully",
506:  "AccessKey.Operator.EnabledSuccess": "Access key enabled successfully",
509:  "AccessKey.Operator.DisabledError": "Access key disabled failed",
510:  "AccessKey.Operator.EnabledError": "Access key enabled failed",
512:  "AccessKey.Operator.DisabledTips": "Are you sure you want to disable the access key?",
513:  "AccessKey.Operator.EnabledTips": "Are you sure you want to enable the access key?",
670:  "Config.History.LoadMore": "Load more",
var appUtil = angular.module('app.util', ['toastr', 'ngCookies', 'pascalprecht.translate'])
    .constant("prefixLocation", prefixPath)      // 前缀路径
    .filter('prefixPath',['prefixLocation', function(prefixLocation) {   // 前缀路径过滤器
        return function(text) {
            return prefixLocation + text;
        }
    }])
    .config(['$translateProvider','prefixLocation', function ($translateProvider,prefixLocation) {

        $translateProvider.useSanitizeValueStrategy(null); // disable sanitization by default
        $translateProvider.useCookieStorage();
        $translateProvider.useStaticFilesLoader({
            prefix: prefixLocation + '/i18n/',
            suffix: '.json'
        });
        $translateProvider.registerAvailableLanguageKeys(['en', 'zh-CN'], {
                              'zh-*': 'zh-CN',
                              'zh': 'zh-CN',
                              'en-*': 'en',
                              "*": "en"
                            })
        $translateProvider.uniformLanguageTag('bcp47').determinePreferredLanguage();
    }]);


/**service module 定义*/
var appService = angular.module('app.service', ['ngResource', 'app.util'])


/** directive */
var directive_module = angular.module('apollo.directive', ['app.service', 'app.util', 'toastr', 'pascalprecht.translate']);

/** page module 定义*/
// 首页
var index_module = angular.module('index', ['toastr', 'app.service', 'apollo.directive', 'app.util', 'angular-loading-bar', 'pascalprecht.translate']);
//项目主页
var application_module = angular.module('application', ['app.service', 'apollo.directive', 'app.util', 'toastr', 'angular-loading-bar', 'valdr', 'ui.ace', 'ngSanitize']);
//创建项目页面
var app_module = angular.module('create_app', ['apollo.directive', 'toastr', 'app.service', 'app.util', 'angular-loading-bar', 'valdr','pascalprecht.translate']);
//配置同步页面
var sync_item_module = angular.module('sync_item', ['app.service', 'apollo.directive', 'app.util', 'toastr', 'angular-loading-bar']);
// 比较页面
var diff_item_module = angular.module('diff_item', ['app.service', 'apollo.directive', 'app.util', 'toastr', 'angular-loading-bar']);
//namespace
var namespace_module = angular.module('namespace', ['app.service', 'apollo.directive', 'app.util', 'toastr', 'angular-loading-bar', 'valdr']);
//server config
var server_config_module = angular.module('server_config', ['app.service', 'apollo.directive', 'app.util', 'toastr', 'angular-loading-bar']);
//setting
var setting_module = angular.module('setting', ['app.service', 'apollo.directive', 'app.util', 'toastr', 'angular-loading-bar', 'valdr']);
//role
var role_module = angular.module('role', ['app.service', 'apollo.directive', 'app.util', 'toastr', 'angular-loading-bar']);
404.png
add.png
assign.png
branch.png
cancel.png
change.png
comment.png
config.png
copy.png
create.png
delete.png
diff.png
edit.png
env.png
export.png
github-fill.svg
github.png
gray.png
hide_sidebar.png
import.png
info.png
language.png
like.png
logo-detail.png
logo-simple.png
machine.png
manage.png
merge.png
more.png
operate.png
plus-white.png
plus.png
question.png
refresh.png
release-all.png
release-history.png
release.png
rollback.png
rule.png
secret.png
show_sidebar.png
submit.png
sync-error.png
sync-succ.png
sync.png
syntax.png
table.png
test.png
text.png
top.png
unlike.png
angular-cookies.min.js
angular-resource.min.js
angular-route.min.js
angular-sanitize.min.js
angular-toastr-1.4.1.min.css
angular-toastr-1.4.1.tpls.min.js
angular-translate.2.18.1
angular-ui-router.min.js
angular.min.js
bootbox.min.js
loading-bar.min.css
loading-bar.min.js
ui-bootstrap-tpls-0.13.0.min.js

~~~

#### 10. bash

~~~
cd /testbed/apollo-portal/src/test; tail -n +17 java/com/ctrip/framework/apollo/portal/AbstractIntegrationTest.java; tail -n +17 java/com/ctrip/framework/apollo/portal/AbstractUnitTest.java; ls -R java/com/ctrip/framework/apollo | grep java; tail -n +17 java/com/ctrip/framework/apollo/portal/service/FavoriteServiceTest.java | head -60; cat resources/application.properties resources/application.yml; cat resources/sql/cleanup.sql | tail -25; grep -rl "suite\|AllTests" java; tail -n +17 /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/Authority.java; which node
~~~

**Result 10**

~~~
exit code 127, 0.3s
package com.ctrip.framework.apollo.portal;


import com.ctrip.framework.apollo.SkipAuthorizationConfiguration;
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
@SpringBootTest(classes = {
    PortalApplication.class,
    SkipAuthorizationConfiguration.class
}, webEnvironment = WebEnvironment.RANDOM_PORT)
public abstract class AbstractIntegrationTest {

  protected RestTemplate restTemplate = (new TestRestTemplate()).getRestTemplate();

  @PostConstruct
  private void postConstruct() {
    System.setProperty("spring.profiles.active", "test");
    restTemplate.setErrorHandler(new DefaultResponseErrorHandler());
  }

  @Value("${local.server.port}")
  int port;

  protected String url(String path) {
    return "http://localhost:" + port + path;
  }
}
package com.ctrip.framework.apollo.portal;

import org.junit.runner.RunWith;
import org.mockito.junit.MockitoJUnitRunner;

@RunWith(MockitoJUnitRunner.Silent.class)
public abstract class AbstractUnitTest {

}
java/com/ctrip/framework/apollo:
LocalPortalApplication.java
SkipAuthorizationConfiguration.java
java/com/ctrip/framework/apollo/openapi:
java/com/ctrip/framework/apollo/openapi/filter:
ConsumerAuthenticationFilterTest.java
java/com/ctrip/framework/apollo/openapi/service:
ConsumerRolePermissionServiceTest.java
ConsumerServiceIntegrationTest.java
ConsumerServiceTest.java
java/com/ctrip/framework/apollo/openapi/util:
ConsumerAuditUtilTest.java
ConsumerAuthUtilTest.java
java/com/ctrip/framework/apollo/openapi/v1:
java/com/ctrip/framework/apollo/openapi/v1/controller:
AbstractControllerTest.java
AppControllerIntegrationTest.java
AppControllerTest.java
NamespaceControllerTest.java
NamespaceControllerWithAuthorizationTest.java
java/com/ctrip/framework/apollo/portal:
AbstractIntegrationTest.java
AbstractUnitTest.java
RetryableRestTemplateTest.java
ServiceExceptionTest.java
java/com/ctrip/framework/apollo/portal/component:
java/com/ctrip/framework/apollo/portal/component/txtresolver:
FileTextResolverTest.java
PropertyResolverTest.java
java/com/ctrip/framework/apollo/portal/config:
ConfigTest.java
java/com/ctrip/framework/apollo/portal/controller:
CommitControllerTest.java
ItemControllerTest.java
SearchControllerTest.java
ServerConfigControllerTest.java
UserInfoControllerTest.java
java/com/ctrip/framework/apollo/portal/environment:
BaseIntegrationTest.java
DatabasePortalMetaServerProviderTest.java
DefaultPortalMetaServerProviderTest.java
EnvTest.java
PortalMetaDomainServiceTest.java
java/com/ctrip/framework/apollo/portal/service:
AppNamespaceServiceTest.java
ConfigServiceTest.java
ConfigsExportServiceTest.java
FavoriteServiceTest.java
NamespaceServiceTest.java
java/com/ctrip/framework/apollo/portal/spi:
java/com/ctrip/framework/apollo/portal/spi/defaultImpl:
RoleInitializationServiceTest.java
RolePermissionServiceTest.java
java/com/ctrip/framework/apollo/portal/util:
AuthUserPasswordCheckerTest.java
ConfigFileUtilsTest.java
KeyValueUtilsTest.java
RoleUtilsTest.java
package com.ctrip.framework.apollo.portal.service;

import com.ctrip.framework.apollo.common.exception.BadRequestException;
import com.ctrip.framework.apollo.portal.AbstractIntegrationTest;
import com.ctrip.framework.apollo.portal.entity.po.Favorite;
import com.ctrip.framework.apollo.portal.repository.FavoriteRepository;

import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.PageRequest;
import org.springframework.test.context.jdbc.Sql;

import java.util.List;

public class FavoriteServiceTest extends AbstractIntegrationTest {

  @Autowired
  private FavoriteService favoriteService;
  @Autowired
  private FavoriteRepository favoriteRepository;

  private String testUser = "apollo";

  @Before
  public void before() {

  }

  @Test
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testAddNormalFavorite() {
    String testApp = "testApp";
    Favorite favorite = instanceOfFavorite(testUser, testApp);
    favoriteService.addFavorite(favorite);

    List<Favorite> createdFavorites = favoriteService.search(testUser, testApp, PageRequest.of(0, 10));

    Assert.assertEquals(1, createdFavorites.size());

    Assert.assertEquals(FavoriteService.POSITION_DEFAULT, createdFavorites.get(0).getPosition());
    Assert.assertEquals(testUser, createdFavorites.get(0).getUserId());
    Assert.assertEquals(testApp, createdFavorites.get(0).getAppId());

  }

  @Test(expected = BadRequestException.class)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testAddFavoriteErrorUser() {
    String testApp = "testApp";
    Favorite favorite = instanceOfFavorite("errorUser", testApp);
    favoriteService.addFavorite(favorite);
  }

  @Test
  @Sql(scripts = "/sql/favorites/favorites.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
  @Sql(scripts = "/sql/cleanup.sql", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
  public void testSearchByUserId() {
    List<Favorite> favorites = favoriteService.search(testUser, null, PageRequest.of(0, 10));
#
# Copyright 2022 Apollo Authors
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
spring.session.store-type=none
spring.datasource.url = jdbc:h2:mem:~/apolloportaldb;mode=mysql;DB_CLOSE_ON_EXIT=FALSE;DB_CLOSE_DELAY=-1
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
spring.jpa.properties.hibernate.show_sql=false
spring.jpa.properties.hibernate.metadata_builder_contributor=com.ctrip.framework.apollo.common.jpa.SqlFunctionsMetadataBuilderContributor
spring.h2.console.enabled = true
spring.h2.console.settings.web-allow-others=true
spring.main.allow-bean-definition-overriding=true
#
# Copyright 2022 Apollo Authors
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
server:
  port: 8070

spring:
  application:
    name: apollo-portal

logging:
  level:
    org.springframework.cloud: 'DEBUG'
  file:
    name: /opt/logs/100003173/apollo-portal.log

apollo:
  portal:
    envs: local

management:
  health:
    status:
      order: DOWN, OUT_OF_SERVICE, UNKNOWN, UP
-- you may not use this file except in compliance with the License.
-- You may obtain a copy of the License at
--
-- http://www.apache.org/licenses/LICENSE-2.0
--
-- Unless required by applicable law or agreed to in writing, software
-- distributed under the License is distributed on an "AS IS" BASIS,
-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-- See the License for the specific language governing permissions and
-- limitations under the License.
--
DELETE FROM `App`;
DELETE FROM `AppNamespace`;
-- DELETE FROM `Authorities`;
DELETE FROM `Consumer`;
DELETE FROM `ConsumerAudit`;
DELETE FROM `ConsumerRole`;
DELETE FROM `ConsumerToken`;
DELETE FROM `Favorite`;
DELETE FROM `Permission`;
DELETE FROM `Role`;
DELETE FROM `RolePermission`;
DELETE FROM `ServerConfig`;
DELETE FROM `UserRole`;
DELETE FROM `Users`;

package com.ctrip.framework.apollo.portal.entity.po;

import com.google.common.base.MoreObjects;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

/**
 * @author lepdou 2022-01-20
 */
@Entity
@Table(name = "Authorities")
public class Authority {

  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  @Column(name = "Id")
  private long   id;
  @Column(name = "Username", nullable = false)
  private String username;
  @Column(name = "Authority", nullable = false)
  private String authority;

  public long getId() {
    return id;
  }

  public void setId(long id) {
    this.id = id;
  }

  public String getUsername() {
    return username;
  }

  public void setUsername(String username) {
    this.username = username;
  }

  public String getAuthority() {
    return authority;
  }

  public void setAuthority(String authority) {
    this.authority = authority;
  }

  @Override
  public String toString() {
    return MoreObjects.toStringHelper(this).omitNullValues().add("id", id)
        .add("username", username)
        .add("authority", authority).toString();
  }
}
/usr/bin/bash: line 1: which: command not found

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl apollo-portal -am test -Dtest=UserInfoControllerTest,FavoriteServiceTest -DfailIfNoTests=false 2>&1 | tail -30)",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 25.6s
	at java.net.AbstractPlainSocketImpl.connectToAddress(AbstractPlainSocketImpl.java:206)
	at java.net.AbstractPlainSocketImpl.connect(AbstractPlainSocketImpl.java:188)
	at java.net.SocksSocketImpl.connect(SocksSocketImpl.java:392)
	at java.net.Socket.connect(Socket.java:607)
	at org.apache.http.conn.socket.PlainConnectionSocketFactory.connectSocket(PlainConnectionSocketFactory.java:75)
	at org.apache.http.impl.conn.DefaultHttpClientConnectionOperator.connect(DefaultHttpClientConnectionOperator.java:142)
	... 26 common frames omitted
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:8080
com.ctrip.framework.apollo.common.exception.ServiceException: No available admin server. Maybe because of meta server down or all admin server down. Meta server address: http://localhost:8080
	at com.ctrip.framework.apollo.portal.component.RetryableRestTemplate.getAdminServices(RetryableRestTemplate.java:228)
	at com.ctrip.framework.apollo.portal.component.RetryableRestTemplate.execute(RetryableRestTemplate.java:132)
	at com.ctrip.framework.apollo.portal.component.RetryableRestTemplate.get(RetryableRestTemplate.java:98)
	at com.ctrip.framework.apollo.portal.api.AdminServiceAPI$HealthAPI.health(AdminServiceAPI.java:44)
	at com.ctrip.framework.apollo.portal.component.PortalSettings$HealthCheckTask.isUp(PortalSettings.java:148)
	at com.ctrip.framework.apollo.portal.component.PortalSettings$HealthCheckTask.run(PortalSettings.java:124)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:308)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$301(ScheduledThreadPoolExecutor.java:180)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:294)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
	at java.lang.Thread.run(Thread.java:750)
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed for 1 times which less than down threshold. down threshold:2, env: LOCAL, meta server address: http://localhost:8080
[WARN] org.springframework.boot.autoconfigure.orm.jpa.JpaBaseConfiguration$JpaWebConfiguration - spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
[WARN] org.springframework.boot.autoconfigure.security.servlet.UserDetailsServiceAutoConfiguration -

Using generated security password: [redacted]

This generated password is for development use only. Your security configuration must be updated before running your application in production.


real	0m25.418s
user	0m45.168s
sys	0m5.920s

~~~

**Assistant**

~~~
The backend, both SQL-backed services and the page are all involved. I'm writing the tests first.
~~~

#### 12. bash

~~~
cd /testbed/apollo-portal/src; sed -n 262,330p main/java/com/ctrip/framework/apollo/portal/spi/ldap/LdapUserService.java; tail -n +17 main/resources/static/scripts/AppUtils.js | head -90; tail -n +17 test/java/com/ctrip/framework/apollo/SkipAuthorizationConfiguration.java; cat test/resources/import.sql | tail -8; grep -n "homepage-loading-more-panel\|create-btn" -A6 main/resources/static/styles/common-style.css; head -c 300 main/resources/static/vendor/angular/angular.min.js; tail -45 main/resources/static/open/manage.html; grep -rn "new UserPO\|UserPO" main/java --include=*.java -l; sed -n 405,440p /testbed/docs/en/development/portal-how-to-implement-user-login-function.md
~~~

**Result 12**

~~~
exit code 0, 0.3s
              } else {
                userInfos.add(userInfo);
              }
            }
          }
          return userInfos;
        });
  }

  @Override
  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
    List<UserInfo> users = new ArrayList<>();
    if (StringUtils.isNotBlank(groupSearch)) {
      List<UserInfo> userListByGroup = searchUserInfoByGroup(groupBase, groupSearch, keyword,
          null);
      users.addAll(userListByGroup);
      return users.stream().collect(collectingAndThen(toCollection(() -> new TreeSet<>((o1, o2) -> {
        if (o1.getUserId().equals(o2.getUserId())) {
          return 0;
        }
        return -1;
      })), ArrayList::new));
    }
    ContainerCriteria criteria = ldapQueryCriteria();
    if (!Strings.isNullOrEmpty(keyword)) {
      criteria.and(query().where(loginIdAttrName).like(keyword + "*").or(userDisplayNameAttrName)
          .like(keyword + "*"));
    }
    users = ldapTemplate.search(criteria, ldapUserInfoMapper);
    return users;
  }

  @Override
  public UserInfo findByUserId(String userId) {
    if (StringUtils.isNotBlank(groupSearch)) {
      List<UserInfo> lists = searchUserInfoByGroup(groupBase, groupSearch, null,
          Collections.singletonList(userId));
      if (lists != null && !lists.isEmpty() && lists.get(0) != null) {
        return lists.get(0);
      }
      return null;
    }

    try {
      return ldapTemplate
          .searchForObject(ldapQueryCriteria().and(loginIdAttrName).is(userId), ldapUserInfoMapper);
    } catch (EmptyResultDataAccessException ex) {
      // EmptyResultDataAccessException means no record found
      return null;
    }
  }

  @Override
  public List<UserInfo> findByUserIds(List<String> userIds) {
    if (CollectionUtils.isEmpty(userIds)) {
      return Collections.emptyList();
    }
    if (StringUtils.isNotBlank(groupSearch)) {
      return searchUserInfoByGroup(groupBase, groupSearch, null, userIds);
    }
    ContainerCriteria criteria = query().where(loginIdAttrName).is(userIds.get(0));
    userIds.stream().skip(1).forEach(userId -> criteria.or(loginIdAttrName).is(userId));
    return ldapTemplate.search(ldapQueryCriteria().and(criteria), ldapUserInfoMapper);
  }

}
appUtil.service('AppUtil', ['toastr', '$window', '$q', '$translate', 'prefixLocation', function (toastr, $window, $q, $translate, prefixLocation) {

    function parseErrorMsg(response) {
        if (response.status == -1) {
            return $translate.instant('Common.LoginExpiredTips');
        }
        var msg = "Code:" + response.status;
        if (response.data.message != null) {
            msg += " Msg:" + response.data.message;
        }
        return msg;
    }

    function parsePureErrorMsg(response) {
        if (response.status == -1) {
            return $translate.instant('Common.LoginExpiredTips');
        }
        if (response.data.message != null) {
            return response.data.message;
        }
        return "";
    }

    function ajax(resource, requestParams, requestBody) {
        var d = $q.defer();
        if (requestBody) {
            resource(requestParams, requestBody, function (result) {
                d.resolve(result);
            },
                function (result) {
                    d.reject(result);
                });
        } else {
            resource(requestParams, function (result) {
                d.resolve(result);
            },
                function (result) {
                    d.reject(result);
                });
        }

        return d.promise;
    }

    return {
        prefixPath: function(){
            return prefixLocation;
        },
        errorMsg: parseErrorMsg,
        pureErrorMsg: parsePureErrorMsg,
        ajax: ajax,
        showErrorMsg: function (response, title) {
            toastr.error(parseErrorMsg(response), title);
        },
        parseParams: function (query, notJumpToHomePage) {
            if (!query) {
                //如果不传这个参数或者false则返回到首页(参数出错)
                if (!notJumpToHomePage) {
                    $window.location.href = prefixLocation + '/index.html';
                } else {
                    return {};
                }
            }
            if (query.indexOf('/') == 0) {
                query = query.substring(1, query.length);
            }

            var anchorIndex = query.indexOf('#');
            if (anchorIndex >= 0) {
                query = query.substring(0, anchorIndex);
            }

            var params = query.split("&");
            var result = {};
            params.forEach(function (param) {
                var kv = param.split("=");
                result[kv[0]] = decodeURIComponent(kv[1]);
            });
            return result;
        },
        collectData: function (response) {
            var data = [];
            response.entities.forEach(function (entity) {
                if (entity.code == 200) {
                    data.push(entity.body);
                } else {
                    toastr.warning(entity.message);
                }
            });
            return data;
package com.ctrip.framework.apollo;

import com.ctrip.framework.apollo.openapi.auth.ConsumerPermissionValidator;
import com.ctrip.framework.apollo.openapi.util.ConsumerAuthUtil;
import com.ctrip.framework.apollo.portal.component.PermissionValidator;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;
import org.springframework.context.annotation.Profile;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

/**
 * Created by kezhenxu at 2019/1/8 20:19.
 *
 * Configuration class that will disable authorization.
 *
 * @author kezhenxu ([email removed])
 */
@Profile("skipAuthorization")
@Configuration
public class SkipAuthorizationConfiguration {
  @Primary
  @Bean
  public ConsumerPermissionValidator consumerPermissionValidator() {
    final ConsumerPermissionValidator mock = mock(ConsumerPermissionValidator.class);
    when(mock.hasCreateNamespacePermission(any(), any())).thenReturn(true);
    return mock;
  }

  @Primary
  @Bean
  public ConsumerAuthUtil consumerAuthUtil() {
    final ConsumerAuthUtil mock = mock(ConsumerAuthUtil.class);
    when(mock.getConsumerId(any())).thenReturn(1L);
    return mock;
  }

  @Primary
  @Bean("permissionValidator")
  public PermissionValidator permissionValidator() {
    final PermissionValidator mock = mock(PermissionValidator.class);
    when(mock.isSuperAdmin()).thenReturn(true);
    return mock;
  }
}
--
-- Unless required by applicable law or agreed to in writing, software
-- distributed under the License is distributed on an "AS IS" BASIS,
-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-- See the License for the specific language governing permissions and
-- limitations under the License.
--
CREATE ALIAS IF NOT EXISTS UNIX_TIMESTAMP FOR "com.ctrip.framework.apollo.common.jpa.H2Function.unixTimestamp";1015:.create-app-list .create-btn-panel {
1016-    padding-right: 35px;
1017-    padding-bottom: 15px;
1018-}
1019-
1020:.create-app-list .create-btn img {
1021-    width: 16px;
1022-    height: 16px;
1023-}
1024-
1025-.favorites-app-list .media-left {
1026-    background: #57c8f2;
--
1046:.homepage-loading-more-panel {
1047-    margin-top: 20px;
1048-    padding-right: 30px;
1049-    padding-left: 30px;
1050-}
1051-
1052-#rulesModal .rules-ip-selector {
--
1172:#consumer-list .create-btn img {
1173-    width: 16px;
1174-    height: 16px;
1175-}
/*
 AngularJS v1.5.1
 (c) 2010-2016 Google, Inc. http://angularjs.org
 License: MIT
*/
(function(V,W,v){'use strict';function O(a){return function(){var b=arguments[0],d;d="["+(a?a+":":"")+b+"] http://errors.angularjs.org/1.5.1/"+(a?a+"/":"")+b;for(b=1;b<arguments.length;b++){d=d+(1==b?"?":"&")+"p"+    <script src="../vendor/jquery.min.js" type="text/javascript"></script>

    <!--angular-->
    <script src="../vendor/angular/angular.min.js"></script>
    <script src="../vendor/angular/angular-route.min.js"></script>
    <script src="../vendor/angular/angular-resource.min.js"></script>
    <script src="../vendor/angular/angular-toastr-1.4.1.tpls.min.js"></script>
    <script src="../vendor/angular/loading-bar.min.js"></script>
    <script src="../vendor/angular/angular-cookies.min.js"></script>

    <script src="../vendor/angular/angular-translate.2.18.1/angular-translate.min.js"></script>
    <script src="../vendor/angular/angular-translate.2.18.1/angular-translate-loader-static-files.min.js"></script>
    <script src="../vendor/angular/angular-translate.2.18.1/angular-translate-storage-cookie.min.js"></script>
    <!--valdr-->
    <script src="../vendor/valdr/valdr.min.js" type="text/javascript"></script>
    <script src="../vendor/valdr/valdr-message.min.js" type="text/javascript"></script>

    <!-- bootstrap.js -->
    <script src="../vendor/bootstrap/js/bootstrap.min.js" type="text/javascript"></script>

    <script src="../vendor/lodash.min.js"></script>

    <script src="../vendor/select2/select2.min.js" type="text/javascript"></script>
    <!--biz-->
    <!--must import-->
    <script type="application/javascript" src="../scripts/app.js"></script>
    <script type="application/javascript" src="../scripts/services/AppService.js"></script>
    <script type="application/javascript" src="../scripts/services/EnvService.js"></script>
    <script type="application/javascript" src="../scripts/services/UserService.js"></script>
    <script type="application/javascript" src="../scripts/services/CommonService.js"></script>
    <script type="application/javascript" src="../scripts/services/PermissionService.js"></script>
    <script type="application/javascript" src="../scripts/services/OrganizationService.js"></script>
    <script type="application/javascript" src="../scripts/services/ConsumerService.js"></script>

    <script type="application/javascript" src="../scripts/AppUtils.js"></script>

    <script type="application/javascript" src="../scripts/PageCommon.js"></script>
    <script type="application/javascript" src="../scripts/directive/directive.js"></script>
    <script type="application/javascript" src="../scripts/directive/open-manage-grant-permission-modal-directive.js"></script>
    <script type="application/javascript" src="../scripts/valdr.js"></script>

    <script type="application/javascript" src="../scripts/controller/open/OpenManageController.js"></script>
</body>

</html>main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java
main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java
main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java

## Implementation 4: access to the company's unified login authentication system

This approach assumes that the company already has a unified login authentication system, such as SSO and LDAP. The following SPI must be implemented to access the system, including UserService and UserInfoHolder.

The interfaces are described as follows.

* UserService (Required): User service, used to provide user search-related functions to the Portal
* UserInfoHolder (Required): Get the current login user information, SSO is generally the current login user information on ThreadLocal
* LogoutHandler (Optional): used to implement the logout function
* SsoHeartbeatHandler (Optional): If the Portal page is not refreshed for a long time, the login information will expire. Refresh the login information through this interface

You can refer to `apollo-portal` module's package of [com.ctrip.framework.apollo.portal.spi](https://github.com/apolloconfig/apollo/tree/master/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi) , under this package for four implementations.

1. defaultimpl: default implementation, with only one global apollo account
2. ctrip: ctrip implementation, access to the SSO and the implementation of the user search, query interface
3. springsecurity: spring security implementation, you can add new users, modify the user password, etc.
4. ldap: ldap implementation contributed by [@pandalin](https://github.com/pandalin) and [codepiano](https://github.com/codepiano)

After implementing the relevant interfaces, the AuthConfiguration can be accessed via [com.ctrip.framework.apollo.portal.configuration](https://github.com/apolloconfig/apollo/blob/master/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/configuration/AuthConfiguration.java) to replace the default implementation at runtime.

The idea of accessing SSO is as follows.

1. SSO will provide a jar package, you need to configure a filter
2. filter will intercept all requests and check if you are already logged in
3. if there is no login, then it will jump to the SSO login page
4. After successful login in the SSO login page, it will jump back to the apollo page with the authentication information. 5.
5. enter the SSO filter again, verify the authentication information, save the user's information, and write the user's credentials to a cookie or distributed session to avoid having to log in again next time
6. enter Apollo's code, Apollo's code will call UserInfoHolder.getUser to get the current logged-in user

Note that the above steps 1-5 are all SSO code, not Apollo code, Apollo code only requires you to implement step 6.

>Note: The runtime use of different implementations is achieved by [Profiles](http://docs.spring.io/autorepo/docs/spring-boot/current/reference/html/boot-features-profiles.html). For example, if your own sso implementation is in the `custom` profile, you can specify -Dapollo_profile=github,custom in the packaging script. profile. Also note that in [AuthConfiguration](https://github.com/apolloconfig/apollo/blob/master/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/configuration/AuthConfiguration.java) to modify the default implementation of the condition
>, from `@ConditionalOnMissingProfile({"ctrip", "auth", "ldap"})` to `@ConditionalOnMissingProfile({"ctrip", "auth", "ldap", "custom"})`.

~~~

#### 13. edit

~~~
{
 "path": "/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java",
 "old": "      Assert.assertEquals(msg, e.getMessage());\n      throw e;\n    }\n  }\n\n}",
 "new": "      Assert.assertEquals(msg, e.getMessage());\n      throw e;\n    }\n  }\n\n  @Test\n  public void testUpdateExistingUserWithoutPassword() {\n    UserPO user = new UserPO();\n    user.setUsername(\"username\");\n    user.setEnabled(0);\n\n    Mockito.when(userService.findByUserId(\"username\")).thenReturn(new UserInfo(\"username\"));\n\n    userInfoController.createOrUpdateUser(user);\n\n    Mockito.verify(userService).createOrUpdate(user);\n    Mockito.verifyNoInteractions(userPasswordChecker);\n  }\n\n  @Test(expected = BadRequestException.class)\n  public void testCreateUserWithoutPassword() {\n    UserPO user = new UserPO();\n    user.setUsername(\"username\");\n\n    userInfoController.createOrUpdateUser(user);\n  }\n\n  @Test(expected = BadRequestException.class)\n  public void testCreateOrUpdateUserWithoutUsername() {\n    UserPO user = new UserPO();\n    user.setPassword(\"password\");\n\n    userInfoController.createOrUpdateUser(user);\n  }\n\n  @Test\n  public void testSearchUsersIncludingInactiveUsers() {\n    List<UserInfo> users = Collections.singletonList(new UserInfo(\"test\"));\n    Mockito.when(userService.searchUsers(\"\", 0, 10, true)).thenReturn(users);\n\n    Assert.assertSame(users, userInfoController.searchUsersByKeyword(\"\", true, 0, 10));\n  }\n}"
}
~~~

**Result 13**

~~~
Edited /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java",
 "old": "import com.ctrip.framework.apollo.portal.entity.po.UserPO;",
 "new": "import com.ctrip.framework.apollo.portal.entity.bo.UserInfo;\nimport com.ctrip.framework.apollo.portal.entity.po.UserPO;"
}
~~~

**Result 14**

~~~
Edited /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java",
 "old": "import org.junit.Assert;",
 "new": "import java.util.Collections;\nimport java.util.List;\nimport org.junit.Assert;"
}
~~~

**Result 15**

~~~
Edited /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/UserServiceTest.java",
 "content": "/*\n * Copyright 2022 Apollo Authors\n *\n * Licensed under the Apache License, Version 2.0 (the \"License\");\n * you may not use this file except in compliance with the License.\n * You may obtain a copy of the License at\n *\n * http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n *\n */\npackage com.ctrip.framework.apollo.portal.spi;\n\nimport static org.junit.Assert.assertEquals;\nimport static org.junit.Assert.assertTrue;\n\nimport com.ctrip.framework.apollo.portal.AbstractIntegrationTest;\nimport com.ctrip.framework.apollo.portal.entity.bo.UserInfo;\nimport com.ctrip.framework.apollo.portal.entity.po.UserPO;\nimport com.ctrip.framework.apollo.portal.repository.AuthorityRepository;\nimport com.ctrip.framework.apollo.portal.repository.UserRepository;\nimport com.ctrip.framework.apollo.portal.spi.defaultimpl.DefaultUserService;\nimport com.ctrip.framework.apollo.portal.spi.oidc.OidcLocalUserServiceImpl;\nimport com.ctrip.framework.apollo.portal.spi.springsecurity.SpringSecurityUserService;\nimport com.fasterxml.jackson.databind.ObjectMapper;\nimport java.util.Arrays;\nimport java.util.Collections;\nimport java.util.HashSet;\nimport java.util.List;\nimport java.util.Set;\nimport java.util.stream.Collectors;\nimport org.junit.Before;\nimport org.junit.Test;\nimport org.springframework.beans.factory.annotation.Autowired;\nimport org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;\nimport org.springframework.security.crypto.password.PasswordEncoder;\nimport org.springframework.test.context.jdbc.Sql;\n\n@Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)\n@Sql(scripts = \"/sql/cleanup.sql\", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)\npublic class UserServiceTest extends AbstractIntegrationTest {\n\n  private final PasswordEncoder passwordEncoder = new BCryptPasswordEncoder(4);\n  private final ObjectMapper objectMapper = new ObjectMapper();\n\n  @Autowired\n  private UserRepository userRepository;\n  @Autowired\n  private AuthorityRepository authorityRepository;\n\n  private SpringSecurityUserService springSecurityUserService;\n  private List<UserService> databaseUserServices;\n\n  @Before\n  public void setUp() {\n    springSecurityUserService = new SpringSecurityUserService(passwordEncoder, userRepository,\n        authorityRepository);\n    databaseUserServices = Arrays.asList(springSecurityUserService,\n        new OidcLocalUserServiceImpl(null, userRepository));\n  }\n\n  @Test\n  public void testSearchAllUsers() {\n    saveUser(\"apollo\", \"admin user\", \"[email removed]\", 1);\n    saveUser(\"test\", \"test user\", \"[email removed]\", 0);\n\n    for (UserService userService : databaseUserServices) {\n      List<UserInfo> users = userService.searchUsers(\"\", 0, 10, true);\n      assertEquals(ids(\"apollo\", \"test\"), ids(users));\n      for (UserInfo user : users) {\n        assertEquals(\"apollo\".equals(user.getUserId()) ? 1 : 0, user.getEnabled());\n      }\n      assertEquals(ids(\"apollo\"), ids(userService.searchUsers(\"\", 0, 10, false)));\n      assertEquals(ids(\"apollo\"), ids(userService.searchUsers(\"\", 0, 10)));\n    }\n  }\n\n  @Test\n  public void testSearchAllUsersIsNotTruncated() {\n    for (int i = 0; i < 25; i++) {\n      saveUser(\"user\" + i, \"name\" + i, \"email\" + i, i % 2);\n    }\n\n    for (UserService userService : databaseUserServices) {\n      assertEquals(25, userService.searchUsers(\"\", 0, 10, true).size());\n      assertEquals(25, userService.searchUsers(null, 0, 10, true).size());\n    }\n  }\n\n  @Test\n  public void testSearchByKeyword() {\n    saveUser(\"apollo\", \"admin user\", \"[email removed]\", 1);\n    saveUser(\"test\", \"test user\", \"[email removed]\", 0);\n\n    for (UserService userService : databaseUserServices) {\n      // matches both the username and the display name\n      assertEquals(ids(\"test\"), ids(userService.searchUsers(\"test\", 0, 10, true)));\n      // matches the display name only\n      assertEquals(ids(\"apollo\", \"test\"), ids(userService.searchUsers(\"user\", 0, 10, true)));\n      assertTrue(userService.searchUsers(\"test\", 0, 10, false).isEmpty());\n      assertTrue(userService.searchUsers(\"test\", 0, 10).isEmpty());\n      assertTrue(userService.searchUsers(\"nobody\", 0, 10, true).isEmpty());\n    }\n  }\n\n  @Test\n  public void testFindDisabledUser() {\n    saveUser(\"test\", \"test user\", \"[email removed]\", 0);\n\n    for (UserService userService : databaseUserServices) {\n      assertEquals(0, userService.findByUserId(\"test\").getEnabled());\n      assertEquals(0,\n          userService.findByUserIds(Collections.singletonList(\"test\")).get(0).getEnabled());\n    }\n  }\n\n  @Test\n  public void testUsersWithoutStatusAreEnabled() {\n    UserService userService = new DefaultUserService();\n\n    assertEquals(1, userService.findByUserId(\"apollo\").getEnabled());\n    assertEquals(1, userService.searchUsers(\"\", 0, 10, true).get(0).getEnabled());\n  }\n\n  @Test\n  public void testCreateUser() throws Exception {\n    createOrUpdate(\"{\\\"username\\\":\\\"a\\\",\\\"userDisplayName\\\":\\\"A\\\",\\\"password\\\":\\\"p\\\",\"\n        + \"\\\"email\\\":\\\"[email removed]\\\"}\");\n    createOrUpdate(\"{\\\"username\\\":\\\"b\\\",\\\"userDisplayName\\\":\\\"B\\\",\\\"password\\\":\\\"p\\\",\"\n        + \"\\\"email\\\":\\\"[email removed]\\\",\\\"enabled\\\":0}\");\n    createOrUpdate(\"{\\\"username\\\":\\\"c\\\",\\\"userDisplayName\\\":\\\"C\\\",\\\"password\\\":\\\"p\\\",\"\n        + \"\\\"email\\\":\\\"[email removed]\\\",\\\"enabled\\\":1}\");\n\n    assertEquals(1, userRepository.findByUsername(\"a\").getEnabled());\n    assertEquals(0, userRepository.findByUsername(\"b\").getEnabled());\n    assertEquals(1, userRepository.findByUsername(\"c\").getEnabled());\n    assertTrue(passwordEncoder.matches(\"p\", userRepository.findByUsername(\"b\").getPassword()));\n  }\n\n  @Test\n  public void testToggleEnabled() throws Exception {\n    saveUser(\"test\", \"test user\", \"[email removed]\", 1);\n\n    createOrUpdate(\"{\\\"username\\\":\\\"test\\\",\\\"enabled\\\":0}\");\n    assertUser(\"test user\", \"[email removed]\", \"old\", 0);\n\n    createOrUpdate(\"{\\\"username\\\":\\\"test\\\",\\\"password\\\":\\\"\\\",\\\"enabled\\\":1}\");\n    assertUser(\"test user\", \"[email removed]\", \"old\", 1);\n  }\n\n  @Test\n  public void testUpdateWithoutEnabledKeepsStatus() throws Exception {\n    saveUser(\"test\", \"test user\", \"[email removed]\", 0);\n\n    createOrUpdate(\"{\\\"username\\\":\\\"test\\\",\\\"userDisplayName\\\":\\\"new name\\\",\"\n        + \"\\\"password\\\":\\\"new\\\",\\\"email\\\":\\\"[email removed]\\\"}\");\n\n    assertUser(\"new name\", \"[email removed]\", \"new\", 0);\n  }\n\n  @Test\n  public void testSearchUsersApi() {\n    UserInfo[] users = restTemplate\n        .getForObject(url(\"/users?keyword=&includeInactiveUsers=true\"), UserInfo[].class);\n    assertEquals(1, users.length);\n    assertEquals(1, users[0].getEnabled());\n\n    assertEquals(1, restTemplate.getForObject(url(\"/users?keyword=\"), UserInfo[].class).length);\n  }\n\n  private void createOrUpdate(String json) throws Exception {\n    springSecurityUserService.createOrUpdate(objectMapper.readValue(json, UserPO.class));\n  }\n\n  private void assertUser(String displayName, String email, String password, int enabled) {\n    UserPO user = userRepository.findByUsername(\"test\");\n    assertEquals(displayName, user.getUserDisplayName());\n    assertEquals(email, user.getEmail());\n    assertTrue(passwordEncoder.matches(password, user.getPassword()));\n    assertEquals(enabled, user.getEnabled());\n  }\n\n  private void saveUser(String username, String displayName, String email, int enabled) {\n    UserPO user = new UserPO();\n    user.setUsername(username);\n    user.setUserDisplayName(displayName);\n    user.setEmail(email);\n    user.setPassword(passwordEncoder.encode(\"old\"));\n    user.setEnabled(enabled);\n    userRepository.save(user);\n  }\n\n  private static Set<String> ids(String... ids) {\n    return new HashSet<>(Arrays.asList(ids));\n  }\n\n  private static Set<String> ids(List<UserInfo> users) {\n    return users.stream().map(UserInfo::getUserId).collect(Collectors.toSet());\n  }\n}\n"
}
~~~

**Result 16**

~~~
Created /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/UserServiceTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
Now the backend.
~~~

#### 17. bash

~~~
cd /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal; grep -n "" spi/oidc/OidcLocalUserServiceImpl.java | sed -n 86,125p; grep -n "DataIntegrity\|IllegalArg" -r /testbed/apollo-common/src/main/java | head
~~~

**Result 17**

~~~
exit code 0, 0.2s
86:    this.updateUserInfoInternal(newUserInfo);
87:  }
88:
89:  @Override
90:  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
91:    List<UserPO> users = this.findUsers(keyword);
92:    if (CollectionUtils.isEmpty(users)) {
93:      return Collections.emptyList();
94:    }
95:    return users.stream().map(UserPO::toUserInfo)
96:        .collect(Collectors.toList());
97:  }
98:
99:  private List<UserPO> findUsers(String keyword) {
100:    if (StringUtils.isEmpty(keyword)) {
101:      return userRepository.findFirst20ByEnabled(1);
102:    }
103:    Map<Long, UserPO> users = new HashMap<>();
104:    List<UserPO> byUsername = userRepository
105:        .findByUsernameLikeAndEnabled("%" + keyword + "%", 1);
106:    List<UserPO> byUserDisplayName = userRepository
107:        .findByUserDisplayNameLikeAndEnabled("%" + keyword + "%", 1);
108:    if (!CollectionUtils.isEmpty(byUsername)) {
109:      for (UserPO user : byUsername) {
110:        users.put(user.getId(), user);
111:      }
112:    }
113:    if (!CollectionUtils.isEmpty(byUserDisplayName)) {
114:      for (UserPO user : byUserDisplayName) {
115:        users.put(user.getId(), user);
116:      }
117:    }
118:    return new ArrayList<>(users.values());
119:  }
120:
121:  @Override
122:  public UserInfo findByUserId(String userId) {
123:    UserPO userPO = userRepository.findByUsername(userId);
124:    return userPO == null ? null : userPO.toUserInfo();
125:  }
/testbed/apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/BeanUtils.java:113:          throw new IllegalArgumentException("Could not find the key");
/testbed/apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/BeanUtils.java:143:          throw new IllegalArgumentException("Could not find the key");
/testbed/apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/BeanUtils.java:175:          throw new IllegalArgumentException("Could not find the key");
/testbed/apollo-common/src/main/java/com/ctrip/framework/apollo/common/http/MultiResponseEntity.java:47:      throw new IllegalArgumentException("sub response entity can not be null");

~~~

#### 18. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java",
 "old": "  List<UserInfo> searchUsers(String keyword, int offset, int limit);\n",
 "new": "  /**\n   * search the active users\n   */\n  List<UserInfo> searchUsers(String keyword, int offset, int limit);\n\n  /**\n   * search users, optionally including the inactive (disabled) ones\n   * <p>\n   * Implementations which have no concept of inactive users don't need to override this method.\n   *\n   * @param includeInactiveUsers whether the inactive users should be returned as well\n   */\n  default List<UserInfo> searchUsers(String keyword, int offset, int limit,\n      boolean includeInactiveUsers) {\n    return searchUsers(keyword, offset, limit);\n  }\n"
}
~~~

**Result 18**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java",
 "old": "  List<UserPO> findByUsernameLikeAndEnabled(String username, int enabled);\n\n  List<UserPO> findByUserDisplayNameLikeAndEnabled(String userDisplayName, int enabled);\n",
 "new": "  @Override\n  List<UserPO> findAll();\n\n  List<UserPO> findByUsernameLike(String username);\n\n  List<UserPO> findByUsernameLikeAndEnabled(String username, int enabled);\n\n  List<UserPO> findByUserDisplayNameLike(String userDisplayName);\n\n  List<UserPO> findByUserDisplayNameLikeAndEnabled(String userDisplayName, int enabled);\n"
}
~~~

**Result 19**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java",
 "old": "  private int enabled;\n",
 "new": "  private Integer enabled;\n"
}
~~~

**Result 20**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java",
 "old": "  public int getEnabled() {\n    return enabled;\n  }\n\n  public void setEnabled(int enabled) {\n    this.enabled = enabled;\n  }\n",
 "new": "  public int getEnabled() {\n    return enabled == null ? 0 : enabled;\n  }\n\n  public void setEnabled(Integer enabled) {\n    this.enabled = enabled;\n  }\n\n  /**\n   * @return whether the enabled status is specified, e.g. it is not when absent from a request\n   */\n  public boolean hasEnabled() {\n    return enabled != null;\n  }\n"
}
~~~

**Result 21**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java",
 "old": "    userInfo.setEmail(this.getEmail());\n",
 "new": "    userInfo.setEmail(this.getEmail());\n    userInfo.setEnabled(this.getEnabled());\n"
}
~~~

**Result 22**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java",
 "old": "  private String email;\n\n  public UserInfo() {",
 "new": "  private String email;\n  /**\n   * 1: enabled, 0: disabled. Users are enabled unless their source (e.g. the Users table) says\n   * otherwise.\n   */\n  private int enabled = 1;\n\n  public UserInfo() {"
}
~~~

**Result 23**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java",
 "old": "    this.email = email;\n  }\n",
 "new": "    this.email = email;\n  }\n\n  public int getEnabled() {\n    return enabled;\n  }\n\n  public void setEnabled(int enabled) {\n    this.enabled = enabled;\n  }\n"
}
~~~

**Result 24**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java",
 "old": "  @Transactional\n  public void createOrUpdate(UserPO user) {\n    String username = user.getUsername();\n    String newPassword = passwordEncoder.encode(user.getPassword());\n\n    UserPO managedUser = userRepository.findByUsername(username);\n    if (managedUser == null) {\n      user.setPassword(newPassword);\n      user.setEnabled(1);\n      userRepository.save(user);",
 "new": "  /**\n   * Create the user if it doesn't exist, in which case it is enabled unless specified otherwise.\n   * Otherwise update it, the fields which are not specified are left unchanged.\n   */\n  @Transactional\n  public void createOrUpdate(UserPO user) {\n    String username = user.getUsername();\n\n    UserPO managedUser = userRepository.findByUsername(username);\n    if (managedUser == null) {\n      user.setPassword(passwordEncoder.encode(user.getPassword()));\n      if (!user.hasEnabled()) {\n        user.setEnabled(1);\n      }\n      userRepository.save(user);"
}
~~~

**Result 25**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java",
 "old": "      managedUser.setPassword(newPassword);\n      managedUser.setEmail(user.getEmail());\n      managedUser.setUserDisplayName(user.getUserDisplayName());\n      userRepository.save(managedUser);\n    }\n  }\n\n  @Override\n  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {\n    List<UserPO> users = this.findUsers(keyword);",
 "new": "      if (!StringUtils.isEmpty(user.getPassword())) {\n        managedUser.setPassword(passwordEncoder.encode(user.getPassword()));\n      }\n      if (user.getEmail() != null) {\n        managedUser.setEmail(user.getEmail());\n      }\n      if (user.getUserDisplayName() != null) {\n        managedUser.setUserDisplayName(user.getUserDisplayName());\n      }\n      if (user.hasEnabled()) {\n        managedUser.setEnabled(user.getEnabled());\n      }\n      userRepository.save(managedUser);\n    }\n  }\n\n  @Override\n  public List<UserInfo> searchUsers(String keyword, int offset, int limit) {\n    return this.searchUsers(keyword, offset, limit, false);\n  }\n\n  @Override\n  public List<UserInfo> searchUsers(String keyword, int offset, int limit,\n      boolean includeInactiveUsers) {\n    List<UserPO> users = this.findUsers(keyword, includeInactiveUsers);"
}
~~~

**Result 26**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java",
 "old": "  private List<UserPO> findUsers(String keyword) {\n    if (StringUtils.isEmpty(keyword)) {\n      return userRepository.findFirst20ByEnabled(1);\n    }\n    Map<Long, UserPO> users = new HashMap<>();\n    List<UserPO> byUsername = userRepository\n        .findByUsernameLikeAndEnabled(\"%\" + keyword + \"%\", 1);\n    List<UserPO> byUserDisplayName = userRepository\n        .findByUserDisplayNameLikeAndEnabled(\"%\" + keyword + \"%\", 1);",
 "new": "  private List<UserPO> findUsers(String keyword, boolean includeInactiveUsers) {\n    if (StringUtils.isEmpty(keyword)) {\n      return includeInactiveUsers ? userRepository.findAll()\n          : userRepository.findFirst20ByEnabled(1);\n    }\n    Map<Long, UserPO> users = new HashMap<>();\n    String pattern = \"%\" + keyword + \"%\";\n    List<UserPO> byUsername = includeInactiveUsers\n        ? userRepository.findByUsernameLike(pattern)\n        : userRepository.findByUsernameLikeAndEnabled(pattern, 1);\n    List<UserPO> byUserDisplayName = includeInactiveUsers\n        ? userRepository.findByUserDisplayNameLike(pattern)\n        : userRepository.findByUserDisplayNameLikeAndEnabled(pattern, 1);"
}
~~~

**Result 27**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java",
 "old": "  private List<UserPO> findUsers(String keyword) {\n    if (StringUtils.isEmpty(keyword)) {\n      return userRepository.findFirst20ByEnabled(1);\n    }\n    Map<Long, UserPO> users = new HashMap<>();\n    List<UserPO> byUsername = userRepository\n        .findByUsernameLikeAndEnabled(\"%\" + keyword + \"%\", 1);\n    List<UserPO> byUserDisplayName = userRepository\n        .findByUserDisplayNameLikeAndEnabled(\"%\" + keyword + \"%\", 1);",
 "new": "  private List<UserPO> findUsers(String keyword, boolean includeInactiveUsers) {\n    if (StringUtils.isEmpty(keyword)) {\n      return includeInactiveUsers ? userRepository.findAll()\n          : userRepository.findFirst20ByEnabled(1);\n    }\n    Map<Long, UserPO> users = new HashMap<>();\n    String pattern = \"%\" + keyword + \"%\";\n    List<UserPO> byUsername = includeInactiveUsers\n        ? userRepository.findByUsernameLike(pattern)\n        : userRepository.findByUsernameLikeAndEnabled(pattern, 1);\n    List<UserPO> byUserDisplayName = includeInactiveUsers\n        ? userRepository.findByUserDisplayNameLike(pattern)\n        : userRepository.findByUserDisplayNameLikeAndEnabled(pattern, 1);"
}
~~~

**Result 28**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java",
 "old": "    List<UserPO> users = this.findUsers(keyword);",
 "new": "    return this.searchUsers(keyword, offset, limit, false);\n  }\n\n  @Override\n  public List<UserInfo> searchUsers(String keyword, int offset, int limit,\n      boolean includeInactiveUsers) {\n    List<UserPO> users = this.findUsers(keyword, includeInactiveUsers);"
}
~~~

**Result 29**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java",
 "old": "    if (StringUtils.isContainEmpty(user.getUsername(), user.getPassword())) {\n      throw new BadRequestException(\"Username and password can not be empty.\");\n    }\n\n    CheckResult pwdCheckRes = passwordChecker.checkWeakPassword(user.getPassword());\n    if (!pwdCheckRes.isSuccess()) {\n      throw new BadRequestException(pwdCheckRes.getMessage());\n    }\n",
 "new": "    if (StringUtils.isEmpty(user.getUsername())) {\n      throw new BadRequestException(\"Username and password can not be empty.\");\n    }\n\n    if (StringUtils.isEmpty(user.getPassword())) {\n      // the password is only optional for existing users, whose current password is kept\n      if (userService.findByUserId(user.getUsername()) == null) {\n        throw new BadRequestException(\"Username and password can not be empty.\");\n      }\n    } else {\n      CheckResult pwdCheckRes = passwordChecker.checkWeakPassword(user.getPassword());\n      if (!pwdCheckRes.isSuccess()) {\n        throw new BadRequestException(pwdCheckRes.getMessage());\n      }\n    }\n"
}
~~~

**Result 30**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java",
 "old": "      @RequestParam(value = \"offset\", defaultValue = \"0\") int offset,\n      @RequestParam(value = \"limit\", defaultValue = \"10\") int limit) {\n    return userService.searchUsers(keyword, offset, limit);",
 "new": "      @RequestParam(value = \"includeInactiveUsers\", defaultValue = \"false\") boolean includeInactiveUsers,\n      @RequestParam(value = \"offset\", defaultValue = \"0\") int offset,\n      @RequestParam(value = \"limit\", defaultValue = \"10\") int limit) {\n    return userService.searchUsers(keyword, offset, limit, includeInactiveUsers);"
}
~~~

**Result 31**

~~~
Edited /testbed/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java (1 replacement(s)).
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; grep -n \"isEmpty\\|isContainEmpty\" -A8 apollo-core/src/main/java/com/ctrip/framework/apollo/core/utils/StringUtils.java | head -50; mvn -o -q -pl apollo-portal -am test -Dtest='UserInfoControllerTest,UserServiceTest' -DfailIfNoTests=false 2>&1 | grep -E \"Tests|FAIL|ERROR.*(Test|java|COMP)|BUILD\" | head -40; grep -h \"tests=\" apollo-portal/target/surefire-reports/*User*.xml | grep testsuite | cut -c1-400",
 "timeout_s": 900
}
~~~

**Result 32**

~~~
exit code 0, 38.9s
32:   * StringUtils.isEmpty(null)      = true
33:   * StringUtils.isEmpty("")        = true
34:   * StringUtils.isEmpty(" ")       = false
35:   * StringUtils.isEmpty("bob")     = false
36:   * StringUtils.isEmpty("  bob  ") = false
37-   * </pre>
38-   *
39-   * <p>
40-   * NOTE: This method changed in Lang version 2.0. It no longer trims the String. That functionality is available in isBlank().
41-   * </p>
42-   *
43-   * @param str the String to check, may be null
44-   * @return <code>true</code> if the String is empty or null
--
46:  public static boolean isEmpty(String str) {
47-    return str == null || str.length() == 0;
48-  }
49-
50-
51:  public static boolean isContainEmpty(String... args){
52-    if (args == null){
53-      return false;
54-    }
55-
56-    for (String arg: args){
57-      if (arg == null || "".equals(arg)){
58-        return true;
59-      }
--
117:    return isEmpty(ts) ? null : ts;
118-  }
119-
120-  /**
121-   * <p>
122-   * Removes control characters (char &lt;= 32) from both ends of this String returning an empty String ("") if the String is empty
123-   * ("") after the trim or if it is <code>null</code>.
124-   *
125-   * <p>
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="com.ctrip.framework.apollo.portal.controller.UserInfoControllerTest" time="0.218" tests="6" errors="0" skipped="0" failures="0">
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="com.ctrip.framework.apollo.portal.spi.UserServiceTest" time="18.254" tests="9" errors="0" skipped="0" failures="0">

~~~

**Assistant**

~~~
Backend is green. Now the page, its strings and the docs.
~~~

#### 33. bash

~~~
cd /testbed/apollo-portal/src/main/resources/static; sed -n 36,105p user-manage.html | grep -n "" | head -3; grep -n "apollorequiredfield" -A12 scripts/directive/directive.js | head -20; grep -n 'type="radio"' -r --include=*.html . | head -4; grep -n "has_root_permission" -B1 -A3 scripts/services/PermissionService.js; tail -c 200 scripts/services/UserService.js; ls ~/.m2/repository/org/mozilla ~/.m2/repository/org/openjdk 2>/dev/null; java -version 2>&1 | head -1
~~~

**Result 33**

~~~
exit code 0, 0.5s
1:    <div class="container-fluid apollo-container" ng-controller="UserController">
2:        <div class="col-md-8 col-md-offset-2 panel">
3:            <section class="panel-body" ng-show="isRootUser">
227:directive_module.directive('apollorequiredfield', function ($compile, $window) {
228-    return {
229-        restrict: 'E',
230-        template: '<strong style="color: red">*</strong>',
231-        transclude: true,
232-        replace: true
233-    }
234-});
235-
236-/**  确认框 */
237-directive_module.directive('apolloconfirmdialog', function ($compile, $window, $sce,$translate,AppUtil) {
238-    return {
239-        restrict: 'E',
./views/component/merge-and-publish-modal.html:31:                        <input type="radio" name="deleteBranch" ng-checked="!toReleaseNamespace.mergeAfterDeleteBranch ||
./views/component/merge-and-publish-modal.html:38:                        <input type="radio" name="deleteBranch"
./views/component/gray-release-rules-modal.html:46:                            <input type="radio" name="ApplyToAllInstances" value="false"
./views/component/gray-release-rules-modal.html:52:                            <input type="radio" name="ApplyToAllInstances" value="true"
37-        },
38:        has_root_permission:{
39-            method: 'GET',
40-            url: AppUtil.prefixPath() + '/permissions/root'
41-        },
--
242-        },
243:        has_root_permission: function () {
244-            var d = $q.defer();
245:            permission_resource.has_root_permission({ },
246-                                                         function (result) {
247-                                                             d.resolve(result);
248-                                                         }, function (result) {
                          function (result) {
                                         d.reject(result);
                                     });
            return d.promise;
        }
    }
}]);
openjdk version "1.8.0_462"

~~~

#### 34. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/scripts/services/UserService.js",
 "old": "            method: 'GET',\n            url: AppUtil.prefixPath() + '/users'\n        },",
 "new": "            method: 'GET',\n            isArray: true,\n            url: AppUtil.prefixPath() + '/users'\n        },"
}
~~~

**Result 34**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/scripts/services/UserService.js (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/scripts/services/UserService.js",
 "old": "        find_users: function (keyword) {\n            var d = $q.defer();\n            user_resource.find_users({\n                                         keyword: keyword\n                                     },",
 "new": "        find_users: function (keyword, includeInactiveUsers) {\n            var d = $q.defer();\n            user_resource.find_users({\n                                         keyword: keyword,\n                                         includeInactiveUsers: !!includeInactiveUsers\n                                     },"
}
~~~

**Result 35**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/scripts/services/UserService.js (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/scripts/controller/UserController.js",
 "old": "    $scope.user = {};\n\n    initPermission();\n\n    function initPermission() {\n        PermissionService.has_root_permission()\n        .then(function (result) {\n            $scope.isRootUser = result.hasPermission;\n        })\n    }\n\n    $scope.createOrUpdateUser = function () {\n        UserService.createOrUpdateUser($scope.user).then(function (result) {\n            toastr.success($translate.instant('UserMange.Created'));\n        }, function (result) {\n            AppUtil.showErrorMsg(result, $translate.instant('UserMange.CreateFailed'));\n        })\n\n    }\n}",
 "new": "    var PAGE_SIZE = 20;\n\n    // LIST: show all the users, CREATE: add a new user, EDIT: edit an existing user\n    $scope.view = 'LIST';\n    $scope.users = [];\n    $scope.user = {};\n    $scope.search = {keyword: ''};\n    $scope.displayLimit = PAGE_SIZE;\n    $scope.submitBtnDisabled = false;\n\n    $scope.matchKeyword = matchKeyword;\n    $scope.resetDisplayLimit = resetDisplayLimit;\n    $scope.showMore = showMore;\n    $scope.goToCreate = goToCreate;\n    $scope.goToEdit = goToEdit;\n    $scope.backToList = backToList;\n    $scope.createOrUpdateUser = createOrUpdateUser;\n\n    initPermission();\n\n    function initPermission() {\n        PermissionService.has_root_permission()\n        .then(function (result) {\n            $scope.isRootUser = result.hasPermission;\n            if ($scope.isRootUser) {\n                loadUsers();\n            }\n        })\n    }\n\n    function loadUsers() {\n        return UserService.find_users('', true).then(function (result) {\n            $scope.users = result;\n        }, function (result) {\n            AppUtil.showErrorMsg(result, $translate.instant('UserMange.LoadFailed'));\n        });\n    }\n\n    function matchKeyword(user) {\n        var keyword = ($scope.search.keyword || '').toLowerCase();\n        return [user.userId, user.name, user.email].some(function (value) {\n            return (value || '').toLowerCase().indexOf(keyword) >= 0;\n        });\n    }\n\n    function resetDisplayLimit() {\n        $scope.displayLimit = PAGE_SIZE;\n    }\n\n    function showMore() {\n        $scope.displayLimit += PAGE_SIZE;\n    }\n\n    function goToCreate() {\n        showForm('CREATE', {enabled: 1});\n    }\n\n    function goToEdit(user) {\n        showForm('EDIT', {\n            username: user.userId,\n            userDisplayName: user.name,\n            email: user.email,\n            enabled: user.enabled\n        });\n    }\n\n    function showForm(view, user) {\n        $scope.user = user;\n        $scope.view = view;\n    }\n\n    function backToList() {\n        $scope.view = 'LIST';\n        $scope.user = {};\n    }\n\n    function userExists(username) {\n        return $scope.users.some(function (user) {\n            return user.userId.toLowerCase() === username.toLowerCase();\n        });\n    }\n\n    function createOrUpdateUser() {\n        var isCreate = $scope.view === 'CREATE';\n\n        // the api updates the user if it already exists, which is not expected when adding a user\n        if (isCreate && userExists($scope.user.username)) {\n            toastr.warning($translate.instant('UserMange.UserExists'));\n            return;\n        }\n\n        $scope.submitBtnDisabled = true;\n        UserService.createOrUpdateUser($scope.user).then(function () {\n            toastr.success($translate.instant(isCreate ? 'UserMange.Created' : 'UserMange.Updated'));\n            $scope.submitBtnDisabled = false;\n            backToList();\n            loadUsers();\n        }, function (result) {\n            AppUtil.showErrorMsg(result,\n                $translate.instant(isCreate ? 'UserMange.CreateFailed' : 'UserMange.UpdateFailed'));\n            $scope.submitBtnDisabled = false;\n        });\n    }\n}"
}
~~~

**Result 36**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/scripts/controller/UserController.js (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/user-manage.html",
 "old": "                    <form class=\"form-horizontal panel-body\" name=\"appForm\"\n                          valdr-type=\"App\" ng-submit=\"createOrUpdateUser()\">\n                        <div class=\"form-group\" valdr-form-group>\n                            <label class=\"col-sm-2 control-label\">\n                                <apollorequiredfield></apollorequiredfield>\n                                {{'UserMange.UserName' | translate }}\n                            </label>\n                            <div class=\"col-sm-5\">\n                                <input type=\"text\" class=\"form-control\" name=\"username\" ng-model=\"user.username\">\n                                <small>{{'UserMange.UserNameTips' | translate }}</small>\n                            </div>\n                        </div>\n                        <div class=\"form-group\" valdr-form-group>",
 "new": "                    <div class=\"panel-body\" ng-show=\"view === 'LIST'\">\n                        <div class=\"row\">\n                            <div class=\"col-md-6\">\n                                <input type=\"text\" class=\"form-control\" ng-model=\"search.keyword\"\n                                       ng-change=\"resetDisplayLimit()\"\n                                       placeholder=\"{{'UserMange.SearchTips' | translate }}\">\n                            </div>\n                            <div class=\"col-md-6\">\n                                <button type=\"button\" class=\"btn btn-primary pull-right\" ng-click=\"goToCreate()\">\n                                    {{'UserMange.Add' | translate }}\n                                </button>\n                            </div>\n                        </div>\n                        <div class=\"row margin-top10\">\n                            <div class=\"col-md-12\">\n                                <table class=\"table table-hover\">\n                                    <thead>\n                                        <tr>\n                                            <th>{{'UserMange.UserName' | translate }}</th>\n                                            <th>{{'UserMange.UserDisplayName' | translate }}</th>\n                                            <th>{{'UserMange.Email' | translate }}</th>\n                                            <th>{{'UserMange.Enabled' | translate }}</th>\n                                            <th>{{'Common.Operation' | translate }}</th>\n                                        </tr>\n                                    </thead>\n                                    <tbody>\n                                        <tr ng-repeat=\"item in filteredUsers = (users | filter:matchKeyword | orderBy:'userId') | limitTo:displayLimit\">\n                                            <td>{{ item.userId }}</td>\n                                            <td>{{ item.name }}</td>\n                                            <td>{{ item.email }}</td>\n                                            <td>\n                                                <span class=\"label\"\n                                                      ng-class=\"item.enabled ? 'label-success' : 'label-default'\">\n                                                    {{ (item.enabled ? 'UserMange.Enabled' : 'UserMange.Disabled') | translate }}\n                                                </span>\n                                            </td>\n                                            <td>\n                                                <button type=\"button\" class=\"btn btn-default btn-sm\"\n                                                        ng-click=\"goToEdit(item)\">\n                                                    {{'UserMange.Edit' | translate }}\n                                                </button>\n                                            </td>\n                                        </tr>\n                                    </tbody>\n                                </table>\n                                <small>{{'UserMange.Total' | translate }}: {{ filteredUsers.length }}</small>\n                                <button type=\"button\" class=\"btn btn-default btn-sm pull-right\"\n                                        ng-show=\"filteredUsers.length > displayLimit\" ng-click=\"showMore()\">\n                                    {{'Index.LoadMore' | translate }}\n                                </button>\n                            </div>\n                        </div>\n                    </div>\n                    <form class=\"form-horizontal panel-body\" name=\"appForm\" autocomplete=\"off\" novalidate\n                          ng-show=\"view !== 'LIST'\" ng-submit=\"createOrUpdateUser()\">\n                        <div class=\"form-group\">\n                            <label class=\"col-sm-2 control-label\">\n                                <apollorequiredfield></apollorequiredfield>\n                                {{'UserMange.UserName' | translate }}\n                            </label>\n                            <div class=\"col-sm-5\">\n                                <input type=\"text\" class=\"form-control\" name=\"username\" ng-model=\"user.username\"\n                                       required ng-disabled=\"view === 'EDIT'\">\n                            </div>\n                        </div>\n                        <div class=\"form-group\">"
}
~~~

**Result 37**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/user-manage.html (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/user-manage.html",
 "old": "name=\"userDisplayName\" ng-model=\"user.userDisplayName\">\n                            </div>\n                        </div>\n                        <div class=\"form-group\" valdr-form-group>\n                            <label class=\"col-sm-2 control-label\">\n                                <apollorequiredfield></apollorequiredfield>\n                                {{'UserMange.Pwd' | translate }}\n                            </label>\n                            <div class=\"col-sm-5\">\n                                <input type=\"text\" class=\"form-control\" name=\"password\" ng-model=\"user.password\">\n                            </div>\n                        </div>\n                        <div class=\"form-group\" valdr-form-group>\n                            <label class=\"col-sm-2 control-label\">\n                                <apollorequiredfield></apollorequiredfield>\n                                {{'UserMange.Email' | translate }}\n                            </label>\n                            <div class=\"col-sm-5\">\n                                <input type=\"text\" class=\"form-control\" name=\"password\" ng-model=\"user.email\">\n                            </div>\n                        </div>\n",
 "new": "name=\"userDisplayName\" ng-model=\"user.userDisplayName\"\n                                       required>\n                            </div>\n                        </div>\n                        <div class=\"form-group\">\n                            <label class=\"col-sm-2 control-label\">\n                                <apollorequiredfield ng-show=\"view === 'CREATE'\"></apollorequiredfield>\n                                {{'UserMange.Pwd' | translate }}\n                            </label>\n                            <div class=\"col-sm-5\">\n                                <input type=\"text\" class=\"form-control\" name=\"password\" ng-model=\"user.password\"\n                                       ng-required=\"view === 'CREATE'\">\n                                <small ng-show=\"view === 'EDIT'\">{{'UserMange.PwdTips' | translate }}</small>\n                            </div>\n                        </div>\n                        <div class=\"form-group\">\n                            <label class=\"col-sm-2 control-label\">\n                                <apollorequiredfield></apollorequiredfield>\n                                {{'UserMange.Email' | translate }}\n                            </label>\n                            <div class=\"col-sm-5\">\n                                <input type=\"text\" class=\"form-control\" name=\"email\" ng-model=\"user.email\" required>\n                            </div>\n                        </div>\n                        <div class=\"form-group\">\n                            <label class=\"col-sm-2 control-label\">\n                                {{'UserMange.Enabled' | translate }}\n                            </label>\n                            <div class=\"col-sm-5 checkbox\">\n                                <label>\n                                    <input type=\"checkbox\" name=\"enabled\" ng-model=\"user.enabled\"\n                                           ng-true-value=\"1\" ng-false-value=\"0\">\n                                    {{ (user.enabled ? 'UserMange.Enabled' : 'UserMange.Disabled') | translate }}\n                                </label>\n                            </div>\n                        </div>\n"
}
~~~

**Result 38**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/user-manage.html (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/user-manage.html",
 "old": "{{'Common.Submit' | translate }}\n                                </button>\n",
 "new": "{{'Common.Submit' | translate }}\n                                </button>\n                                <button type=\"button\" class=\"btn btn-default\" ng-click=\"backToList()\">\n                                    {{'Common.Cancel' | translate }}\n                                </button>\n"
}
~~~

**Result 39**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/user-manage.html (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/i18n/en.json",
 "old": "  \"UserMange.UserNameTips\": \"If the user name entered does not exist, will create a new one. If it already exists, then it will be updated.\",\n  \"UserMange.Pwd\": \"Password\",\n  \"UserMange.Email\": \"Email\",\n  \"UserMange.Created\": \"Create user successfully\",\n  \"UserMange.CreateFailed\": \"Failed to create user\",",
 "new": "  \"UserMange.Pwd\": \"Password\",\n  \"UserMange.PwdTips\": \"Leave it blank to keep the current password\",\n  \"UserMange.Email\": \"Email\",\n  \"UserMange.Enabled\": \"Enabled\",\n  \"UserMange.Disabled\": \"Disabled\",\n  \"UserMange.Add\": \"Add User\",\n  \"UserMange.Edit\": \"Edit\",\n  \"UserMange.Total\": \"Total\",\n  \"UserMange.SearchTips\": \"Filter by login name, display name or email\",\n  \"UserMange.LoadFailed\": \"Failed to load users\",\n  \"UserMange.UserExists\": \"The user already exists\",\n  \"UserMange.Created\": \"Create user successfully\",\n  \"UserMange.CreateFailed\": \"Failed to create user\",\n  \"UserMange.Updated\": \"Update user successfully\",\n  \"UserMange.UpdateFailed\": \"Failed to update user\","
}
~~~

**Result 40**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/i18n/en.json (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "/testbed/apollo-portal/src/main/resources/static/i18n/zh-CN.json",
 "old": "  \"UserMange.UserNameTips\": \"输入的用户名如果不存在，则新建。若已存在，则更新。\",\n  \"UserMange.Pwd\": \"密码\",\n  \"UserMange.Email\": \"邮箱\",\n  \"UserMange.Created\": \"创建用户成功\",\n  \"UserMange.CreateFailed\": \"创建用户失败\",",
 "new": "  \"UserMange.Pwd\": \"密码\",\n  \"UserMange.PwdTips\": \"留空则保持当前密码不变\",\n  \"UserMange.Email\": \"邮箱\",\n  \"UserMange.Enabled\": \"启用\",\n  \"UserMange.Disabled\": \"禁用\",\n  \"UserMange.Add\": \"添加用户\",\n  \"UserMange.Edit\": \"编辑\",\n  \"UserMange.Total\": \"总数\",\n  \"UserMange.SearchTips\": \"按登录账户、用户名称或邮箱过滤\",\n  \"UserMange.LoadFailed\": \"加载用户列表失败\",\n  \"UserMange.UserExists\": \"用户已存在\",\n  \"UserMange.Created\": \"创建用户成功\",\n  \"UserMange.CreateFailed\": \"创建用户失败\",\n  \"UserMange.Updated\": \"更新用户成功\",\n  \"UserMange.UpdateFailed\": \"更新用户失败\","
}
~~~

**Result 41**

~~~
Edited /testbed/apollo-portal/src/main/resources/static/i18n/zh-CN.json (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "/testbed/docs/en/development/portal-how-to-implement-user-login-function.md",
 "old": "Super Administrator can add users by opening `Administrator Tools - User Management` after logging into the system.\n\n### 4. Change user password\n\nAfter logging in, open `Administrator Tools - User Management` and enter the user name and password to change the user's password, we recommend",
 "new": "Super Administrator can view all the users by opening `Administrator Tools - User Management` after logging into the system, and add users by clicking `Add User`.\n\n### 4. Edit users\n\nAfter logging in, open `Administrator Tools - User Management` and click `Edit` of the user to change the user's display name, email and password, or to enable/disable the user. The password is kept unchanged if it is left blank. We recommend"
}
~~~

**Result 42**

~~~
Edited /testbed/docs/en/development/portal-how-to-implement-user-login-function.md (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "/testbed/docs/zh/development/portal-how-to-implement-user-login-function.md",
 "old": "超级管理员登录系统后打开`管理员工具 - 用户管理`即可添加用户。\n\n### 4. 修改用户密码\n\n超级管理员登录系统后打开`管理员工具 - 用户管理`，输入用户名和密码后即可修改用户密码，建议",
 "new": "超级管理员登录系统后打开`管理员工具 - 用户管理`即可查看所有用户，点击`添加用户`即可添加用户。\n\n### 4. 编辑用户\n\n超级管理员登录系统后打开`管理员工具 - 用户管理`，点击用户对应的`编辑`即可修改用户名称、邮箱和密码，或者启用/禁用该用户，密码留空则保持不变。建议"
}
~~~

**Result 43**

~~~
Edited /testbed/docs/zh/development/portal-how-to-implement-user-login-function.md (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "/testbed/CHANGES.md",
 "old": "(https://github.com/apolloconfig/apollo/pull/4486)\n",
 "new": "(https://github.com/apolloconfig/apollo/pull/4486)\n* A user-friendly user management page for apollo portal\n"
}
~~~

**Result 44**

~~~
Edited /testbed/CHANGES.md (1 replacement(s)).
~~~

**Assistant**

~~~
Checking the frontend with Nashorn (there's no node here), then running the full portal suite.
~~~

#### 45. create

~~~
{
 "path": "/tmp/fe/check.js",
 "content": "var root = '/testbed/apollo-portal/src/main/resources/static/';\nfunction read(f) { return new java.lang.String(java.nio.file.Files.readAllBytes(java.nio.file.Paths.get(root + f)), 'UTF-8'); }\nfunction ok(c, m) { print((c ? 'ok   ' : 'FAIL ') + m); }\n// i18n\nvar en = JSON.parse(read('i18n/en.json')), zh = JSON.parse(read('i18n/zh-CN.json'));\nvar html = String(read('user-manage.html')), ctrl = String(read('scripts/controller/UserController.js'));\nvar re = /'((?:UserMange|Common|Index)\\.[A-Za-z.]+)'/g, m;\nwhile (m = re.exec(html + ctrl)) if (!en[m[1]] || !zh[m[1]]) print('FAIL missing key ' + m[1]);\n// controller\nfunction promise(v) { return { then: function (f) { f(v); return this; } }; }\nvar posted = [], warned = 0, finds = [];\nvar user_module = { controller: function () {} };\nload(root + 'scripts/controller/UserController.js');\nvar s = {};\nvar data = [{userId: 'apollo', name: 'admin user', email: '[email removed]', enabled: 1},\n            {userId: 'test', name: 'test user', email: '[email removed]', enabled: 0}];\nUserController(s, {}, {instant: function (k) { return k; }},\n  {success: function () {}, warning: function () { warned++; }}, {showErrorMsg: function () {}},\n  {find_users: function (k, i) { finds.push([k, i]); return promise(data); },\n   createOrUpdateUser: function (u) { posted.push(JSON.stringify(u)); return promise({}); }},\n  {has_root_permission: function () { return promise({hasPermission: true}); }});\nok(finds[0][0] === '' && finds[0][1] === true && s.users.length === 2, 'loads all users');\ns.search.keyword = 'TEST@'; ok(s.users.filter(s.matchKeyword).length === 1, 'filter');\ns.goToCreate(); s.user.username = 'Apollo'; s.createOrUpdateUser();\nok(warned === 1 && posted.length === 0 && s.view === 'CREATE', 'no overwrite on add');\ns.user.username = 'new'; s.createOrUpdateUser(); ok(posted[0] === '{\"enabled\":1,\"username\":\"new\"}' && s.view === 'LIST', 'create');\ns.goToEdit(data[1]); s.user.enabled = 1; s.createOrUpdateUser();\nok(JSON.parse(posted[1]).enabled === 1 && finds.length === 3 && data[1].enabled === 0, 'edit');\n// angular expression used in ng-repeat\nvar window = this, el = function () { return {setAttribute: function () {}, getAttribute: function () {}, childNodes: [], pathname: '/', style: {}, appendChild: function () { return el(); }, href: '', protocol: 'http:', host: 'x', getElementsByTagName: function () { return []; }, querySelector: function () { return null; }, addEventListener: function () {}, hasAttribute: function () { return false; }}; };\nwindow.document = el(); document.createElement = el; document.body = el(); document.nodeType = 9; document.implementation = {createHTMLDocument: el};\ndocument.querySelectorAll = function () { return []; }; document.readyState = 'loading';\nwindow.location = {href: 'http://x/', protocol: 'http:', host: 'x'}; window.navigator = {userAgent: ''}; window.Node = function () {}; window.addEventListener = function () {};\nwindow.setTimeout = function () {}; window.clearTimeout = function () {}; window.history = {};\n(function () { this.eval(String(read('vendor/angular/angular.min.js'))); }).call(window);\nvar expr = /ng-repeat=\"item in ([^\"]+)\"/.exec(html)[1];\nvar inj = angular.injector(['ng', function ($provide) { $provide.value('$rootElement', {}); }]);\ninj.invoke(['$parse', function ($parse) {\n  s.search.keyword = ''; s.displayLimit = 1;\n  var r = $parse(expr)(s);\n  ok(r.length === 1 && s.filteredUsers.length === 2, 'ng-repeat expression: limited rows, full count');\n}]);\n"
}
~~~

**Result 45**

~~~
Created /tmp/fe/check.js.
~~~

#### 46. bash

~~~
{
 "command": "cd /testbed; J=$(command -v jjs || find / -name jjs -type f 2>/dev/null | head -1); echo \"jjs=$J\"; $J /tmp/fe/check.js 2>&1 | head -30; mvn -o -q -pl apollo-portal -am test -DfailIfNoTests=false > /tmp/t.log 2>&1; echo mvn=$?; grep -E \"Tests run|FAILURE|BUILD\" /tmp/t.log | tail; grep -h \"<testsuite \" apollo-portal/target/surefire-reports/*.xml | grep -oE '(tests|errors|failures)=\"[0-9]+\"' | awk -F'\"' '{a[$1]+=$2} END{for(k in a)print k,a[k]}'; git status --short; git diff apollo-portal/src/main/java CHANGES.md",
 "timeout_s": 1800
}
~~~

**Result 46**

~~~
exit code 0, 23.9s
jjs=/usr/bin/jjs
ok   loads all users
ok   filter
ok   no overwrite on add
ok   create
ok   edit
ok   ng-repeat expression: limited rows, full count
mvn=1
[ERROR] Tests run: 5, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.237 s <<< FAILURE! - in com.ctrip.framework.apollo.core.utils.DeferredLoggerTest
[ERROR] testDeferredLog  Time elapsed: 0.054 s  <<< FAILURE!
[ERROR] Tests run: 103, Failures: 1, Errors: 0, Skipped: 0
tests= 25
errors= 0
failures= 0
 M CHANGES.md
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
 M apollo-portal/src/main/resources/static/i18n/en.json
 M apollo-portal/src/main/resources/static/i18n/zh-CN.json
 M apollo-portal/src/main/resources/static/scripts/controller/UserController.js
 M apollo-portal/src/main/resources/static/scripts/services/UserService.js
 M apollo-portal/src/main/resources/static/user-manage.html
 M apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java
 M docs/en/development/portal-how-to-implement-user-login-function.md
 M docs/zh/development/portal-how-to-implement-user-login-function.md
?? apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/UserServiceTest.java
diff --git a/CHANGES.md b/CHANGES.md
index 31438e8e..4bb7e520 100644
--- a/CHANGES.md
+++ b/CHANGES.md
@@ -21,5 +21,6 @@ Apollo 2.1.0
 * [Add a new API to load items with pagination](https://github.com/apolloconfig/apollo/pull/4468)
 * [fix(#4474):'openjdk:8-jre-alpine' potentially causing wrong number of cpu cores](https://github.com/apolloconfig/apollo/pull/4475)
 * [fix(#4483):Fixed overwrite JSON type configuration being empty](https://github.com/apolloconfig/apollo/pull/4486)
+* A user-friendly user management page for apollo portal
 ------------------
 All issues and pull requests are [here](https://github.com/apolloconfig/apollo/milestone/11?closed=1)
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
index d5af6443..a963036e 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
@@ -60,13 +60,20 @@ public class UserInfoController {
   @PreAuthorize(value = "@permissionValidator.isSuperAdmin()")
   @PostMapping("/users")
   public void createOrUpdateUser(@RequestBody UserPO user) {
-    if (StringUtils.isContainEmpty(user.getUsername(), user.getPassword())) {
+    if (StringUtils.isEmpty(user.getUsername())) {
       throw new BadRequestException("Username and password can not be empty.");
     }

-    CheckResult pwdCheckRes = passwordChecker.checkWeakPassword(user.getPassword());
-    if (!pwdCheckRes.isSuccess()) {
-      throw new BadRequestException(pwdCheckRes.getMessage());
+    if (StringUtils.isEmpty(user.getPassword())) {
+      // the password is only optional for existing users, whose current password is kept
+      if (userService.findByUserId(user.getUsername()) == null) {
+        throw new BadRequestException("Username and password can not be empty.");
+      }
+    } else {
+      CheckResult pwdCheckRes = passwordChecker.checkWeakPassword(user.getPassword());
+      if (!pwdCheckRes.isSuccess()) {
+        throw new BadRequestException(pwdCheckRes.getMessage());
+      }
     }

     if (userService instanceof SpringSecurityUserService) {
@@ -88,9 +95,10 @@ public class UserInfoController {

   @GetMapping("/users")
   public List<UserInfo> searchUsersByKeyword(@RequestParam(value = "keyword") String keyword,
+      @RequestParam(value = "includeInactiveUsers", defaultValue = "false") boolean includeInactiveUsers,
       @RequestParam(value = "offset", defaultValue = "0") int offset,
       @RequestParam(value = "limit", defaultValue = "10") int limit) {
-    return userService.searchUsers(keyword, offset, limit);
+    return userService.searchUsers(keyword, offset, limit, includeInactiveUsers);
   }

   @GetMapping("/users/{userId}")
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java
index 6c338400..f9640421 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/bo/UserInfo.java
@@ -21,6 +21,11 @@ public class UserInfo {
   private String userId;
   private String name;
   private String email;
+  /**
+   * 1: enabled, 0: disabled. Users are enabled unless their source (e.g. the Users table) says
+   * otherwise.
+   */
+  private int enabled = 1;

   public UserInfo() {

@@ -54,6 +59,14 @@ public class UserInfo {
     this.email = email;
   }

+  public int getEnabled() {
+    return enabled;
+  }
+
+  public void setEnabled(int enabled) {
+    this.enabled = enabled;
+  }
+
   @Override
   public boolean equals(Object o) {
     if (o instanceof UserInfo) {
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java
index 076d13f4..3f4d1edb 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java
@@ -45,7 +45,7 @@ public class UserPO {
   @Column(name = "Email", nullable = false)
   private String email;
   @Column(name = "Enabled", nullable = false)
-  private int enabled;
+  private Integer enabled;

   public long getId() {
     return id;
@@ -88,18 +88,26 @@ public class UserPO {
   }

   public int getEnabled() {
-    return enabled;
+    return enabled == null ? 0 : enabled;
   }

-  public void setEnabled(int enabled) {
+  public void setEnabled(Integer enabled) {
     this.enabled = enabled;
   }

+  /**
+   * @return whether the enabled status is specified, e.g. it is not when absent from a request
+   */
+  public boolean hasEnabled() {
+    return enabled != null;
+  }
+
   public UserInfo toUserInfo() {
     UserInfo userInfo = new UserInfo();
     userInfo.setUserId(this.getUsername());
     userInfo.setName(this.getUserDisplayName());
     userInfo.setEmail(this.getEmail());
+    userInfo.setEnabled(this.getEnabled());
     return userInfo;
   }
 }
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java
index 7eee74df..257aac5b 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/UserRepository.java
@@ -29,8 +29,15 @@ public interface UserRepository extends PagingAndSortingRepository<UserPO, Long>

   List<UserPO> findFirst20ByEnabled(int enabled);

+  @Override
+  List<UserPO> findAll();
+
+  List<UserPO> findByUsernameLike(String username);
+
   List<UserPO> findByUsernameLikeAndEnabled(String username, int enabled);

+  List<UserPO> findByUserDisplayNameLike(String userDisplayName);
+
   List<UserPO> findByUserDisplayNameLikeAndEnabled(String userDisplayName, int enabled);

   UserPO findByUsername(String username);
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java
index 3eefca17..c20f098c 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/UserService.java
@@ -24,8 +24,23 @@ import java.util.List;
  * @author Jason Song([email removed])
  */
 public interface UserService {
+  /**
+   * search the active users
+   */
   List<UserInfo> searchUsers(String keyword, int offset, int limit);

+  /**
+   * search users, optionally including the inactive (disabled) ones
+   * <p>
+   * Implementations which have no concept of inactive users don't need to override this method.
+   *
+   * @param includeInactiveUsers whether the inactive users should be returned as well
+   */
+  default List<UserInfo> searchUsers(String keyword, int offset, int limit,
+      boolean includeInactiveUsers) {
+    return searchUsers(keyword, offset, limit);
+  }
+
   UserInfo findByUserId(String userId);

   List<UserInfo> findByUserIds(List<String> userIds);
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java
index 4cc90ed6..826e5566 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java
@@ -88,7 +88,13 @@ public class OidcLocalUserServiceImpl implements OidcLocalUserService {

   @Override
   public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
-    List<UserPO> users = this.findUsers(keyword);
+    return this.searchUsers(keyword, offset, limit, false);
+  }
+
+  @Override
+  public List<UserInfo> searchUsers(String keyword, int offset, int limit,
+      boolean includeInactiveUsers) {
+    List<UserPO> users = this.findUsers(keyword, includeInactiveUsers);
     if (CollectionUtils.isEmpty(users)) {
       return Collections.emptyList();
     }
@@ -96,15 +102,19 @@ public class OidcLocalUserServiceImpl implements OidcLocalUserService {
         .collect(Collectors.toList());
   }

-  private List<UserPO> findUsers(String keyword) {
+  private List<UserPO> findUsers(String keyword, boolean includeInactiveUsers) {
     if (StringUtils.isEmpty(keyword)) {
-      return userRepository.findFirst20ByEnabled(1);
+      return includeInactiveUsers ? userRepository.findAll()
+          : userRepository.findFirst20ByEnabled(1);
     }
     Map<Long, UserPO> users = new HashMap<>();
-    List<UserPO> byUsername = userRepository
-        .findByUsernameLikeAndEnabled("%" + keyword + "%", 1);
-    List<UserPO> byUserDisplayName = userRepository
-        .findByUserDisplayNameLikeAndEnabled("%" + keyword + "%", 1);
+    String pattern = "%" + keyword + "%";
+    List<UserPO> byUsername = includeInactiveUsers
+        ? userRepository.findByUsernameLike(pattern)
+        : userRepository.findByUsernameLikeAndEnabled(pattern, 1);
+    List<UserPO> byUserDisplayName = includeInactiveUsers
+        ? userRepository.findByUserDisplayNameLike(pattern)
+        : userRepository.findByUserDisplayNameLikeAndEnabled(pattern, 1);
     if (!CollectionUtils.isEmpty(byUsername)) {
       for (UserPO user : byUsername) {
         users.put(user.getId(), user);
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
index 7bda22f6..cb26b338 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
@@ -55,15 +55,20 @@ public class SpringSecurityUserService implements UserService {
     this.authorityRepository = authorityRepository;
   }

+  /**
+   * Create the user if it doesn't exist, in which case it is enabled unless specified otherwise.
+   * Otherwise update it, the fields which are not specified are left unchanged.
+   */
   @Transactional
   public void createOrUpdate(UserPO user) {
     String username = user.getUsername();
-    String newPassword = passwordEncoder.encode(user.getPassword());

     UserPO managedUser = userRepository.findByUsername(username);
     if (managedUser == null) {
-      user.setPassword(newPassword);
-      user.setEnabled(1);
+      user.setPassword(passwordEncoder.encode(user.getPassword()));
+      if (!user.hasEnabled()) {
+        user.setEnabled(1);
+      }
       userRepository.save(user);

       //save authorities
@@ -72,16 +77,31 @@ public class SpringSecurityUserService implements UserService {
       authority.setAuthority("ROLE_user");
       authorityRepository.save(authority);
     } else {
-      managedUser.setPassword(newPassword);
-      managedUser.setEmail(user.getEmail());
-      managedUser.setUserDisplayName(user.getUserDisplayName());
+      if (!StringUtils.isEmpty(user.getPassword())) {
+        managedUser.setPassword(passwordEncoder.encode(user.getPassword()));
+      }
+      if (user.getEmail() != null) {
+        managedUser.setEmail(user.getEmail());
+      }
+      if (user.getUserDisplayName() != null) {
+        managedUser.setUserDisplayName(user.getUserDisplayName());
+      }
+      if (user.hasEnabled()) {
+        managedUser.setEnabled(user.getEnabled());
+      }
       userRepository.save(managedUser);
     }
   }

   @Override
   public List<UserInfo> searchUsers(String keyword, int offset, int limit) {
-    List<UserPO> users = this.findUsers(keyword);
+    return this.searchUsers(keyword, offset, limit, false);
+  }
+
+  @Override
+  public List<UserInfo> searchUsers(String keyword, int offset, int limit,
+      boolean includeInactiveUsers) {
+    List<UserPO> users = this.findUsers(keyword, includeInactiveUsers);
     if (CollectionUtils.isEmpty(users)) {
       return Collections.emptyList();
     }
@@ -89,15 +109,19 @@ public class SpringSecurityUserService implements UserService {
         .collect(Collectors.toList());
   }

-  private List<UserPO> findUsers(String keyword) {
+  private List<UserPO> findUsers(String keyword, boolean includeInactiveUsers) {
     if (StringUtils.isEmpty(keyword)) {
-      return userRepository.findFirst20ByEnabled(1);
+      return includeInactiveUsers ? userRepository.findAll()
+          : userRepository.findFirst20ByEnabled(1);
     }
     Map<Long, UserPO> users = new HashMap<>();
-    List<UserPO> byUsername = userRepository
-        .findByUsernameLikeAndEnabled("%" + keyword + "%", 1);
-    List<UserPO> byUserDisplayName = userRepository
-        .findByUserDisplayNameLikeAndEnabled("%" + keyword + "%", 1);
+    String pattern = "%" + keyword + "%";
+    List<UserPO> byUsername = includeInactiveUsers
+        ? userRepository.findByUsernameLike(pattern)
+        : userRepository.findByUsernameLikeAndEnabled(pattern, 1);
+    List<UserPO> byUserDisplayName = includeInactiveUsers
+        ? userRepository.findByUserDisplayNameLike(pattern)
+        : userRepository.findByUserDisplayNameLikeAndEnabled(pattern, 1);
     if (!CollectionUtils.isEmpty(byUsername)) {
       for (UserPO user : byUsername) {
         users.put(user.getId(), user);

~~~

**Assistant**

~~~
`DeferredLoggerTest` in `apollo-core`, a module I didn't touch, stopped the build before the portal tests ran. I'll continue past it and check whether it's flaky.
~~~

#### 47. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl apollo-portal -am test -Dmaven.test.failure.ignore=true > /tmp/t.log 2>&1; echo mvn=$?; grep -E \"Tests run:.*(FAIL|ERR)|^\\[(INFO|WARNING|ERROR)\\] Tests run: [0-9]+, F.*[0-9]$|DeferredLoggerTest\\.|BUILD|SUCCESS|Reactor\" /tmp/t.log | tail -30; git stash list; git diff --stat -- apollo-core",
 "timeout_s": 1800
}
~~~

**Result 47**

~~~
exit code 0, 54.9s
mvn=0
[INFO] Reactor Build Order:
[INFO] Tests run: 103, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 18, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 40, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Tests run: 181, Failures: 0, Errors: 0, Skipped: 1
[INFO] Reactor Summary for Apollo 2.1.0-SNAPSHOT:
[INFO] Apollo ............................................. SUCCESS [  1.780 s]
[INFO] Apollo Core ........................................ SUCCESS [  6.416 s]
[INFO] Apollo Common ...................................... SUCCESS [  3.348 s]
[INFO] Apollo Open Api .................................... SUCCESS [  2.899 s]
[INFO] Apollo Portal ...................................... SUCCESS [ 36.409 s]
[INFO] BUILD SUCCESS

~~~

**Assistant**

~~~
The portal's User Management page now lists every user with an Enabled/Disabled status, an `Add User` button and an `Edit` action where an admin can enable or disable the user. The portal tests and those of the modules it depends on pass. One `apollo-core` test, `DeferredLoggerTest`, failed on one run and passed on the next; I changed nothing in that module. I ran the page's script and table expression with stubbed data, but never opened the page in a browser.

**The page**
- The table shows login name, display name, email, status and operation. It also has a total count, a filter box and "Load more".
- Adding a user whose name already exists now shows a warning. Before, it silently overwrote that user.
- Text is updated in English and Chinese, along with both login guides.

**The API**
- **Listing:** `GET /users` accepts `includeInactiveUsers` (default `false`), and each user now carries an `enabled` value. User pickers elsewhere still show only active users.
- **Saving:** `POST /users` now respects `enabled`. If it's left out, new users are enabled and existing users keep their status, so existing scripts won't disable anyone by accident.
- **Password:** it's now optional when updating an existing user, so an admin can disable someone without resetting their password. New users still need one.
- **Custom user services:** the new search method on `UserService` has a default, so companies with their own implementation don't need to change anything.

**Things to know**
- Adding and editing still only work with the built-in Spring Security login. With LDAP or OIDC the list loads, but saving is rejected as before.
- Disabling a user blocks new logins but doesn't end a session that is already open.
- Nothing stops an admin from disabling their own account.
- The `CHANGES.md` entry has no link, because I don't have a pull request number.

I added tests in `UserInfoControllerTest` and a new `UserServiceTest`, covering listing, search, create, enable/disable and the unchanged defaults.
~~~

Session completed.
