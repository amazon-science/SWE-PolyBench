# apolloconfig__apollo-4568

Local evaluation result: resolved.

Submitted patch SHA-256: `512448b255ea3f4a4138cf8ddc2108bc9a377e20c4a3e14ea7222e94f8ab4538`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short; grep -rn "InputValidator\|isValidAppNamespace\|isValidClusterNamespace" --include=*.java . ; cat $(find . -name InputValidator.java) $(find . -name "InputValidatorTest.java"); head -40 CHANGES.md
~~~

**Result 1**

~~~
exit code 0, 0.4s
526a9350 Fix Apollo checks the yaml format interface Response Code = 500  (#4567)
0b2b05a5 Fix a json serialization problem during LDAP integration (#4556)
f541ff2a fix the exception occurred when publish/rollback namespaces with gray release
b344d544 Fix `@Transactional` invalid cases (#4551)
e690e650 fix openapi item with url illegalKey 400 error (#4549)
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceControllerTest.java:20:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceControllerTest.java:44:      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppControllerTest.java:23:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppControllerTest.java:142:      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/ClusterControllerTest.java:23:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/ClusterControllerTest.java:82:      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java:26:public class InputValidator {
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java:34:  public static boolean isValidClusterNamespace(String name) {
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java:41:  public static boolean isValidAppNamespace(String name){
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/AppDTO.java:19:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/AppDTO.java:29:      regexp = InputValidator.CLUSTER_NAMESPACE_VALIDATOR,
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/AppDTO.java:30:      message = "Invalid AppId format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/NamespaceDTO.java:19:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/NamespaceDTO.java:30:      regexp = InputValidator.CLUSTER_NAMESPACE_VALIDATOR,
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/NamespaceDTO.java:31:      message = "Invalid Namespace format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/ClusterDTO.java:19:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/ClusterDTO.java:29:      regexp = InputValidator.CLUSTER_NAMESPACE_VALIDATOR,
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/ClusterDTO.java:30:      message = "Invalid Cluster format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/AppNamespace.java:20:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/AppNamespace.java:40:      regexp = InputValidator.CLUSTER_NAMESPACE_VALIDATOR,
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/AppNamespace.java:41:      message = "Invalid Namespace format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE + " & " + InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/App.java:19:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/App.java:41:      regexp = InputValidator.CLUSTER_NAMESPACE_VALIDATOR,
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/App.java:42:      message = InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java:23:public class InputValidatorTest {
./apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java:48:    assertEquals(valid, InputValidator.isValidClusterNamespace(name));
./apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java:52:    assertEquals(valid, InputValidator.isValidAppNamespace(name));
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ClusterController.java:32:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ClusterController.java:73:    if (!InputValidator.isValidClusterNamespace(clusterName)) {
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ClusterController.java:75:          String.format("Invalid ClusterName format: %s", InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java:20:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java:65:    if (!InputValidator.isValidAppNamespace(appNamespaceDTO.getName())) {
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java:67:                                                  InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE + " & "
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java:68:                                                  + InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/model/AppModel.java:20:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/model/AppModel.java:32:      regexp = InputValidator.CLUSTER_NAMESPACE_VALIDATOR,
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/model/AppModel.java:33:      message = "Invalid AppId format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java:26:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java:222:    if (!InputValidator.isValidAppNamespace(appNamespace.getName())) {
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java:224:          InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE + " & " + InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerWithAuthorizationTest.java:25:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerWithAuthorizationTest.java:144:      assertTrue(result.contains(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerWithAuthorizationTest.java:145:      assertTrue(result.contains(InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java:19:import com.ctrip.framework.apollo.common.utils.InputValidator;
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java:57:      Assert.assertThat(result, containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java:58:      Assert.assertThat(result, containsString(InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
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
package com.ctrip.framework.apollo.common.utils;

import com.ctrip.framework.apollo.core.utils.StringUtils;

import java.util.regex.Pattern;

/**
 * @author Jason Song([email removed])
 */
public class InputValidator {
  public static final String INVALID_CLUSTER_NAMESPACE_MESSAGE = "Only digits, alphabets and symbol - _ . are allowed";
  public static final String INVALID_NAMESPACE_NAMESPACE_MESSAGE = "not allowed to end with .json, .yml, .yaml, .xml, .properties";
  public static final String CLUSTER_NAMESPACE_VALIDATOR = "[0-9a-zA-Z_.-]+";
  private static final String APP_NAMESPACE_VALIDATOR = "[a-zA-Z0-9._-]+(?<!\\.(json|yml|yaml|xml|properties))$";
  private static final Pattern CLUSTER_NAMESPACE_PATTERN = Pattern.compile(CLUSTER_NAMESPACE_VALIDATOR);
  private static final Pattern APP_NAMESPACE_PATTERN = Pattern.compile(APP_NAMESPACE_VALIDATOR);

  public static boolean isValidClusterNamespace(String name) {
    if (StringUtils.isEmpty(name)){
      return false;
    }
    return CLUSTER_NAMESPACE_PATTERN.matcher(name).matches();
  }

  public static boolean isValidAppNamespace(String name){
    if (StringUtils.isEmpty(name)){
      return false;
    }
    return APP_NAMESPACE_PATTERN.matcher(name).matches();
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
package com.ctrip.framework.apollo.common.utils;

import static org.junit.Assert.*;

import org.junit.Test;

public class InputValidatorTest {

  @Test
  public void testValidClusterName() throws Exception {
    checkClusterName("some.cluster-_name.123", true);
    checkClusterName("some.cluster-_name.123.yml", true);
    checkClusterName("some.&.name", false);
    checkClusterName("", false);
    checkClusterName(null, false);
  }

  @Test
  public void testValidAppNamespaceName() throws Exception {
    checkAppNamespaceName("some.cluster-_name.123", true);
    checkAppNamespaceName("some.&.name", false);
    checkAppNamespaceName("", false);
    checkAppNamespaceName(null, false);
    checkAppNamespaceName("some.name.json", false);
    checkAppNamespaceName("some.name.yml", false);
    checkAppNamespaceName("some.name.yaml", false);
    checkAppNamespaceName("some.name.xml", false);
    checkAppNamespaceName("some.name.properties", false);
  }

  private void checkClusterName(String name, boolean valid) {
    assertEquals(valid, InputValidator.isValidClusterNamespace(name));
  }

  private void checkAppNamespaceName(String name, boolean valid) {
    assertEquals(valid, InputValidator.isValidAppNamespace(name));
  }
}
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
* [A user-friendly user management page for apollo portal](https://github.com/apolloconfig/apollo/pull/4464)
* [Optimize performance of '/apps/{appId}/envs/{env}/clusters/{clusterName}/namespaces' interface queries](https://github.com/apolloconfig/apollo/pull/4473)
* [Add a new API to load items with pagination](https://github.com/apolloconfig/apollo/pull/4468)
* [fix(#4474):'openjdk:8-jre-alpine' potentially causing wrong number of cpu cores](https://github.com/apolloconfig/apollo/pull/4475)
* [Switching spring-session serialization mode to json for compatibility with spring-security version updates]()
* [fix(#4483):Fixed overwrite JSON type configuration being empty](https://github.com/apolloconfig/apollo/pull/4486)
* [Allow users to delete AppNamespace](https://github.com/apolloconfig/apollo/pull/4499)
* [fix the deleted at timestamp issue](https://github.com/apolloconfig/apollo/pull/4493)
* [add configuration processor for portal developers](https://github.com/apolloconfig/apollo/pull/4521)
* [Add a potential json value check feature](https://github.com/apolloconfig/apollo/pull/4519)
* [Add index for table ReleaseHistory](https://github.com/apolloconfig/apollo/pull/4550)
* [add an option to custom oidc userDisplayName](https://github.com/apolloconfig/apollo/pull/4507)
* [fix openapi item with url illegalKey 400 error](https://github.com/apolloconfig/apollo/pull/4549)
* [fix the exception occurred when publish/rollback namespaces with grayrelease](https://github.com/apolloconfig/apollo/pull/4564)

------------------
All issues and pull requests are [here](https://github.com/apolloconfig/apollo/milestone/11?closed=1)

~~~

#### 2. bash

~~~
grep -rn "0-9a-zA-Z_\|INVALID_CLUSTER\|INVALID_NAMESPACE" --include=* . -I --exclude-dir=node_modules --exclude-dir=target --exclude-dir=.git | cut -c1-300 | head -50; cat $(find . -name ConfigFileFormat.java -path '*main*')
~~~

**Result 2**

~~~
exit code 0, 0.4s
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceControllerTest.java:44:      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppControllerTest.java:142:      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/ClusterControllerTest.java:82:      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java:27:  public static final String INVALID_CLUSTER_NAMESPACE_MESSAGE = "Only digits, alphabets and symbol - _ . are allowed";
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java:28:  public static final String INVALID_NAMESPACE_NAMESPACE_MESSAGE = "not allowed to end with .json, .yml, .yaml, .xml, .properties";
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java:29:  public static final String CLUSTER_NAMESPACE_VALIDATOR = "[0-9a-zA-Z_.-]+";
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/AppDTO.java:30:      message = "Invalid AppId format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/NamespaceDTO.java:31:      message = "Invalid Namespace format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/dto/ClusterDTO.java:30:      message = "Invalid Cluster format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/AppNamespace.java:41:      message = "Invalid Namespace format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE + " & " + InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE
./apollo-common/src/main/java/com/ctrip/framework/apollo/common/entity/App.java:42:      message = InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ClusterController.java:75:          String.format("Invalid ClusterName format: %s", InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java:67:                                                  InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE + " & "
./apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java:68:                                                  + InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/model/AppModel.java:33:      message = "Invalid AppId format: " + InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java:224:          InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE + " & " + InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
./apollo-portal/src/main/resources/static/vendor/angular/angular-resource.min.js:17:    var x = d.$$minErr("$resource"), C = /^(\.[a-zA-Z_$@][0-9a-zA-Z_$@]*)+$/;
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerWithAuthorizationTest.java:144:      assertTrue(result.contains(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerWithAuthorizationTest.java:145:      assertTrue(result.contains(InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java:57:      Assert.assertThat(result, containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
./apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java:58:      Assert.assertThat(result, containsString(InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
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
package com.ctrip.framework.apollo.core.enums;

import com.ctrip.framework.apollo.core.utils.StringUtils;
import java.util.stream.Stream;

/**
 * This enum represents all the possible Configuration file formats apollo currently supports.
 * <p>
 * Currently the following formats are supported:
 * <ul>
 *   <li>{@link ConfigFileFormat#Properties}</li>
 *   <li>{@link ConfigFileFormat#XML}</li>
 *   <li>{@link ConfigFileFormat#JSON}</li>
 *   <li>{@link ConfigFileFormat#YML}</li>
 *   <li>{@link ConfigFileFormat#YAML}</li>
 *   <li>{@link ConfigFileFormat#TXT}</li>
 * </ul>
 *
 * @author Jason Song([email removed])
 * @author Diego Krupitza([email removed])
 */
public enum ConfigFileFormat {
  Properties("properties"), XML("xml"), JSON("json"), YML("yml"), YAML("yaml"), TXT("txt");

  private final String value;

  ConfigFileFormat(String value) {
    this.value = value;
  }

  /**
   * Cleans a given configFilename so it does not contain leading or trailing spaces and is always
   * lowercase.
   * <p>
   * For example:
   *
   * <table border="1" cellspacing="1">
   *   <tr>
   *   <th>Before</th>
   *   <th>After</th>
   *   </tr>
   *   <tr>
   *     <td>"Properties "</td>
   *     <td>"properties"</td>
   *   </tr>
   *   <tr>
   *    <td>"    "</td>
   *    <td>""</td>
   *    </tr>
   * </table>
   *
   * @param configFileName the name we want to clean
   * @return the cleansed configFileName
   */
  private static String getWellFormedName(String configFileName) {
    if (StringUtils.isBlank(configFileName)) {
      return "";
    }
    return configFileName.trim().toLowerCase();
  }

  /**
   * Transforms a given string to its matching {@link ConfigFileFormat}.
   *
   * @param value the string that matches
   * @return the matching {@link ConfigFileFormat}
   * @throws IllegalArgumentException in case the <code>value</code> is empty or there is no
   *                                  matching {@link ConfigFileFormat}
   */
  public static ConfigFileFormat fromString(String value) {
    if (StringUtils.isEmpty(value)) {
      throw new IllegalArgumentException("value can not be empty");
    }

    final String cleansedName = getWellFormedName(value);

    return Stream.of(ConfigFileFormat.values())
        .filter(item -> cleansedName.equalsIgnoreCase(item.getValue()))
        .findFirst()
        .orElseThrow(() -> new IllegalArgumentException(value + " can not map enum"));
  }

  /**
   * Checks if a given string is a valid {@link ConfigFileFormat}.
   *
   * @param value the string to check on
   * @return is it a valid format
   */
  public static boolean isValidFormat(String value) {
    try {
      fromString(value);
      return true;
    } catch (IllegalArgumentException e) {
      return false;
    }
  }

  /**
   * Checks whether a given {@link ConfigFileFormat} is compatible with {@link
   * ConfigFileFormat#Properties}
   *
   * @param format the format to check its compatibility
   * @return is it compatible with {@link ConfigFileFormat#Properties}
   */
  public static boolean isPropertiesCompatible(ConfigFileFormat format) {
    return format == YAML || format == YML || format == Properties;
  }

  /**
   * @return The string representation of the given {@link ConfigFileFormat}
   */
  public String getValue() {
    return value;
  }
}

~~~

**Assistant**

~~~
The validator accepts a bare `.`. Next I'll trace the creation and query flows to find where the 500 comes from.
~~~

#### 3. bash

~~~
sed -n 60,330p apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java; sed -n 50,110p apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceController.java; sed -n 17,200p apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/AppNamespaceService.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
import java.util.Map;
import java.util.Set;
import java.util.stream.Collectors;

import static com.ctrip.framework.apollo.common.utils.RequestPrecondition.checkModel;

@RestController
public class NamespaceController {

  private static final Logger logger = LoggerFactory.getLogger(NamespaceController.class);

  private final ApplicationEventPublisher publisher;
  private final UserInfoHolder userInfoHolder;
  private final NamespaceService namespaceService;
  private final AppNamespaceService appNamespaceService;
  private final RoleInitializationService roleInitializationService;
  private final PortalConfig portalConfig;
  private final PermissionValidator permissionValidator;
  private final AdminServiceAPI.NamespaceAPI namespaceAPI;

  public NamespaceController(
      final ApplicationEventPublisher publisher,
      final UserInfoHolder userInfoHolder,
      final NamespaceService namespaceService,
      final AppNamespaceService appNamespaceService,
      final RoleInitializationService roleInitializationService,
      final PortalConfig portalConfig,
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
    String operator = userInfoHolder.getUser().getUserId();

    for (NamespaceCreationModel model : models) {
      String namespaceName = model.getNamespace().getNamespaceName();
      roleInitializationService.initNamespaceRoles(appId, namespaceName, operator);
      roleInitializationService.initNamespaceEnvRoles(appId, namespaceName, operator);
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
      namespaceService.assignNamespaceRoleToOperator(appId, namespaceName,userInfoHolder.getUser().getUserId());
    }

    return ResponseEntity.ok().build();
  }

  @PreAuthorize(value = "@permissionValidator.hasDeleteNamespacePermission(#appId)")
  @DeleteMapping("/apps/{appId}/envs/{env}/clusters/{clusterName}/linked-namespaces/{namespaceName:.+}")
  public ResponseEntity<Void> deleteLinkedNamespace(@PathVariable String appId, @PathVariable String env,
      @PathVariable String clusterName, @PathVariable String namespaceName) {

    namespaceService.deleteNamespace(appId, Env.valueOf(env), clusterName, namespaceName);

    return ResponseEntity.ok().build();
  }

  @GetMapping("/apps/{appId}/envs/{env}/clusters/{clusterName}/linked-namespaces/{namespaceName}/usage")
  public List<NamespaceUsage> findLinkedNamespaceUsage(@PathVariable String appId, @PathVariable String env,
      @PathVariable String clusterName, @PathVariable String namespaceName) {
    NamespaceUsage usage = namespaceService.getNamespaceUsageByEnv(appId, namespaceName, Env.valueOf(env), clusterName);
    return Lists.newArrayList(usage);
  }

  @GetMapping
...[6560 characters omitted]...
rmat("AppId not equal. AppId in path = %s, AppId in payload = %s", appId,
                                                  appNamespaceDTO.getAppId()));
    }
    RequestPrecondition.checkArgumentsNotEmpty(appNamespaceDTO.getAppId(), appNamespaceDTO.getName(),
                                               appNamespaceDTO.getFormat(), appNamespaceDTO.getDataChangeCreatedBy());

    if (!InputValidator.isValidAppNamespace(appNamespaceDTO.getName())) {
      throw new BadRequestException(String.format("Invalid Namespace format: %s",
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

    return this.namespaceOpenApiService.createAppNamespace(appNamespaceDTO);
  }

  @GetMapping(value = "/openapi/v1/envs/{env}/apps/{appId}/clusters/{clusterName}/namespaces")
  public List<OpenNamespaceDTO> findNamespaces(@PathVariable String appId, @PathVariable String env,
                                               @PathVariable String clusterName) {
    return this.namespaceOpenApiService.getNamespaces(appId, env, clusterName);
  }

  @GetMapping(value = "/openapi/v1/envs/{env}/apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName:.+}")
  public OpenNamespaceDTO loadNamespace(@PathVariable String appId, @PathVariable String env,
                                        @PathVariable String clusterName, @PathVariable String
                                            namespaceName) {
    return this.namespaceOpenApiService.getNamespace(appId, env, clusterName, namespaceName);
  }

  @GetMapping(value = "/openapi/v1/envs/{env}/apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/lock")
  public OpenNamespaceLockDTO getNamespaceLock(@PathVariable String appId, @PathVariable String env,
                                               @PathVariable String clusterName, @PathVariable
                                                   String namespaceName) {
    return this.namespaceOpenApiService.getNamespaceLock(appId, env, clusterName, namespaceName);
  }

}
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
import com.google.common.collect.Lists;
import com.google.common.collect.Sets;
import java.util.List;
import java.util.Objects;
import java.util.Set;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;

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

  public List<AppNamespace> findAll() {
    Iterable<AppNamespace> appNamespaces = appNamespaceRepository.findAll();
    return Lists.newArrayList(appNamespaces);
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

  @Transactional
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

    // globally uniqueness check for public app namespace
    if (appNamespace.isPublic()) {
      checkAppNamespaceGlobalUniqueness(appNamespace);
    } else {
      // check private app namespace
      if (appNamespaceRepository.findByAppIdAndName(appNamespace.getAppId(), appNamespace.getName()) != null) {
        throw new BadRequestException("Private AppNamespace " + appNamespace.getName() + " already exists!");
      }
      // should not have the same with public app namespace
      checkPublicAppNamespaceGlobalUniqueness(appNamespace);
    }

    AppNamespace createdAppNamespace = appNamespaceRepository.save(appNamespace);

    roleInitializationService.initNamespaceRoles(appNamespace.getAppId(), appNamespace.getName(), operator);
    roleInitializationService.initNamespaceEnvRoles(appNamespace.getAppId(), appNamespace.getName(), operator);

    return createdAppNamespace;
  }

  @Transactional
  public AppNamespace importAppNamespaceInLocal(AppNamespace appNamespace) {
    // globally uniqueness check for public app namespace
    if (appNamespace.isPublic()) {
      checkAppNamespaceGlobalUniqueness(appNamespace);
    } else {
      // check private app namespace
      if (appNamespaceRepository.findByAppIdAndName(appNamespace.getAppId(), appNamespace.getName()) != null) {
        throw new BadRequestException("Private AppNamespace " + appNamespace.getName() + " already exists!");
      }
      // should not have the same with public app namespace
      checkPublicAppNamespaceGlobalUniqueness(appNamespace);
    }

    AppNamespace createdAppNamespace = appNamespaceRepository.save(appNamespace);

    String operator = appNamespace.getDataChangeCreatedBy();

    roleInitializationService.initNamespaceRoles(appNamespace.getAppId(), appNamespace.getName(), operator);
    roleInitializationService.initNamespaceEnvRoles(appNamespace.getAppId(), appNamespace.getName(), operator);


~~~

#### 4. bash

~~~
sed -n 17,130p apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/RetryableRestTemplate.java; sed -n 50,230p apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/api/AdminServiceAPI.java; grep -rn "pattern\|a-zA-Z" apollo-portal/src/main/resources/static --include=*.html --include=*.js --exclude-dir=vendor | cut -c1-250; grep -rn "alphabets\|not allowed to end" . --include=*.json --include=*.md --include=*.html | cut -c1-250 | head -20
~~~

**Result 4**

~~~
exit code 0, 0.2s
package com.ctrip.framework.apollo.portal.component;

import com.ctrip.framework.apollo.common.exception.ServiceException;
import com.ctrip.framework.apollo.core.dto.ServiceDTO;
import com.ctrip.framework.apollo.portal.component.config.PortalConfig;
import com.ctrip.framework.apollo.portal.constant.TracerEventType;
import com.ctrip.framework.apollo.portal.environment.Env;
import com.ctrip.framework.apollo.portal.environment.PortalMetaDomainService;
import com.ctrip.framework.apollo.tracer.Tracer;
import com.ctrip.framework.apollo.tracer.spi.Transaction;
import com.google.common.base.Strings;
import com.google.common.collect.Maps;
import com.google.gson.Gson;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.net.SocketTimeoutException;
import java.util.List;
import java.util.Map;
import javax.annotation.PostConstruct;
import org.apache.http.conn.ConnectTimeoutException;
import org.apache.http.conn.HttpHostConnectException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Lazy;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Component;
import org.springframework.util.CollectionUtils;
import org.springframework.web.client.RestClientException;
import org.springframework.web.client.RestTemplate;
import org.springframework.web.util.DefaultUriBuilderFactory;
import org.springframework.web.util.UriTemplateHandler;

/**
 * 封装RestTemplate. admin server集群在某些机器宕机或者超时的情况下轮询重试
 */
@Component
public class RetryableRestTemplate {

  private Logger logger = LoggerFactory.getLogger(RetryableRestTemplate.class);

  private UriTemplateHandler uriTemplateHandler = new DefaultUriBuilderFactory();

  private static final Gson GSON = new Gson();
  /**
   * Admin service access tokens in "PortalDB.ServerConfig"
   */
  private static final Type ACCESS_TOKENS = new TypeToken<Map<String, String>>(){}.getType();

  private RestTemplate restTemplate;

  private final RestTemplateFactory restTemplateFactory;
  private final AdminServiceAddressLocator adminServiceAddressLocator;
  private final PortalMetaDomainService portalMetaDomainService;
  private final PortalConfig portalConfig;
  private volatile String lastAdminServiceAccessTokens;
  private volatile Map<Env, String> adminServiceAccessTokenMap;

  public RetryableRestTemplate(
      final @Lazy RestTemplateFactory restTemplateFactory,
      final @Lazy AdminServiceAddressLocator adminServiceAddressLocator,
      final PortalMetaDomainService portalMetaDomainService,
      final PortalConfig portalConfig
  ) {
    this.restTemplateFactory = restTemplateFactory;
    this.adminServiceAddressLocator = adminServiceAddressLocator;
    this.portalMetaDomainService = portalMetaDomainService;
    this.portalConfig = portalConfig;
  }


  @PostConstruct
  private void postConstruct() {
    restTemplate = restTemplateFactory.getObject();
  }

  public <T> T get(Env env, String path, Class<T> responseType, Object... urlVariables)
      throws RestClientException {
    return execute(HttpMethod.GET, env, path, null, responseType, urlVariables);
  }

  public <T> ResponseEntity<T> get(Env env, String path, ParameterizedTypeReference<T> reference,
                                   Object... uriVariables)
      throws RestClientException {

    return exchangeGet(env, path, reference, uriVariables);
  }

  public <T> T post(Env env, String path, Object request, Class<T> responseType, Object... uriVariables)
      throws RestClientException {
    return execute(HttpMethod.POST, env, path, request, responseType, uriVariables);
  }

  public void put(Env env, String path, Object request, Object... urlVariables) throws RestClientException {
    execute(HttpMethod.PUT, env, path, request, null, urlVariables);
  }

  public void delete(Env env, String path, Object... urlVariables) throws RestClientException {
    execute(HttpMethod.DELETE, env, path, null, null, urlVariables);
  }

  private <T> T execute(HttpMethod method, Env env, String path, Object request, Class<T> responseType,
                        Object... uriVariables) {

    if (path.startsWith("/")) {
      path = path.substring(1);
    }

    String uri = uriTemplateHandler.expand(path, uriVariables).getPath();
    Transaction ct = Tracer.newTransaction("AdminAPI", uri);
    ct.addData("Env", env);
    }
  }

  @Service
  public static class AppAPI extends API {

    public AppDTO loadApp(Env env, String appId) {
      return restTemplate.get(env, "apps/{appId}", AppDTO.class, appId);
    }

    public AppDTO createApp(Env env, AppDTO app) {
      return restTemplate.post(env, "apps", app, AppDTO.class);
    }

    public void updateApp(Env env, AppDTO app) {
      restTemplate.put(env, "apps/{appId}", app, app.getAppId());
    }

    public void deleteApp(Env env, String appId, String operator) {
      restTemplate.delete(env, "/apps/{appId}?operator={operator}", appId, operator);
    }
  }


  @Service
  public static class NamespaceAPI extends API {

    private ParameterizedTypeReference<PageDTO<NamespaceDTO>>
        namespacePageDTO = new ParameterizedTypeReference<PageDTO<NamespaceDTO>>() {
    };

    private ParameterizedTypeReference<Map<String, Boolean>>
        typeReference = new ParameterizedTypeReference<Map<String, Boolean>>() {
    };

    public List<NamespaceDTO> findNamespaceByCluster(String appId, Env env, String clusterName) {
      NamespaceDTO[] namespaceDTOs = restTemplate.get(env, "apps/{appId}/clusters/{clusterName}/namespaces",
          NamespaceDTO[].class, appId,
          clusterName);
      return Arrays.asList(namespaceDTOs);
    }

    public PageDTO<NamespaceDTO> findByItem(Env env, String itemKey, int page, int size) {
      ResponseEntity<PageDTO<NamespaceDTO>>
          entity =
          restTemplate.get(env, "/namespaces/find-by-item?itemKey={itemKey}&page={page}&size={size}",
                           namespacePageDTO, itemKey, page, size);
      return entity.getBody();
    }

    public NamespaceDTO loadNamespace(String appId, Env env, String clusterName,
        String namespaceName) {
      return
          restTemplate.get(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}",
              NamespaceDTO.class, appId, clusterName, namespaceName);
    }

    public NamespaceDTO findPublicNamespaceForAssociatedNamespace(Env env, String appId, String clusterName,
        String namespaceName) {
      return
          restTemplate
              .get(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/associated-public-namespace",
                  NamespaceDTO.class, appId, clusterName, namespaceName);
    }

    public NamespaceDTO createNamespace(Env env, NamespaceDTO namespace) {
      return restTemplate
          .post(env, "apps/{appId}/clusters/{clusterName}/namespaces", namespace, NamespaceDTO.class,
              namespace.getAppId(), namespace.getClusterName());
    }

    public AppNamespaceDTO createAppNamespace(Env env, AppNamespaceDTO appNamespace) {
      return restTemplate
          .post(env, "apps/{appId}/appnamespaces", appNamespace, AppNamespaceDTO.class, appNamespace.getAppId());
    }

    public AppNamespaceDTO createMissingAppNamespace(Env env, AppNamespaceDTO appNamespace) {
      return restTemplate
          .post(env, "apps/{appId}/appnamespaces?silentCreation=true", appNamespace, AppNamespaceDTO.class,
              appNamespace.getAppId());
    }

    public List<AppNamespaceDTO> getAppNamespaces(String appId, Env env) {
      AppNamespaceDTO[] appNamespaceDTOs = restTemplate.get(env, "apps/{appId}/appnamespaces", AppNamespaceDTO[].class, appId);
      return Arrays.asList(appNamespaceDTOs);
    }

    public void deleteNamespace(Env env, String appId, String clusterName, String namespaceName, String operator) {
      restTemplate
          .delete(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}?operator={operator}", appId,
              clusterName,
              namespaceName, operator);
    }

    public Map<String, Boolean> getNamespacePublishInfo(Env env, String appId) {
      return restTemplate.get(env, "apps/{appId}/namespaces/publish_info", typeReference, appId).getBody();
    }

    public List<NamespaceDTO> getPublicAppNamespaceAllNamespaces(Env env, String publicNamespaceName,
        int page, int size) {
      NamespaceDTO[] namespaceDTOs =
          restTemplate.get(env, "/appnamespaces/{publicNamespaceName}/namespaces?page={page}&size={size}",
              NamespaceDTO[].class, publicNamespaceName, page, size);
      return Arrays.asList(namespaceDTOs);
    }

    public int countPublicAppNamespaceAssociatedNamespaces(Env env, String publicNamesapceName) {
      Integer count =
          restTemplate.get(env, "/appnamespaces/{publicNamespaceName}/associated-namespaces/count", Integer.class,
              publicNamesapceName);

      return count == null ? 0 : count;
    }

    public void deleteAppNamespace(Env env, String appId, String namespaceName, String operator) {
      restTemplate.delete(env, "/apps/{appId}/appnamespaces/{namespaceName}?operator={operator}", appId, namespaceName,
          operator);
    }
  }

  @Service
  public static class ItemAPI extends API {

    private final ParameterizedTypeReference<PageDTO<OpenItemDTO>> openItemPageDTO =
            new ParameterizedTypeReference<PageDTO<OpenItemDTO>>() {};

    public List<ItemDTO> findItems(String appId, Env env, String clusterName, String namespaceName) {
      ItemDTO[] itemDTOs =
          restTemplate.get(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/items",
              ItemDTO[].class, appId, clusterName, namespaceName);
      return Arrays.asList(itemDTOs);
    }

    public List<ItemDTO> findDeletedItems(String appId, Env env, String clusterName, String namespaceName) {
      ItemDTO[] itemDTOs =
          restTemplate.get(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/items/deleted",
              ItemDTO[].class, appId, clusterName, namespaceName);
      return Arrays.asList(itemDTOs);
    }

    public ItemDTO loadItem(Env env, String appId, String clusterName, String namespaceName, String key) {
      return restTemplate.get(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/items/{key}",
          ItemDTO.class, appId, clusterName, namespaceName, key);
    }

    public ItemDTO loadItemByEncodeKey(Env env, String appId, String clusterName, String namespaceName, String key) {
      return restTemplate.get(env,
          "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/encodedItems/{key}",
          ItemDTO.class, appId, clusterName, namespaceName,
          new String(Base64.getEncoder().encode(key.getBytes(StandardCharsets.UTF_8))));
    }

    public ItemDTO loadItemById(Env env, long itemId) {
      return restTemplate.get(env, "items/{itemId}", ItemDTO.class, itemId);
    }

    public void updateItemsByChangeSet(String appId, Env env, String clusterName, String namespace,
        ItemChangeSets changeSets) {
      restTemplate.post(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/itemset",
          changeSets, Void.class, appId, clusterName, namespace);
    }

    public void updateItem(String appId, Env env, String clusterName, String namespace, long itemId, ItemDTO item) {
      restTemplate.put(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/items/{itemId}",
          item, appId, clusterName, namespace, itemId);

    }

    public ItemDTO createItem(String appId, Env env, String clusterName, String namespace, ItemDTO item) {
      return restTemplate.post(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/items",
          item, ItemDTO.class, appId, clusterName, namespace);
    }

    public ItemDTO createCommentItem(String appId, Env env, String clusterName, String namespace, ItemDTO item) {
      return restTemplate.post(env, "apps/{appId}/clusters/{clusterName}/namespaces/{namespaceName}/comment_items",
                               item, ItemDTO.class, appId, clusterName, namespace);
    }

    public void deleteItem(Env env, long itemId, String operator) {

      restTemplate.delete(env, "items/{itemId}?operator={operator}", itemId, operator);
apollo-portal/src/main/resources/static/scripts/AppUtils.js:115:            return /^(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$|^(([a-zA-Z]|[a-zA-Z][a-zA-Z0-9\-]*[a-zA-Z0-9])\.)*([A-Za-z]|

~~~

#### 5. bash

~~~
sed -n 17,200p apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java; sed -n 25,100p apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceControllerTest.java; sed -n 50,100p apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/ClusterControllerTest.java; sed -n 120,150p apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppControllerTest.java; git log --oneline -- apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java; ls apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/{controller,service,api,component} ; grep -rn "@Valid" --include=*.java apollo-*/src/main | head -40; sed -n 17,110p apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ClusterController.java
~~~

**Result 5**

~~~
exit code 0, 0.3s
package com.ctrip.framework.apollo.openapi.v1.controller;

import com.ctrip.framework.apollo.common.utils.InputValidator;
import com.ctrip.framework.apollo.core.enums.ConfigFileFormat;
import com.ctrip.framework.apollo.openapi.auth.ConsumerPermissionValidator;
import com.ctrip.framework.apollo.openapi.dto.OpenAppNamespaceDTO;
import org.junit.Assert;
import org.junit.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.web.client.HttpClientErrorException;
import static org.hamcrest.Matchers.containsString;

/**
 * Created by kezhenxu at 2019/1/8 18:17.
 *
 * @author kezhenxu ([email removed])
 */
@ActiveProfiles("skipAuthorization")
public class NamespaceControllerTest extends AbstractControllerTest {
  @Autowired
  private ConsumerPermissionValidator consumerPermissionValidator;

  @Test
  public void shouldFailWhenAppNamespaceNameIsInvalid() {
    Assert.assertTrue(consumerPermissionValidator.hasCreateNamespacePermission(null, null));

    OpenAppNamespaceDTO dto = new OpenAppNamespaceDTO();
    dto.setAppId("appId");
    dto.setName("invalid name");
    dto.setFormat(ConfigFileFormat.Properties.getValue());
    dto.setDataChangeCreatedBy("apollo");
    try {
      restTemplate.postForEntity(
          url("/openapi/v1/apps/{appId}/appnamespaces"),
          dto, OpenAppNamespaceDTO.class, dto.getAppId()
      );
      Assert.fail("should throw");
    } catch (HttpClientErrorException e) {
      String result = e.getResponseBodyAsString();
      Assert.assertThat(result, containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
      Assert.assertThat(result, containsString(InputValidator.INVALID_NAMESPACE_NAMESPACE_MESSAGE));
    }
  }
}

/**
 * Created by kezhenxu at 2019/1/8 16:27.
 *
 * @author kezhenxu ([email removed])
 */
public class NamespaceControllerTest extends AbstractControllerTest {
  @Test
  public void create() {
    try {
      NamespaceDTO namespaceDTO = new NamespaceDTO();
      namespaceDTO.setClusterName("cluster");
      namespaceDTO.setNamespaceName("invalid name");
      namespaceDTO.setAppId("whatever");
      restTemplate.postForEntity(
          url("/apps/{appId}/clusters/{clusterName}/namespaces"),
          namespaceDTO, NamespaceDTO.class, namespaceDTO.getAppId(), namespaceDTO.getClusterName());
      Assert.fail("Should throw");
    } catch (HttpClientErrorException e) {
      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
    }
  }
}
  public void testDeleteDefaultFail() {
    Cluster cluster = new Cluster();
    cluster.setName(ConfigConsts.CLUSTER_NAME_DEFAULT);
    when(clusterService.findOne(any(String.class), any(String.class))).thenReturn(cluster);
    clusterController.delete("1", "2", "d");
  }

  @Test
  public void testDeleteSuccess() {
    Cluster cluster = new Cluster();
    when(clusterService.findOne(any(String.class), any(String.class))).thenReturn(cluster);
    clusterController.delete("1", "2", "d");
    verify(clusterService, times(1)).findOne("1", "2");
  }

  @Test
  public void shouldFailWhenRequestBodyInvalid() {
    ClusterDTO cluster = new ClusterDTO();
    cluster.setAppId("valid");
    cluster.setName("notBlank");
    ResponseEntity<ClusterDTO> response =
        restTemplate.postForEntity(baseUrl() + "/apps/{appId}/clusters", cluster, ClusterDTO.class, cluster.getAppId());
    ClusterDTO createdCluster = response.getBody();
    Assert.assertNotNull(createdCluster);
    Assert.assertEquals(cluster.getAppId(), createdCluster.getAppId());
    Assert.assertEquals(cluster.getName(), createdCluster.getName());

    cluster.setName("invalid app name");
    try {
      restTemplate.postForEntity(baseUrl() + "/apps/{appId}/clusters", cluster, ClusterDTO.class, cluster.getAppId());
      Assert.fail("Should throw");
    } catch (HttpClientErrorException e) {
      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
    }
  }

  private String baseUrl() {
    return "http://localhost:" + port;
  }
}
  @Sql(scripts = "/controller/cleanup.sql", executionPhase = ExecutionPhase.AFTER_TEST_METHOD)
  public void testDelete() {
    AppDTO dto = generateSampleDTOData();
    App app = BeanUtils.transform(App.class, dto);
    app = appRepository.save(app);

    restTemplate.delete("http://localhost:{port}/apps/{appId}?operator={operator}", port, app.getAppId(), "test");

    App deletedApp = appRepository.findById(app.getId()).orElse(null);
    Assert.assertNull(deletedApp);
  }

  @Test
  @Sql(scripts = "/controller/cleanup.sql", executionPhase = ExecutionPhase.AFTER_TEST_METHOD)
  public void shouldFailedWhenAppIdIsInvalid() {
    AppDTO dto = generateSampleDTOData();
    dto.setAppId("invalid app id");
    try {
      restTemplate.postForEntity(getBaseAppUrl(), dto, String.class);
      Assert.fail("Should throw");
    } catch (HttpClientErrorException e) {
      Assert.assertEquals(HttpStatus.BAD_REQUEST, e.getStatusCode());
      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));
    }
  }

  private AppDTO generateSampleDTOData() {
    AppDTO dto = new AppDTO();
    dto.setAppId("someAppId");
    dto.setName("someName");
    dto.setOwnerName("someOwner");
d15331b2 Change Copy Right year to 2022 (#4202)
352311e5 Add license headers and add license check to Ci
59d92f6b polish translations and fix some bugs introduced
5cfdd0d1 Revert "add i18n support and English translations (#2641)"
437026f3 add i18n support and English translations (#2641)
15714ac9 fix input validator for app namespace name (#2634)
40c5e478 add cluster related and rollback release open api (#2631)
4dc4035a Enhancement: validates http parameters using javax.validation api (#1858)
58f5ef30 fix regex error
73ce069f Refactor trace related code to make CAT dependency optional
3da14c8c update
5c6081a0 namespace as file
7bdfe80e app and namespace standard
ls: cannot access 'apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/api': No such file or directory
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/component:
txtresolver

apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller:
CommitControllerTest.java
ItemControllerTest.java
SearchControllerTest.java
ServerConfigControllerTest.java
UserInfoControllerTest.java

apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service:
AppNamespaceServiceTest.java
ConfigServiceTest.java
ConfigsExportServiceTest.java
FavoriteServiceTest.java
NamespaceServiceTest.java
apollo-adminservice/src/main/java/com/ctrip/framework/apollo/adminservice/controller/ClusterController.java:49:                           @Valid @RequestBody ClusterDTO dto) {
apollo-adminservice/src/main/java/com/ctrip/framework/apollo/adminservice/controller/AppController.java:53:  public AppDTO create(@Valid @RequestBody AppDTO dto) {
apollo-adminservice/src/main/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceController.java:53:                             @Valid @RequestBody NamespaceDTO dto) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ClusterController.java:60:      @Valid @RequestBody OpenClusterDTO cluster, HttpServletRequest request) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ItemController.java:48:@Validated
apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ItemController.java:175:                                                       @Valid @PositiveOrZero(message = "page should be positive or 0")
apollo-portal/src/main/java/com/ctrip/framework/apollo/openapi/v1/controller/ItemController.java:177:                                                       @Valid @Positive(message = "size should be positive number")
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ClusterController.java:48:                                  @Valid @RequestBody ClusterDTO cluster) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ServerConfigController.java:49:  public ServerConfig createOrUpdate(@Valid @RequestBody ServerConfig serverConfig) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/CommitController.java:36:@Validated
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/CommitController.java:52:                              @Valid @PositiveOrZero(message = "page should be positive or 0") @RequestParam(defaultValue = "0") int page,
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/CommitController.java:53:                              @Valid @Positive(message = "size should be positive number") @RequestParam(defaultValue = "10") int size) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/AppController.java:124:  public App create(@Valid @RequestBody AppModel appModel) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/AppController.java:144:  public void update(@PathVariable String appId, @Valid @RequestBody AppModel appModel) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/AppController.java:174:  public ResponseEntity<Void> create(@PathVariable String env, @Valid @RequestBody App app) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ReleaseController.java:49:@Validated
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ReleaseController.java:147:                                         @Valid @PositiveOrZero(message = "page should be positive or 0") @RequestParam(defaultValue = "0") int page,
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ReleaseController.java:148:                                         @Valid @Positive(message = "size should be positive number") @RequestParam(defaultValue = "5") int size) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ReleaseController.java:161:                                             @Valid @PositiveOrZero(message = "page should be positive or 0") @RequestParam(defaultValue = "0") int page,
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/ReleaseController.java:162:                                             @Valid @Positive(message = "size should be positive number") @RequestParam(defaultValue = "5") int size) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/NamespaceController.java:221:      @Valid @RequestBody AppNamespace appNamespace) {
package com.ctrip.framework.apollo.portal.controller;

import com.ctrip.framework.apollo.common.dto.ClusterDTO;
import com.ctrip.framework.apollo.portal.environment.Env;
import com.ctrip.framework.apollo.portal.service.ClusterService;
import com.ctrip.framework.apollo.portal.spi.UserInfoHolder;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

import javax.validation.Valid;

@RestController
public class ClusterController {

  private final ClusterService clusterService;
  private final UserInfoHolder userInfoHolder;

  public ClusterController(final ClusterService clusterService, final UserInfoHolder userInfoHolder) {
    this.clusterService = clusterService;
    this.userInfoHolder = userInfoHolder;
  }

  @PreAuthorize(value = "@permissionValidator.hasCreateClusterPermission(#appId)")
  @PostMapping(value = "apps/{appId}/envs/{env}/clusters")
  public ClusterDTO createCluster(@PathVariable String appId, @PathVariable String env,
                                  @Valid @RequestBody ClusterDTO cluster) {
    String operator = userInfoHolder.getUser().getUserId();
    cluster.setDataChangeLastModifiedBy(operator);
    cluster.setDataChangeCreatedBy(operator);

    return clusterService.createCluster(Env.valueOf(env), cluster);
  }

  @PreAuthorize(value = "@permissionValidator.isSuperAdmin()")
  @DeleteMapping(value = "apps/{appId}/envs/{env}/clusters/{clusterName:.+}")
  public ResponseEntity<Void> deleteCluster(@PathVariable String appId, @PathVariable String env,
                                            @PathVariable String clusterName){
    clusterService.deleteCluster(Env.valueOf(env), appId, clusterName);
    return ResponseEntity.ok().build();
  }

  @GetMapping(value = "apps/{appId}/envs/{env}/clusters/{clusterName:.+}")
  public ClusterDTO loadCluster(@PathVariable("appId") String appId, @PathVariable String env, @PathVariable("clusterName") String clusterName) {

    return clusterService.loadCluster(appId, Env.valueOf(env), clusterName);
  }

}

~~~

**Solver note**

~~~
Admin service URLs treat `.` and `..` as path segments that get normalised away, and percent-encoding won't fix it, so I'm rejecting those names at creation. I'll check the UI hints and existing rows next, then write the tests first.


~~~

#### 6. bash

~~~
grep -rnE "Namespace.*(Name|Tips|rule)|Cluster\.(Tips|Cluster)|App\.AppId|AppIdTips" apollo-portal/src/main/resources/static/i18n/en.json | cut -c1-300; grep -rn "_ \.\|\- _" docs/en docs/zh --include=*.md | cut -c1-250 | head; cat apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/repository/AppNamespaceRepository.java | tail -30; grep -n "Query" -A2 apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/{AppNamespace,Cluster,App}Repository.java; ls apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller
~~~

**Result 6**

~~~
exit code 0, 0.3s
12:  "Common.Nav.DeleteApp-Cluster-Namespace": "Delete Apps, Clusters, AppNamespace",
23:  "Common.Namespace": "Namespace",
24:  "Common.LinkedNamespace": "LinkedNamespace",
47:  "Component.DeleteNamespace.Title": "Delete Namespace",
93:  "Component.Namespace.Branch.NoPermissionTips": "You are not this project's administrator, nor you have edit or release permission for the namespace. Thus you cannot view the configuration.",
137:  "Component.Namespace.Branch.GrayScaleRule.NoPermissionTips": "You do not have the permission to edit grayscale rule. Only those who have the permission to edit or release the namespace can edit grayscale rule. If you need to edit grayscale rule, please contact the project administrator to appl
148:  "Component.Namespace.Branch.Instance.InstanceClusterName": "Cluster Name",
165:  "Component.Namespace.Header.Title.PrivateTips": "The configuration of private namespace ({{namespace.baseInfo.namespaceName}}) can be only fetched by clients whose AppId is {{appId}}",
167:  "Component.Namespace.Header.Title.PublicTips": "The configuration of namespace ({{namespace.baseInfo.namespaceName}}) can be fetched by any client.",
169:  "Component.Namespace.Header.Title.ExtendTips": "The configuration of namespace ({{namespace.baseInfo.namespaceName}}) will override the configuration of the public namespace, and the combined configuration can only be fetched by clients whose AppId is {{appId}}.",
173:  "Component.Namespace.Master.LoadNamespace": "Load Namespace",
174:  "Component.Namespace.Master.LoadNamespaceTips": "Load Namespace",
178:  "Component.Namespace.Master.Items.PublishTips": "Release configuration",
180:  "Component.Namespace.Master.Items.RollbackTips": "Rollback released configuration",
182:  "Component.Namespace.Master.Items.PublishHistoryTips": "View the release history",
184:  "Component.Namespace.Master.Items.GrantTips": "Manage the configuration edit and release permission",
186:  "Component.Namespace.Master.Items.GrayscaleTips": "Create a test version",
188:  "Component.Namespace.Master.Items.RequestPermissionTips": "You do not have any configuration permission. Please apply.",
189:  "Component.Namespace.Master.Items.DeleteNamespace": "Delete Namespace",
190:  "Component.Namespace.Master.Items.ExportNamespace": "Export Namespace",
191:  "Component.Namespace.Master.Items.ImportNamespace": "Import Namespace",
192:  "Component.Namespace.Master.Items.NoPermissionTips": "You are not this project's administrator, nor you have edit or release permission for the namespace. Thus you cannot view the configuration.",
204:  "Component.Namespace.Master.Items.RevokeItemTips": "Revoke configuration changes",
206:  "Component.Namespace.Master.Items.SyncItemTips": "Synchronize configurations among environments",
208:  "Component.Namespace.Master.Items.DiffItemTips": "Compare the configurations among environments",
211:  "Component.Namespace.Master.Items.Body.ItemsNoPublishedTips": "Tips: This namespace has never been released. Apollo client will not be able to fetch the configuration and will record 404 log information. Please release it in time.",
223:  "Component.Namespace.Master.Items.Body.NoPublishTips": "New configuration, no released value",
230:  "Component.Namespace.Master.Items.Body.NewAddedTips": "New Configuration",
232:  "Component.Namespace.Master.Items.Body.ModifiedTips": "Modified Configuration",
234:  "Component.Namespace.Master.Items.Body.DeletedTips": "Deleted Configuration",
235:  "Component.Namespace.Master.Items.Body.ModifyTips": "Modify",
236:  "Component.Namespace.Master.Items.Body.DeleteTips": "Delete",
242:  "Component.Namespace.Master.Items.Body.Public.NoPublicNamespaceTips1": "Owner of the current public namespace",
243:  "Component.Namespace.Master.Items.Body.Public.NoPublicNamespaceTips2": "hasn't associated this namespace, please contact the owner of {{namespace.parentAppId}} to associate this namespace in the {{namespace.parentAppId}} project.",
261:  "Component.Namespace.Master.Items.Body.Instance.Tips": "Tips: Only show instances who have fetched configurations in the last 24 hrs ",
269:  "Component.Namespace.Master.Items.Body.Instance.ItemCluster": "Cluster Name",
273:  "Component.Namespace.Master.Items.Body.Instance.NoInstanceTips": "No Instance Information",
337:  "Index.SearchNamespace": "Search Public Namespace(AppId or Namespace)",
343:  "Cluster.Tips.1": "By adding clusters, the same program can use different configuration in different clusters (such as different data centers)",
344:  "Cluster.Tips.2": "If the different clusters use the same configuration, there is no need to create clusters",
345:  "Cluster.Tips.3": "By default, Apollo reads IDC attributes in /opt/settings/server.properties(Linux) or C:\\opt\\settings\\server.properties(Windows) files on the machine as cluster names, such as SHAJQ (Jinqiao Data Center), SHAOY (Ouyang Data Center)",
346:  "Cluster.Tips.4": "The cluster name created here should be consistent with the IDC attribute in server.properties on the machine",
350:  "Cluster.ClusterCreated": "Create cluster successfully",
351:  "Cluster.ClusterCreateFailed": "Failed to create cluster",
363:  "Config.MissNamespace": "Missing Namespace",
367:  "Config.CreateAppMissNamespace": "Recover Namespaces",
369:  "Config.AddNamespace": "Add Namespace",
401:  "Config.DeleteNamespaceDenyForMasterInstance.DialogContent": "There are <b>'{{deleteNamespaceContext.namespace.instancesCount}}'</b> instances using namespace ('{{deleteNamespaceContext.namespace.baseInfo.namespaceName}}'), and deleting namespace would cause those instances failed to fetch con
403:  "Config.DeleteNamespaceDenyForBranchInstance.DialogContent": "There are <b>'{{deleteNamespaceContext.namespace.branch.latestReleaseInstances.total}}'</b> instances using the grayscale version of namespace ('{{deleteNamespaceContext.namespace.baseInfo.namespaceName}}') configuration, and deleti
404:  "Config.DeleteNamespaceDenyForPublicNamespace.DialogTitle": "Delete Namespace Failure Tip",
405:  "Config.DeleteNamespaceDenyForPublicNamespace.DialogContent": "Delete Namespace Failure Tip",
406:  "Config.DeleteNamespaceDenyForPublicNamespace.PleaseEnterAppId": "Please enter appId",
412:  "Config.ProjectMissNamespaceInfos": "There are missing namespaces in the current environment. Please click \"Recover Namespaces\" on the left side of the page to do the recovery.",
427:  "Config.DeleteNamespaceFailedTips": "The following projects are associated with this public namespace and they must all be deleted deleting the public Namespace",
429:  "Config.DeleteNamespaceNoPermissionFailedTips": "You do not have Project Administrator permission. Only Administrators can delete namespace. Please ask Project Administrators [{{users}}] to delete namespace.",
433:  "Delete.AppIdTips": "(Please query application information before deleting)",
440:  "Delete.DeleteNamespace": "Delete AppNamespace",
441:  "Delete.DeleteNamespaceTips": "(Note that Namespace and AppNamespace in all environments will be deleted!",
442:  "Delete.DeleteNamespaceTips2": "For public Namespace, it is necessary to ensure that no application associates the AppNamespace",
443:  "Delete.AppNamespaceName": "AppNamespace name",
444:  "Delete.AppNamespaceNameTips": "(For non-properties namespaces, please add the suffix, such as apollo.xml)",
445:  "Delete.AppNamespaceInfo": "AppNamespace Information",
455:  "Delete.PleaseEnterAppIdAndNamespace": "Please enter appId and AppNamespace names",
456:  "Delete.AppNamespaceInfoContent": "AppId: '{{appId}}' AppNamespace name: '{{namespace}}' isPublic: '{{isPublic}}'",
457:  "Delete.ConfirmDeleteNamespace": "Are you sure to delete AppNamespace and Namespace for all environments? AppId: '{{appId}}' environment: 'All environments' AppNamespace name: '{{namespace}}'",
458:  "Namespace.Title": "New Namespace",
459:  "Namespace.UnderstandMore": "(Click to learn more about Namespace)",
460:  "Namespace.Link.Tips1": "Applications can override the configuration of a public namespace by associating a public namespace",
461:  "Namespace.Link.Tips2": "If the application does not need to override the configuration of the public namespace, then there is no need to associate the public namespace",
462:  "Namespace.CreatePublic.Tips1": "The configuration of the public Namespace can be fetched by any application",
463:  "Namespace.CreatePublic.Tips2": "Configuration of public components or the need for multiple applications to share the same configuration can be achieved by creating a public namespace.",
464:  "Namespace.CreatePublic.Tips3": "If other applications need to override the configuration of the public namespace, you can associate the public namespace in other applications, and then configure the configuration that needs to be overridden in the associated namespace.",
465:  "Namespace.CreatePublic.Tips4": "If other applications do not need to override the configuration of public namespace, then there is no need to associate public namespace in other applications.",
466:  "Namespace.CreatePrivate.Tips1": "The configuration of a private Namespace can only be fetched by the application to which it belongs.",
467:  "Namespace.CreatePrivate.Tips2": "Group management configuration can be achieved by creating a private namespace",
468:  "Namespace.CreatePrivate.Tips3": "The format of private namespaces can be xml, yml, yaml, json, txt. You can get the content of namespace in non-property format through the ConfigFile interface in apollo-client.",
469:  "Namespace.CreatePrivate.Tips4": "The 1.3.0 and above versions of apollo-client provide better support for yaml/yml. Config objects can be obtained directly through ConfigService.getConfig(\"someNamespace.yml\"), or through @EnableApolloConfig(\"someNamespace.yml\") or apollo.bootstrap.namespa
470:  "Namespace.CreateNamespace": "Create Namespace",
471:  "Namespace.AssociationPublicNamespace": "Associate Public Namespace",
473:  "Namespace.NamespaceName": "Name",
475:  "Namespace.AutoAddDepartmentPrefixTips": "(The name of a public namespace needs to be globally unique, and adding a department prefix helps ensure global uniqueness)",
476:  "Namespace.NamespaceType": "Type",
477:  "Namespace.NamespaceType.Public": "Public",
478:  "Namespace.NamespaceType.Private": "Private",
480:  "Namespace.Namespace": "Namespace",
481:  "Namespace.PleaseChooseNamespace": "Please select namespace",
482:  "Namespace.LoadingPublicNamespaceError": "Failed to load public namespace",
485:  "Namespace.CheckNamespaceNameLengthTip": "The namespace name should not be longer than 32 characters. Department prefix:'{{departmentLength}}' characters, name {{namespaceLength}} characters",
555:  "SystemRole.AppIdTips": "(Please query the application information first)",
601:  "Open.Manage.ThirdAppIdTips": "(Please check if the third-party application has already exists first)",
610:  "Open.Manage.ManagedNamespace": "Managed Namespace",
611:  "Open.Manage.ManagedNamespaceTips": "(For non-properties namespaces, please add the suffix, such as apollo.xml)",
613:  "Open.Manage.GrantType.Namespace": "Namespace",
634:  "Namespace.Role.InitNamespacePermissionError": "Error initializing authorization",
651:  "Config.Sync.SyncNamespace": "Synchronized Namespace",
759:  "App.AppIdTips": "(Application's unique identifiers)",
784:  "Valdr.App.AppId.Size": "AppId cannot be longer than 64 characters",
785:  "Valdr.App.AppId.Required": "AppId cannot be empty",
788:  "Valdr.Cluster.ClusterName.Size": "Cluster names cannot be longer than 32 characters",
789:  "Valdr.Cluster.ClusterName.Required": "Cluster name cannot be empty",
790:  "Valdr.AppNamespace.NamespaceName.Size": "Namespace name cannot be longer than 32 characters",
791:  "Valdr.AppNamespace.NamespaceName.Required": "Namespace name cannot be empty",
/usr/bin/grep: warning: stray \ before -
 *
 */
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
  @Query("UPDATE AppNamespace SET IsDeleted = 1, DeletedAt = ROUND(UNIX_TIMESTAMP(NOW(4))*1000), DataChange_LastModifiedBy=?2 WHERE AppId=?1 and IsDeleted = 0")
  int batchDeleteByAppId(String appId, String operator);

  @Modifying
  @Query("UPDATE AppNamespace SET IsDeleted = 1, DeletedAt = ROUND(UNIX_TIMESTAMP(NOW(4))*1000), DataChange_LastModifiedBy = ?3 WHERE AppId=?1 and Name = ?2 and IsDeleted = 0")
  int delete(String appId, String namespaceName, String operator);
}
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java:22:import org.springframework.data.jpa.repository.Query;
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java-23-import org.springframework.data.repository.PagingAndSortingRepository;
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java-24-
--
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java:46:  @Query("UPDATE AppNamespace SET IsDeleted = 1, DeletedAt = ROUND(UNIX_TIMESTAMP(NOW(4))*1000), DataChange_LastModifiedBy = ?2 WHERE AppId=?1 and IsDeleted = 0")
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java-47-  int batchDeleteByAppId(String appId, String operator);
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java-48-
--
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java:50:  @Query("UPDATE AppNamespace SET IsDeleted = 1, DeletedAt = ROUND(UNIX_TIMESTAMP(NOW(4))*1000), DataChange_LastModifiedBy = ?3 WHERE AppId=?1 and Name = ?2 and IsDeleted = 0")
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java-51-  int delete(String appId, String namespaceName, String operator);
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppNamespaceRepository.java-52-}
--
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppRepository.java:21:import org.springframework.data.jpa.repository.Query;
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppRepository.java-22-import org.springframework.data.repository.PagingAndSortingRepository;
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppRepository.java-23-import org.springframework.data.repository.query.Param;
--
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppRepository.java:29:  @Query("SELECT a from App a WHERE a.name LIKE %:name%")
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppRepository.java-30-  List<App> findByName(@Param("name") String name);
apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/repository/AppRepository.java-31-
AbstractControllerTest.java
AppControllerIntegrationTest.java
AppControllerTest.java
NamespaceControllerTest.java
NamespaceControllerWithAuthorizationTest.java

~~~

#### 7. edit

~~~
{
 "path": "apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java",
 "old": "    checkClusterName(null, false);\n",
 "new": "    checkClusterName(null, false);\n    checkClusterName(\".\", false);\n    checkClusterName(\"..\", false);\n    checkClusterName(\"...\", true);\n    checkClusterName(\".name\", true);\n    checkClusterName(\"..name\", true);\n    checkClusterName(\"name.\", true);\n    checkClusterName(\"a\", true);\n    checkClusterName(\"-\", true);\n    checkClusterName(\"_\", true);\n"
}
~~~

**Result 7**

~~~
Edited apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java",
 "old": "    checkAppNamespaceName(null, false);\n",
 "new": "    checkAppNamespaceName(null, false);\n    checkAppNamespaceName(\".\", false);\n    checkAppNamespaceName(\"..\", false);\n    checkAppNamespaceName(\"...\", true);\n    checkAppNamespaceName(\".name\", true);\n    checkAppNamespaceName(\"..name\", true);\n    checkAppNamespaceName(\"name.\", true);\n    checkAppNamespaceName(\"a\", true);\n"
}
~~~

**Result 8**

~~~
Edited apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceControllerTest.java",
 "old": "  @Test\n  public void create() {\n    try {\n      NamespaceDTO namespaceDTO = new NamespaceDTO();\n      namespaceDTO.setClusterName(\"cluster\");\n      namespaceDTO.setNamespaceName(\"invalid name\");",
 "new": "  @Test\n  public void create() {\n    shouldFailWhenNamespaceNameIsInvalid(\"invalid name\");\n  }\n\n  @Test\n  public void createWithDotSegmentName() {\n    shouldFailWhenNamespaceNameIsInvalid(\".\");\n    shouldFailWhenNamespaceNameIsInvalid(\"..\");\n  }\n\n  private void shouldFailWhenNamespaceNameIsInvalid(String namespaceName) {\n    try {\n      NamespaceDTO namespaceDTO = new NamespaceDTO();\n      namespaceDTO.setClusterName(\"cluster\");\n      namespaceDTO.setNamespaceName(namespaceName);"
}
~~~

**Result 9**

~~~
Edited apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java",
 "old": "  public void shouldFailWhenAppNamespaceNameIsInvalid() {\n    Assert",
 "new": "  public void shouldFailWhenAppNamespaceNameIsInvalid() {\n    shouldFailWhenAppNamespaceNameIsInvalid(\"invalid name\");\n  }\n\n  @Test\n  public void shouldFailWhenAppNamespaceNameIsDotSegment() {\n    shouldFailWhenAppNamespaceNameIsInvalid(\".\");\n    shouldFailWhenAppNamespaceNameIsInvalid(\"..\");\n  }\n\n  private void shouldFailWhenAppNamespaceNameIsInvalid(String name) {\n    Assert"
}
~~~

**Result 10**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java",
 "old": "    dto.setName(\"invalid name\");",
 "new": "    dto.setName(name);"
}
~~~

**Result 11**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
Next, the sibling cases for cluster and app id, followed by a run before the fix.
~~~

#### 12. edit

~~~
{
 "path": "apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/ClusterControllerTest.java",
 "old": "    cluster.setName(\"invalid app name\");\n    try {\n      restTemplate.postForEntity(baseUrl() + \"/apps/{appId}/clusters\", cluster, ClusterDTO.class, cluster.getAppId());\n      Assert.fail(\"Should throw\");\n    } catch (HttpClientErrorException e) {\n      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));\n    }\n  }",
 "new": "    for (String invalidName : new String[]{\"invalid app name\", \".\", \"..\"}) {\n      cluster.setName(invalidName);\n      try {\n        restTemplate.postForEntity(baseUrl() + \"/apps/{appId}/clusters\", cluster, ClusterDTO.class, cluster.getAppId());\n        Assert.fail(\"Should throw\");\n      } catch (HttpClientErrorException e) {\n        Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));\n      }\n    }\n  }"
}
~~~

**Result 12**

~~~
Edited apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/ClusterControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppControllerTest.java",
 "old": "    dto.setAppId(\"invalid app id\");\n    try {\n      restTemplate.postForEntity(getBaseAppUrl(), dto, String.class);\n      Assert.fail(\"Should throw\");\n    } catch (HttpClientErrorException e) {\n      Assert.assertEquals(HttpStatus.BAD_REQUEST, e.getStatusCode());\n      Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));\n    }\n  }",
 "new": "    for (String invalidAppId : new String[]{\"invalid app id\", \".\", \"..\"}) {\n      dto.setAppId(invalidAppId);\n      try {\n        restTemplate.postForEntity(getBaseAppUrl(), dto, String.class);\n        Assert.fail(\"Should throw\");\n      } catch (HttpClientErrorException e) {\n        Assert.assertEquals(HttpStatus.BAD_REQUEST, e.getStatusCode());\n        Assert.assertThat(new String(e.getResponseBodyAsByteArray()), containsString(InputValidator.INVALID_CLUSTER_NAMESPACE_MESSAGE));\n      }\n    }\n  }"
}
~~~

**Result 13**

~~~
Edited apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppControllerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "mvn -o -q -pl apollo-common,apollo-adminservice,apollo-portal -am test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='InputValidatorTest,NamespaceControllerTest,ClusterControllerTest,AppControllerTest,NamespaceControllerWithAuthorizationTest' 2>&1 | grep -E \"ERROR|Tests run|BUILD|FAIL\" | cut -c1-220 | head -60",
 "timeout_s": 1200
}
~~~

**Result 14**

~~~
exit code 0, 123.1s
[ERROR] Tests run: 2, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.036 s <<< FAILURE! - in com.ctrip.framework.apollo.common.utils.InputValidatorTest
[ERROR] testValidClusterName  Time elapsed: 0.006 s  <<< FAILURE!
[ERROR] testValidAppNamespaceName  Time elapsed: 0 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   InputValidatorTest.testValidAppNamespaceName:49->checkAppNamespaceName:68 expected:<false> but was:<true>
[ERROR]   InputValidatorTest.testValidClusterName:32->checkClusterName:64 expected:<false> but was:<true>
[ERROR] Tests run: 2, Failures: 2, Errors: 0, Skipped: 0
[ERROR] There are test failures.
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - app not found for appId notExists
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - app already exist.
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - Invalid AppId format: Only digits, alphabets and symbol - _ . are allowed
[ERROR] Tests run: 7, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 37.545 s <<< FAILURE! - in com.ctrip.framework.apollo.adminservice.controller.AppControllerTest
[ERROR] shouldFailedWhenAppIdIsInvalid  Time elapsed: 0.211 s  <<< FAILURE!
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - Invalid Namespace format: Only digits, alphabets and symbol - _ . are allowed
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.119 s <<< FAILURE! - in com.ctrip.framework.apollo.adminservice.controller.NamespaceControllerTest
[ERROR] createWithDotSegmentName  Time elapsed: 0.064 s  <<< FAILURE!
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - Invalid Cluster format: Only digits, alphabets and symbol - _ . are allowed
[ERROR] Tests run: 3, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 1.045 s <<< FAILURE! - in com.ctrip.framework.apollo.adminservice.controller.ClusterControllerTest
[ERROR] shouldFailWhenRequestBodyInvalid  Time elapsed: 0.314 s  <<< FAILURE!
[ERROR] com.netflix.discovery.DiscoveryClient - DiscoveryClient_APOLLO-ADMINSERVICE/f60c76e8b480:apollo-adminservice:0 - de-registration failedCannot execute request on any known server
[ERROR] Failures:
[ERROR]   AppControllerTest.shouldFailedWhenAppIdIsInvalid:140 Should throw
[ERROR]   ClusterControllerTest.shouldFailWhenRequestBodyInvalid:81 Should throw
[ERROR]   NamespaceControllerTest.createWithDotSegmentName:39->shouldFailWhenNamespaceNameIsInvalid:52 Should throw
[ERROR] Tests run: 12, Failures: 3, Errors: 0, Skipped: 0
[ERROR] There are test failures.
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:80
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed for 1 times which less than down threshold. down threshold:2, env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - Access is denied
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - Access is denied
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - Invalid Namespace format: Only digits, alphabets and symbol - _ . are allowed & not allowed to end with .json, .yml, .yaml, .xml, .prop
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:80
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env is down because health check failed for 2 times, which equals to down threshold. env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:80
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed for 1 times which less than down threshold. down threshold:2, env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - Invalid Namespace format: Only digits, alphabets and symbol - _ . are allowed & not allowed to end with .json, .yml, .yaml, .xml, .prop
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - App not exist. AppId = appId
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 7.339 s <<< FAILURE! - in com.ctrip.framework.apollo.openapi.v1.controller.NamespaceControllerTest
[ERROR] shouldFailWhenAppNamespaceNameIsDotSegment  Time elapsed: 0.295 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   NamespaceControllerTest.shouldFailWhenAppNamespaceNameIsDotSegment:47->shouldFailWhenAppNamespaceNameIsInvalid:67
[ERROR] Tests run: 7, Failures: 1, Errors: 0, Skipped: 1
[ERROR] There are test failures.

~~~

**Assistant**

~~~
The new cases fail for the issue's reason: `.` and `..` are accepted everywhere. The fix goes in the shared rule.
~~~

#### 15. edit

~~~
{
 "path": "apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java",
 "old": "  public static final String INVALID_CLUSTER_NAMESPACE_MESSAGE = \"Only digits, alphabets and symbol - _ . are allowed\";\n  public static final String INVALID_NAMESPACE_NAMESPACE_MESSAGE = \"not allowed to end with .json, .yml, .yaml, .xml, .properties\";\n  public static final String CLUSTER_NAMESPACE_VALIDATOR = \"[0-9a-zA-Z_.-]+\";\n  private static final String APP_NAMESPACE_VALIDATOR = \"[a-zA-Z0-9._-]+(?<!\\\\.(json|yml|yaml|xml|properties))$\";",
 "new": "  public static final String INVALID_CLUSTER_NAMESPACE_MESSAGE = \"Only digits, alphabets and symbol - _ . are allowed, and the name can not be . or ..\";\n  public static final String INVALID_NAMESPACE_NAMESPACE_MESSAGE = \"not allowed to end with .json, .yml, .yaml, .xml, .properties\";\n  /**\n   * The names are used as url path segments, in which \".\" and \"..\" have a special meaning (current\n   * and parent path) and are removed when the url is normalized, so they could never be accessed.\n   */\n  public static final String CLUSTER_NAMESPACE_VALIDATOR = \"(?!\\\\.{1,2}$)[0-9a-zA-Z_.-]+\";\n  private static final String APP_NAMESPACE_VALIDATOR = CLUSTER_NAMESPACE_VALIDATOR + \"(?<!\\\\.(json|yml|yaml|xml|properties))$\";"
}
~~~

**Result 15**

~~~
Edited apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "CHANGES.md",
 "old": "(https://github.com/apolloconfig/apollo/pull/4564)\n",
 "new": "(https://github.com/apolloconfig/apollo/pull/4564)\n* [fix create namespace with single dot 500 error]()\n"
}
~~~

**Result 16**

~~~
Edited CHANGES.md (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "mvn -o -pl apollo-common,apollo-biz,apollo-adminservice,apollo-portal -am test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true > /tmp/out.log 2>&1; grep -E \"Tests run:.*(Fail|Err)|BUILD|<<<|SUCCESS|FAILURE\" /tmp/out.log | grep -vE \"Time elapsed.*[^!] - in\" | cut -c1-220; git status --short; git diff CHANGES.md",
 "timeout_s": 2400
}
~~~

**Result 17**

~~~
exit code 0, 199.4s
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,526 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 198 HeapByteBuffer@48cbb853[p=0,l=198,c=8192,r=198]={<<<GET / HTTP/1.1\r\nCache-Con...nection: keep-alive\r\n\r\n
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,527 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@598309c4::SocketChannelEndPoint@3fedeaf9{l=/127.0.0.1:32999,r=/127.0.0.1:50582,OPEN,fill=-,flush=-,to=
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,527 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@598309c4::SocketChannelEndPoint@3fedeaf9{l=/127.0.0.1:32999,r=/127.0.0.1:50582,OPEN,fill=-,flush=-,to=
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,527 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=START HeapByteBuffer@48cbb853[p=0,l=198,c=8192,r=198]={<<<GET / HTTP/1.1\r\nCache-Con...nection: keep-alive\r\n
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,614 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array HeapByteBuffer@6aeb43f7[p=0,l=93,c=512,r=93]={<<<HTTP/1.1 200 \nDate: Tue, ...plain;charset=utf-8\r\n\r\n>>>\
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,617 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array) s=OPEN,api=BLOCKING,sc=false,e=null aggregated !flush DirectByteBuffer@7a7fb19e[p=0,l=93,c=32768,r=93]={<<<H
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,617 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array HeapByteBuffer@4a3ba1dd[p=0,l=1,c=512,r=1]={<<<\n>>>TTP/1.1 2...\x00\x00\x00\x00\x00\x00\x00})
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,617 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array) s=OPEN,api=BLOCKING,sc=false,e=null aggregated !flush DirectByteBuffer@7a7fb19e[p=0,l=94,c=32768,r=94]={<<<H
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,620 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@48cbb853[p=0,l=0,c=8192,r=0]={<<<>>>GET / HTT...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,620 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@48cbb853[p=0,l=0,c=8192,r=0]={<<<>>>GET / HTT...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,622 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@598309c4::SocketChannelEndPoint@3fedeaf9{l=/127.0.0.1:32999,r=/127.0.0.1:50582,OPEN,fill=-,flush=-,to=
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,622 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@598309c4::SocketChannelEndPoint@3fedeaf9{l=/127.0.0.1:32999,r=/127.0.0.1:50582,OPEN,fill=-,flush=-,to=
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,622 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=CONTENT HeapByteBuffer@48cbb853[p=0,l=0,c=8192,r=0]={<<<>>>GET / HTT...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,634 DEBUG [org.eclipse.jetty.server.HttpOutput] complete(org.eclipse.jetty.util.Callback$3@2f16227b) s=CLOSING,api=BLOCKED,sc=false,e=null s=false e=null, c=DirectByteBu
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,635 DEBUG [org.eclipse.jetty.server.HttpChannel] sendResponse info=null content=DirectByteBuffer@7a7fb19e[p=0,l=94,c=32768,r=94]={<<<HTTP/1.1 200 \nDate: Tue, ...lain;ch
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,638 DEBUG [org.eclipse.jetty.http.HttpGenerator] generateHeaders HTTP/1.1{s=200,h=2,cl=-1} last=true content=DirectByteBuffer@7a7fb19e[p=0,l=94,c=32768,r=94]={<<<HTTP/1.
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,639 DEBUG [org.eclipse.jetty.io.WriteFlusher] write: WriteFlusher@fb7f797{IDLE}->null [HeapByteBuffer@48cbb853[p=0,l=149,c=8192,r=149]={<<<HTTP/1.1 200 OK\r\nDate: Tu...
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,669 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@48cbb853[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,669 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@48cbb853[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,669 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@598309c4::SocketChannelEndPoint@3fedeaf9{l=/127.0.0.1:32999,r=/127.0.0.1:50582,OPEN,fill=-,flush=-,to=
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,670 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@598309c4::SocketChannelEndPoint@3fedeaf9{l=/127.0.0.1:32999,r=/127.0.0.1:50582,OPEN,fill=-,flush=-,to=
[apollo-client][qtp82517097-24]2026-12-22 01:31:20,670 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=START HeapByteBuffer@48cbb853[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp311559967-33]2026-12-22 01:31:20,810 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 198 HeapByteBuffer@265a181b[p=0,l=198,c=8192,r=198]={<<<GET / HTTP/1.1\r\nCache-Con...nection: keep-alive\r\n\r\
[apollo-client][qtp311559967-33]2026-12-22 01:31:20,811 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@1dc2a063::SocketChannelEndPoint@15aa4ff3{l=/127.0.0.1:32999,r=/127.0.0.1:50596,OPEN,fill=-,flush=-,to
[apollo-client][qtp311559967-33]2026-12-22 01:31:20,811 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@1dc2a063::SocketChannelEndPoint@15aa4ff3{l=/127.0.0.1:32999,r=/127.0.0.1:50596,OPEN,fill=-,flush=-,to
[apollo-client][qtp311559967-33]2026-12-22 01:31:20,811 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=START HeapByteBuffer@265a181b[p=0,l=198,c=8192,r=198]={<<<GET / HTTP/1.1\r\nCache-Con...nection: keep-alive\r\
[apollo-client][qtp311559967-33]2026-12-22 01:31:20,816 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array HeapByteBuffer@289de2a0[p=0,l=93,c=512,r=93]={<<<HTTP/1.1 404 \nDate: Tue, ...plain;charset=utf-8\r\n\r\n>>>
[apollo-client][qtp311559967-33]2026-12-22 01:31:20,816 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array) s=OPEN,api=BLOCKING,sc=false,e=null
...[4179 characters omitted]...
c=32768,r=94]={<<<
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,190 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>GET /serv...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,190 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>GET /serv...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,191 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,191 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,191 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=CONTENT HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>GET /serv...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,192 DEBUG [org.eclipse.jetty.server.HttpOutput] complete(org.eclipse.jetty.util.Callback$3@4a54867a) s=CLOSING,api=BLOCKED,sc=false,e=null s=false e=null, c=DirectByteB
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,192 DEBUG [org.eclipse.jetty.server.HttpChannel] sendResponse info=null content=DirectByteBuffer@3ee766c6[p=0,l=94,c=32768,r=94]={<<<HTTP/1.1 200 \nDate: Tue, ...lain;c
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,192 DEBUG [org.eclipse.jetty.http.HttpGenerator] generateHeaders HTTP/1.1{s=200,h=2,cl=-1} last=true content=DirectByteBuffer@3ee766c6[p=0,l=94,c=32768,r=94]={<<<HTTP/1
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,193 DEBUG [org.eclipse.jetty.io.WriteFlusher] write: WriteFlusher@1b8e68aa{IDLE}->null [HeapByteBuffer@341f0db6[p=0,l=149,c=8192,r=149]={<<<HTTP/1.1 200 OK\r\nDate: Tu.
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,194 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,194 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,194 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,194 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-43]2026-12-22 01:31:21,194 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=START HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,238 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 213 HeapByteBuffer@341f0db6[p=0,l=213,c=8192,r=213]={<<<GET /services/config HTTP...nection: keep-alive\r\n\r\n>
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,238 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,238 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,238 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=START HeapByteBuffer@341f0db6[p=0,l=213,c=8192,r=213]={<<<GET /services/config HTTP...nection: keep-alive\r\n\
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,261 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array HeapByteBuffer@12dc9f0d[p=0,l=93,c=512,r=93]={<<<HTTP/1.1 200 \nDate: Tue, ...plain;charset=utf-8\r\n\r\n>>>
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,264 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array) s=OPEN,api=BLOCKING,sc=false,e=null aggregated !flush DirectByteBuffer@3ee766c6[p=0,l=93,c=32768,r=93]={<<<
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,265 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array HeapByteBuffer@4c6600a8[p=0,l=1,c=512,r=1]={<<<\n>>>TTP/1.1 2...\x00\x00\x00\x00\x00\x00\x00})
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,265 DEBUG [org.eclipse.jetty.server.HttpOutput] write(array) s=OPEN,api=BLOCKING,sc=false,e=null aggregated !flush DirectByteBuffer@3ee766c6[p=0,l=94,c=32768,r=94]={<<<
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,271 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>GET /serv...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,271 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>GET /serv...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,271 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,271 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,271 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=CONTENT HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>GET /serv...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,272 DEBUG [org.eclipse.jetty.server.HttpOutput] complete(org.eclipse.jetty.util.Callback$3@6a819a24) s=CLOSING,api=BLOCKED,sc=false,e=null s=false e=null, c=DirectByteB
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,272 DEBUG [org.eclipse.jetty.server.HttpChannel] sendResponse info=null content=DirectByteBuffer@3ee766c6[p=0,l=94,c=32768,r=94]={<<<HTTP/1.1 200 \nDate: Tue, ...lain;c
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,272 DEBUG [org.eclipse.jetty.http.HttpGenerator] generateHeaders HTTP/1.1{s=200,h=2,cl=-1} last=true content=DirectByteBuffer@3ee766c6[p=0,l=94,c=32768,r=94]={<<<HTTP/1
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,272 DEBUG [org.eclipse.jetty.io.WriteFlusher] write: WriteFlusher@1b8e68aa{IDLE}->null [HeapByteBuffer@341f0db6[p=0,l=149,c=8192,r=149]={<<<HTTP/1.1 200 OK\r\nDate: Tu.
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,277 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,277 DEBUG [org.eclipse.jetty.io.ChannelEndPoint] filled 0 HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,277 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,277 DEBUG [org.eclipse.jetty.server.HttpConnection] HttpConnection@3ecb1661::SocketChannelEndPoint@2d6e2dbf{l=/127.0.0.1:32999,r=/127.0.0.1:50608,OPEN,fill=-,flush=-,to
[apollo-client][qtp641980258-38]2026-12-22 01:31:21,277 DEBUG [org.eclipse.jetty.http.HttpParser] parseNext s=START HeapByteBuffer@341f0db6[p=0,l=0,c=8192,r=0]={<<<>>>HTTP/1.1 ...\x00\x00\x00\x00\x00\x00\x00}
[INFO] Tests run: 103, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 19, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 69, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 60, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 47, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Tests run: 167, Failures: 0, Errors: 0, Skipped: 1
[INFO] Apollo ............................................. SUCCESS [  2.577 s]
[INFO] Apollo Core ........................................ SUCCESS [ 11.583 s]
[INFO] Apollo Common ...................................... SUCCESS [  8.527 s]
[INFO] Apollo Biz ......................................... SUCCESS [ 49.611 s]
[INFO] Apollo AdminService ................................ SUCCESS [ 58.759 s]
[INFO] Apollo Open Api .................................... SUCCESS [  6.594 s]
[INFO] Apollo Portal ...................................... SUCCESS [ 55.990 s]
[INFO] BUILD SUCCESS
 M CHANGES.md
 M apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/AppControllerTest.java
 M apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/ClusterControllerTest.java
 M apollo-adminservice/src/test/java/com/ctrip/framework/apollo/adminservice/controller/NamespaceControllerTest.java
 M apollo-common/src/main/java/com/ctrip/framework/apollo/common/utils/InputValidator.java
 M apollo-common/src/test/java/com/ctrip/framework/apollo/common/utils/InputValidatorTest.java
 M apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/NamespaceControllerTest.java
diff --git a/CHANGES.md b/CHANGES.md
index 6fca4529..e12cf4e4 100644
--- a/CHANGES.md
+++ b/CHANGES.md
@@ -31,6 +31,7 @@ Apollo 2.1.0
 * [add an option to custom oidc userDisplayName](https://github.com/apolloconfig/apollo/pull/4507)
 * [fix openapi item with url illegalKey 400 error](https://github.com/apolloconfig/apollo/pull/4549)
 * [fix the exception occurred when publish/rollback namespaces with grayrelease](https://github.com/apolloconfig/apollo/pull/4564)
+* [fix create namespace with single dot 500 error]()

 ------------------
 All issues and pull requests are [here](https://github.com/apolloconfig/apollo/milestone/11?closed=1)

~~~

**Assistant**

~~~
Creating a namespace named `.` (or `..`) is now refused with a 400 and a clear message, so the 500 on refresh can no longer be set up this way. The new tests failed before the fix. They now pass, along with the existing tests in core, common, biz, adminservice, openapi and portal.

**Cause:** the name check allowed a bare `.`. The portal puts the namespace name into admin service URLs such as `.../namespaces/./items`. There `.` means "current path" and gets stripped, so the request goes to the wrong address. Encoding the dot wouldn't help, because servers decode it before stripping. I worked this out from the code rather than by reproducing the 500 on a running portal.

**Fix:** the change is in the shared rule in `InputValidator.java`:
- **Coverage:** cluster names and app ids use the same check and the same kind of URLs, so `.` and `..` are refused for them too, in the portal, the open API and the admin service.
- **Still allowed:** names that merely contain dots, such as `.name`, `name.`, `a.b` and `...`, work as before.
- **Error message:** it now ends with "and the name can not be . or ..".

**Before you merge:**
- **Existing `.` namespaces:** this only stops new ones. Any already created will still break the page and can't be deleted through the URL-based API, so they need to be removed in the database (both the portal and config databases).
- **Changelog:** I added a line to `CHANGES.md` with an empty link, so please fill in the PR number.

I also added tests for `.` and `..` to the validator, admin service and open API test classes; as test files, they are left out of the patch.
~~~

Session completed.
