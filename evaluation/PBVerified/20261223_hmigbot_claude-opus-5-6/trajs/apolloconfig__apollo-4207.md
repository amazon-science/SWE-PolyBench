# apolloconfig__apollo-4207

Local evaluation result: unresolved.

Submitted patch SHA-256: `5de4737baddf939ee8f866090e0b04af62b027a3f5f76b5f57a9eea4670181d5`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rl "AuthUserPasswordChecker\|UserPasswordChecker" --include=* . | grep -v /target/; cat $(find . -name "AuthUserPasswordChecker*.java" -not -path "*/target/*"); cat CHANGES.md; cat apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java
~~~

**Result 1**

~~~
exit code 0, 0.9s
96ee53a2 Allow disable apollo client cache (#4199)
7fb6b8b8 build: add github-actions to CLAssistant's allowlist
d15331b2 Change Copy Right year to 2022 (#4202)
./.git/index
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/UserPasswordChecker.java
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java
./apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java
./apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java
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
package com.ctrip.framework.apollo.portal.util.checker;

import com.google.common.base.Strings;
import java.util.Arrays;
import java.util.List;
import java.util.regex.Pattern;
import org.springframework.stereotype.Component;

@Component
public class AuthUserPasswordChecker implements UserPasswordChecker {

  private static final Pattern PWD_PATTERN = Pattern
      .compile("^(?=.*[0-9].*)(?=.*[a-zA-Z].*).{8,20}$");

  private static final List<String> LIST_OF_CODE_FRAGMENT = Arrays.asList(
      "111", "222", "333", "444", "555", "666", "777", "888", "999", "000",
      "001122", "112233", "223344", "334455", "445566", "556677", "667788", "778899", "889900",
      "009988", "998877", "887766", "776655", "665544", "554433", "443322", "332211", "221100",
      "0123", "1234", "2345", "3456", "4567", "5678", "6789", "7890",
      "0987", "9876", "8765", "7654", "6543", "5432", "4321", "3210",
      "1q2w", "2w3e", "3e4r", "5t6y", "abcd", "qwer", "asdf", "zxcv"
  );

  @Override
  public CheckResult checkWeakPassword(String password) {
    if (!PWD_PATTERN.matcher(password).matches()) {
      return new CheckResult(Boolean.FALSE,
          "Password needs a number and letter and between 8~20 characters");
    }
    if (isCommonlyUsed(password)) {
      return new CheckResult(Boolean.FALSE,
          "Passwords cannot be consecutive, regular letters or numbers. And cannot be commonly used. "
              + "e.g: abcd1234, 1234qwer, 1q2w3e4r, 1234asdfghjk, ...");
    }
    return new CheckResult(Boolean.TRUE, null);
  }

  /**
   * @return The password contains code fragment or is blank.
   */
  private boolean isCommonlyUsed(String password) {
    if (Strings.isNullOrEmpty(password)) {
      return true;
    }
    for (String s : LIST_OF_CODE_FRAGMENT) {
      if (password.toLowerCase().contains(s)) {
        return true;
      }
    }
    return false;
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
package com.ctrip.framework.apollo.portal.util;

import com.ctrip.framework.apollo.portal.util.checker.AuthUserPasswordChecker;
import com.ctrip.framework.apollo.portal.util.checker.CheckResult;
import java.util.Arrays;
import java.util.List;
import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;

public class AuthUserPasswordCheckerTest {

  private AuthUserPasswordChecker checker;

  @Before
  public void setup() {
    checker = new AuthUserPasswordChecker();
  }

  @Test
  public void testRegexMatch() {
    List<String> unMatchList = Arrays.asList(
        "11111111",
        "oibjdiel",
        "oso87b6",
        "0vb9xibowkd8bz9dsxbef"
    );
    String exceptedErrMsg = "Password needs a number and letter and between 8~20 characters";

    for (String p : unMatchList) {
      CheckResult res = checker.checkWeakPassword(p);
      Assert.assertFalse(res.isSuccess());
      Assert.assertEquals(exceptedErrMsg, res.getMessage());
    }

    List<String> matchList = Arrays.asList(
        "pziv0g87",
        "8f7zjpf8sci93",
        "Upz4jF8u2yjV3wn8zp6c"
    );

    for (String p : matchList) {
      CheckResult res = checker.checkWeakPassword(p);
      Assert.assertTrue(res.isSuccess());
    }
  }

  @Test
  public void testIsWeakPassword() {
    List<String> weakPwdList = Arrays.asList(
        "a1234567", "b98765432", "c11111111", "d2222222", "e3333333", "f4444444",
        "g5555555", "h6666666", "i7777777", "j8888888", "k9999999", "l0000000",
        "1q2w3e4r", "qwertyuiop1", "asdfghjkl2", "asdfghjkl3", "abcd1234"
    );
    String exceptedErrMsg =
        "Passwords cannot be consecutive, regular letters or numbers. And cannot be commonly used.";

    for (String p : weakPwdList) {
      CheckResult res = checker.checkWeakPassword(p);
      Assert.assertFalse(res.isSuccess());
      Assert.assertTrue(res.getMessage().startsWith(exceptedErrMsg));
    }

    CheckResult res = checker.checkWeakPassword("1s39gvisk");
    Assert.assertTrue(res.isSuccess());
  }

}Changes by Version
==================
Release Notes.

Apollo 2.0.0

------------------
* [Fix issue that the $ symbol is not used when reading shell variables](https://github.com/ctripcorp/apollo/pull/3890)
* [Bump
...[1030 characters omitted]...
config/apollo/pull/4013)
* [public namespace basic function](https://github.com/apolloconfig/apollo/pull/3850)
* [Bump version to 2.0.0 and drop java 1.7 support](https://github.com/apolloconfig/apollo/pull/4015)
* [Optimize home page style](https://github.com/apolloconfig/apollo/pull/4052)
* [Support Java 17](https://github.com/apolloconfig/apollo/pull/4060)
* [Optimize top navbar style](https://github.com/apolloconfig/apollo/pull/4073)
* [Support export/import configs by apollo env](https://github.com/apolloconfig/apollo/pull/3947)
* [Catch LinkageError for ClassLoaderUtil.isClassPresent in case class is present but is failed to load](https://github.com/apolloconfig/apollo/pull/4097)
* [Split helm chart into another repo](https://github.com/apolloconfig/apollo/pull/4125)
* [fix gray publish refresh item status](https://github.com/apolloconfig/apollo/pull/4128)
* [Support only show difference keys when compare namespace](https://github.com/apolloconfig/apollo/pull/4165)
* [Fix the issue that property placeholder doesn't work for dubbo reference beans](https://github.com/apolloconfig/apollo/pull/4175)
* [Fix the NPE occurred when using EnableApolloConfig with Spring 3.1.1](https://github.com/apolloconfig/apollo/pull/4180)
* [Bump guava from 29.0 to 31.0.1](https://github.com/apolloconfig/apollo/pull/4182)
* [fix the json number display issue when it's longer than 16](https://github.com/apolloconfig/apollo/pull/4183)
* [Bump client springboot version](https://github.com/apolloconfig/apollo/pull/4189)
* [The release history of namespaces that are not properties will also show comments and release times](https://github.com/apolloconfig/apollo/pull/4198)
* [Add unit tests for Utils](https://github.com/apolloconfig/apollo/pull/4193)
* [Change Copy Right year to 2022](https://github.com/apolloconfig/apollo/pull/4202)
* [Allow disable apollo client cache](https://github.com/apolloconfig/apollo/pull/4199)

------------------
All issues and pull requests are [here](https://github.com/ctripcorp/apollo/milestone/8?closed=1)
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
package com.ctrip.framework.apollo.portal.component.config;


import com.ctrip.framework.apollo.common.config.RefreshableConfig;
import com.ctrip.framework.apollo.common.config.RefreshablePropertySource;
import com.ctrip.framework.apollo.portal.entity.vo.Organization;
import com.ctrip.framework.apollo.portal.environment.Env;
import com.ctrip.framework.apollo.portal.service.PortalDBPropertySource;
import com.ctrip.framework.apollo.portal.service.SystemRoleManagerService;
import com.google.common.base.Strings;
import com.google.common.collect.Lists;
import com.google.common.collect.Sets;
import com.google.gson.Gson;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Component
public class PortalConfig extends RefreshableConfig {

  private static final Logger logger = LoggerFactory.getLogger(PortalConfig.class);

  private static final Gson GSON = new Gson();
  private static final Type ORGANIZATION = new TypeToken<List<Organization>>() {
  }.getType();

  /**
   * meta servers config in "PortalDB.ServerConfig"
   */
  private static final Type META_SERVERS = new TypeToken<Map<String, String>>(){}.getType();

  private final PortalDBPropertySource portalDBPropertySource;

  public PortalConfig(final PortalDBPropertySource portalDBPropertySource) {
    this.portalDBPropertySource = portalDBPropertySource;
  }

  @Override
  public List<RefreshablePropertySource> getRefreshablePropertySources() {
    return Collections.singletonList(portalDBPropertySource);
  }

  /***
   * Level: important
   **/
  public List<Env> portalSupportedEnvs() {
    String[] configurations = getArrayProperty("apollo.portal.envs", new String[]{"FAT", "UAT", "PRO"});
    List<Env> envs = Lists.newLinkedList();

    for (String env : configurations) {
      envs.add(Env.addEnvironment(env));
    }

    return envs;
  }

  /**
   * @return the relationship between environment and its meta server. empty if meet exception
   */
  public Map<String, String> getMetaServers() {
    final String key = "apollo.portal.meta.servers";
    String jsonContent = getValue(key);
    if (null == jsonContent) {
      return Collections.emptyMap();
    }

    // watch out that the format of content may be wrong
    // that will cause exception
    Map<String, String> map = Collections.emptyMap();
    try {
      // try to parse
      map = GSON.fromJson(jsonContent, META_SERVERS);
    } catch (Exception e) {
      logger.error("Wrong format for: {}", key, e);
    }
    return map;
  }

  public List<String> superAdmins() {
    String superAdminConfig = getValue("superAdmin", "");
    if (Strings.isNullOrEmpty(superAdminConfig)) {
      return Collections.emptyList();
    }
    return splitter.splitToList(superAdminConfig);
  }

  public Set<Env> emailSupportedEnvs() {
    String[] configurations = getArrayProperty("email.supported.envs", null);

    Set<Env> result = Sets.newHashSet();
    if (configurations == null || configurations.length == 0) {
      return result;
    }

    for (String env : configurations) {
      result.add(Env.valueOf(env));
    }

    return result;
  }

  public Set<Env> webHookSupportedEnvs() {
    String[] configurations = getArrayProperty("webhook.supported.envs", null);

    Set<Env> result = Sets.newHashSet();
    if (configurations == null || configurations.length == 0) {
      return result;
    }

    for (String env : configurations) {
      result.add(Env.valueOf(env));
    }

    return result;
  }

  public boolean isConfigViewMemberOnly(String env) {
    String[] configViewMemberOnlyEnvs = getArrayProperty("configView.memberOnly.envs", new String[0]);

    for (String memberOnlyEnv : configViewMemberOnlyEnvs) {
      if (memberOnlyEnv.equalsIgnoreCase(env)) {
        return true;
      }
    }

    return false;
  }

  /***
   * Level: normal
   **/
  public int connectTimeout() {
    return getIntProperty("api.connectTimeout", 3000);
  }

  public int readTimeout() {
    return getIntProperty("api.readTimeout", 10000);
  }

  public List<Organization> organizations() {

    String organizations = getValue("organizations");
    return organizations == null ? Collections.emptyList() : GSON.fromJson(organizations, ORGANIZATION);
  }

  public String portalAddress() {
    return getValue("apollo.portal.address");
  }

  public boolean isEmergencyPublishAllowed(Env env) {
    String targetEnv = env.name();

    String[] emergencyPublishSupportedEnvs = getArrayProperty("emergencyPublish.supported.envs", new String[0]);

    for (String supportedEnv : emergencyPublishSupportedEnvs) {
      if (Objects.equals(targetEnv, supportedEnv.toUpperCase().trim())) {
        return true;
      }
    }

    return false;
  }

  /***
   * Level: low
   **/
  public Set<Env> publishTipsSupportedEnvs() {
    String[] configurations = getArrayProperty("namespace.publish.tips.supported.envs", null);

    Set<Env> result = Sets.newHashSet();
    if (configurations == null || configurations.length == 0) {
      return result;
    }

    for (String env : configurations) {
      result.add(Env.valueOf(env));
    }

    return result;
  }

  public String consumerTokenSalt() {
    return getValue("consumer.token.salt", "apollo-portal");
  }

  public boolean isEmailEnabled() {
    return getBooleanProperty("email.enabled", false);
  }

  public String emailConfigHost() {
    return getValue("email.config.host", "");
  }

  public String emailConfigUser() {
    return getValue("email.config.user", "");
  }

  public String emailConfigPassword() {
    return getValue("email.config.password", "");
  }

  public String emailSender() {
    String value = getValue("email.sender", "");
    if (Strings.isNullOrEmpty(value)) {
      value = emailConfigUser();
    }
    return value;
  }

  public String emailTemplateFramework() {
    return getValue("email.template.framework", "");
  }

  public String emailReleaseDiffModuleTemplate() {
    return getValue("email.template.release.module.diff", "");
  }

  public String emailRollbackDiffModuleTemplate() {
    return getValue("email.template.rollback.module.diff", "");
  }

  public String emailGrayRulesModuleTemplate() {
    return getValue("email.template.release.module.rules", "");
  }

  public String wikiAddress() {
    return getValue("wiki.address", "https://www.apolloconfig.com");
  }

  public boolean canAppAdminCreatePrivateNamespace() {
    return getBooleanProperty("admin.createPrivateNamespace.switch", true);
  }

  public boolean isCreateApplicationPermissionEnabled() {
    return getBooleanProperty(SystemRoleManagerService.CREATE_APPLICATION_LIMIT_SWITCH_KEY, false);
  }

  public boolean isManageAppMasterPermissionEnabled() {
    return getBooleanProperty(SystemRoleManagerService.MANAGE_APP_MASTER_LIMIT_SWITCH_KEY, false);
  }

  public String getAdminServiceAccessTokens() {
    return getValue("admin-service.access.tokens");
  }

  public String[] webHookUrls() {
    return getArrayProperty("config.release.webhook.service.url", null);
  }

  public boolean supportSearchByItem() {
    return getBooleanProperty("searchByItem.switch", true);
  }
}

~~~

#### 2. bash

~~~
cd /testbed; ls apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/component/config apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/checker; cat apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/AllTests.java | tail -60; grep -rn "PortalConfig(" --include=*.java . ; grep -rn "CheckResult\|user-password\|password" --include=*.java -il apollo-portal/src; cat apollo-common/src/main/java/com/ctrip/framework/apollo/common/config/RefreshableConfig.java; grep -n "^#### 3.1" docs/*/deployment/distributed-deployment-guide.md
~~~

**Result 2**

~~~
exit code 1, 0.4s
ls: cannot access 'apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/component/config': No such file or directory
ls: cannot access 'apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/checker': No such file or directory
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util:
AuthUserPasswordCheckerTest.java
ConfigFileUtilsTest.java
KeyValueUtilsTest.java
RoleUtilsTest.java
cat: apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/AllTests.java: No such file or directory
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java:57:  public PortalConfig(final PortalDBPropertySource portalDBPropertySource) {
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/PasswordEncoderAdapter.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/ApolloPasswordEncoderFactory.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/springsecurity/SpringSecurityUserService.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/OidcLocalUserServiceImpl.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/oidc/PlaceholderPasswordEncoder.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/configuration/LdapProperties.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/configuration/AuthConfiguration.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/ldap/ApolloLdapAuthenticationProvider.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/spi/defaultimpl/DefaultEmailService.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/entity/po/UserPO.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/service/ConfigsImportService.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/UserPasswordChecker.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/CheckResult.java
apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java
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
package com.ctrip.framework.apollo.common.config;

import com.google.common.base.Splitter;
import com.google.common.base.Strings;

import com.ctrip.framework.apollo.core.utils.ApolloThreadFactory;
import com.ctrip.framework.apollo.tracer.Tracer;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.env.ConfigurableEnvironment;
import org.springframework.util.CollectionUtils;

import java.util.List;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

import javax.annotation.PostConstruct;


public abstract class RefreshableConfig {

  private static final Logger logger = LoggerFactory.getLogger(RefreshableConfig.class);

  private static final String LIST_SEPARATOR = ",";
  //TimeUnit: second
  private static final int CONFIG_REFRESH_INTERVAL = 60;

  protected Splitter splitter = Splitter.on(LIST_SEPARATOR).omitEmptyStrings().trimResults();

  @Autowired
  private ConfigurableEnvironment environment;

  private List<RefreshablePropertySource> propertySources;

  /**
   * register refreshable property source.
   * Notice: The front property source has higher priority.
   */
  protected abstract List<RefreshablePropertySource> getRefreshablePropertySources();

  @PostConstruct
  public void setup() {

    propertySources = getRefreshablePropertySources();
    if (CollectionUtils.isEmpty(propertySources)) {
      throw new IllegalStateException("Property sources can not be empty.");
    }

    //add property source to environment
    for (RefreshablePropertySource propertySource : propertySources) {
      propertySource.refresh();
      environment.getPropertySources().addLast(propertySource);
    }

    //task to update configs
    ScheduledExecutorService
        executorService =
        Executors.newScheduledThreadPool(1, ApolloThreadFactory.create("ConfigRefresher", true));

    executorService
        .scheduleWithFixedDelay(() -> {
          try {
            propertySources.forEach(RefreshablePropertySource::refresh);
          } catch (Throwable t) {
            logger.error("Refresh configs failed.", t);
            Tracer.logError("Refresh configs failed.", t);
          }
        }, CONFIG_REFRESH_INTERVAL, CONFIG_REFRESH_INTERVAL, TimeUnit.SECONDS);
  }

  public int getIntProperty(String key, int defaultValue) {
    try {
      String value = getValue(key);
      return value == null ? defaultValue : Integer.parseInt(value);
    } catch (Throwable e) {
      Tracer.logError("Get int property failed.", e);
      return defaultValue;
    }
  }

  public boolean getBooleanProperty(String key, boolean defaultValue) {
    try {
      String value = getValue(key);
      return value == null ? defaultValue : "true".equals(value);
    } catch (Throwable e) {
      Tracer.logError("Get boolean property failed.", e);
      return defaultValue;
    }
  }

  public String[] getArrayProperty(String key, String[] defaultValue) {
    try {
      String value = getValue(key);
      return Strings.isNullOrEmpty(value) ? defaultValue : value.split(LIST_SEPARATOR);
    } catch (Throwable e) {
      Tracer.logError("Get array property failed.", e);
      return defaultValue;
    }
  }

  public String getValue(String key, String defaultValue) {
    try {
      return environment.getProperty(key, defaultValue);
    } catch (Throwable e) {
      Tracer.logError("Get value failed.", e);
      return defaultValue;
    }
  }

  public String getValue(String key) {
    return environment.getProperty(key);
  }

}

~~~

#### 3. bash

~~~
cd /testbed; ls docs/*/deployment; grep -rn "searchByItem.switch\|apollo.portal.meta.servers\|admin-service.access.tokens" --exclude-dir=target --exclude-dir=node_modules --exclude-dir=.git . | cut -c1-260; grep -n "^#### 3.1.1\|^### 3.2" -A14 docs/zh/deployment/distributed-deployment-guide.md | tail -60; grep -n "^#* *3\.[12]" docs/en/deployment/distributed-deployment-guide.md; cat apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/UserInfoControllerTest.java | sed -n 17,200p
~~~

**Result 3**

~~~
exit code 0, 0.3s
docs/en/deployment:
deployment-architecture.md
distributed-deployment-guide.md
quick-start-docker.md
quick-start.md

docs/zh/deployment:
deployment-architecture.md
distributed-deployment-guide.md
quick-start-docker.md
quick-start.md
./apollo-adminservice/src/test/resources/filter/test-access-control-disabled.sql:18:	('admin-service.access.tokens', 'default', 'someToken,anotherToken'),
./apollo-adminservice/src/test/resources/filter/test-access-control-enabled.sql:18:	('admin-service.access.tokens', 'default', 'someToken,anotherToken'),
./apollo-biz/src/main/java/com/ctrip/framework/apollo/biz/config/BizConfig.java:208:    return getValue("admin-service.access.tokens");
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java:84:    final String key = "apollo.portal.meta.servers";
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java:266:    return getValue("admin-service.access.tokens");
./apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java:274:    return getBooleanProperty("searchByItem.switch", true);
./docs/zh/deployment/distributed-deployment-guide.md:376:> 对于1.6.0及以上版本，可以通过ApolloPortalDB.ServerConfig中的配置项来配置Meta Service地址，详见[apollo.portal.meta.servers - 各环境Meta Service列表](#_312-apolloportalmetas
./docs/zh/deployment/distributed-deployment-guide.md:659:* DEV_META/PRO_META(可选): 配置对应环境的Meta Service地址，以${ENV}_META命名，需要注意的是如果配置了ApolloPortalDB中的[apollo.portal.meta.servers](#_312-apolloportalmetaserve
./docs/zh/deployment/distributed-deployment-guide.md:1145:### 3.1.2 apollo.portal.meta.servers - 各环境Meta Service列表
./docs/zh/deployment/distributed-deployment-guide.md:1220:### 3.1.12 admin-service.access.tokens - 设置apollo-portal访问各环境apollo-adminservice所需的access token
./docs/zh/deployment/distributed-deployment-guide.md:1222:### 3.1.13 searchByItem.switch - 控制台搜索框是否支持按配置项搜索
./docs/zh/deployment/distributed-deployment-guide.md:1316:### 3.2.7 admin-service.access.tokens - 配置允许访问apollo-adminservice的access token列表
./docs/zh/deployment/distributed-deployment-guide.md:1324:admin-service.access.tokens=[redacted]
./docs/zh/deployment/distributed-deployment-guide.md:1325:admin-service.access.tokens=[redacted]
./scripts/docker-quick-start/sql/apolloportaldb.sql:333:    ('apollo.portal.meta.servers', '{}', '各环境Meta Service列表');
./scripts/sql/apolloportaldb.sql:333:    ('apollo.portal.meta.servers', '{}', '各环境Meta Service列表');
1253-1. 在FAT环境的ApolloConfigDB.ServerConfig表中设置eureka.service.url为：
1254-```
1255-http://1.1.1.1:8080/eureka/,http://2.2.2.2:8080/eureka/
1256-```
1257-
1258-2. 在UAT环境的ApolloConfigDB.ServerConfig表中设置eureka.service.url为：
--
1280:### 3.2.2 namespace.lock.switch - 一次发布只能有一个人修改开关，用于发布审核
1281-
1282-这是一个功能开关，如果配置为true的话，那么一次配置发布只能是一个人修改，另一个发布。
1283-
1284-> 生产环境建议开启此选项
1285-
1286:### 3.2.3 config-service.cache.enabled - 是否开启配置缓存
1287-
1288-这是一个功能开关，如果配置为true的话，config service会缓存加载过的配置信息，从而加快后续配置获取性能。
1289-
1290-默认为false，开启前请先评估总配置大小并调整config service内存配置。
1291-
1292-> 开启缓存后必须确保应用中配置的app.id大小写正确，否则将获取不到正确的配置
1293-
1294:### 3.2.4 item.key.length.limit - 配置项 key 最大长度限制
1295-
1296-默认配置是128。
1297-
1298:### 3.2.5 item.value.length.limit - 配置项 value 最大长度限制
1299-
1300-默认配置是20000。
1301-
1302-#### 3.2.5.1 namespace.value.length.limit.override - namespace 的配置项 value 最大长度限制
1303-
1304-此配置用来覆盖 `item.value.length.limit` 的配置，做到细粒度控制 namespace 的 value 最大长度限制，配置的值是一个 json 格式，json 的 key 为 namespace 在数据库中的 id 值，格式如下：
1305-```
1306-namespace.value.length.limit.override = {1:200,3:20}
1307-```
1308-以上配置指定了 ApolloConfigDB.Namespace 表中 id=1 的 namespace 的 value 最大长度限制为 200，id=3 的 namespace 的 value 最大长度限制为 20
1309-
1310:### 3.2.6 admin-service.access.control.enabled - 配置apollo-adminservice是否开启访问控制
1311-
1312-> 适用于1.7.1及以上版本
1313-
1314-默认为false，如果配置为true，那么apollo-portal就需要[正确配置](#_3112-admin-serviceaccesstokens-设置apollo-portal访问各环境apollo-adminservice所需的access-token)访问该环境的access token，否则访问会被拒绝
1315-
1316:### 3.2.7 admin-service.access.tokens - 配置允许访问apollo-adminservice的access token列表
1317-
1318-> 适用于1.7.1及以上版本
1319-
1320-如果该配置项为空，那么访问控制不会生效。如果允许多个token，token 之间以英文逗号分隔
1321-
1322-样例：
1323-```properties
1324-admin-service.access.tokens=[redacted]
1325-admin-service.access.tokens=[redacted]
1326-```
1327-
1328:### 3.2.8 apollo.access-key.auth-time-diff-tolerance - 配置服务端AccessKey校验容忍的时间偏差
1329-
1330-> 适用于2.0.0及以上版本
1331-
1332-默认值为60，单位为秒。由于密钥认证时需要校验时间，客户端与服务端的时间可能存在时间偏差，如果偏差太大会导致认证失败，此配置可以配置容忍的时间偏差大小，默认为60秒。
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

}
~~~

#### 4. bash

~~~
cd /testbed; grep -rln "PortalConfig" --include=*.java apollo-portal/src/test; ls apollo-common/src/test/java/com/ctrip/framework/apollo/common/config 2>&1; git log --stat -3 -- apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java | cat; git log --oneline --stat -S"LIST_OF_CODE_FRAGMENT" | cat; grep -n "serPasswordChecker" -B3 -A8 apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/controller/UserInfoController.java; ls apollo-portal/src/test/resources; cat apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java
~~~

**Result 4**

~~~
exit code 0, 1.1s
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/AppControllerTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service/ConsumerServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/defaultImpl/RoleInitializationServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/environment/PortalMetaDomainServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/environment/DatabasePortalMetaServerProviderTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/RetryableRestTemplateTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/SearchControllerTest.java
ls: cannot access 'apollo-common/src/test/java/com/ctrip/framework/apollo/common/config': No such file or directory
commit d15331b25242c5a5d80118b139e7a27bb95076bb
Author: [author removed]
Date:   Tue Jan 11 09:41:10 2022 +0800

    Change Copy Right year to 2022 (#4202)

    * Change Copy Right year to 2022

    * Change Copy Right year to 2022

 .../ctrip/framework/apollo/portal/component/config/PortalConfig.java    | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

commit 2fb347993586c41b925edca37c4c91e3dd054ff0
Author: [author removed]
Date:   Sat Sep 18 08:31:41 2021 +0800

    support search by item (#3977)

 .../ctrip/framework/apollo/portal/component/config/PortalConfig.java   | 3 +++
 1 file changed, 3 insertions(+)

commit 9f072d823a1eb18fb9105f182622dfa490a9991b
Author: [author removed]
Date:   Sun Aug 29 19:10:55 2021 +0800

    remove ctrip profile (#3920)

    * update org content.

    * Update CHANGES.md

    * fix code style.

    * fix code style.

    * fix code style.

 .../portal/component/config/PortalConfig.java      | 77 ++--------------------
 1 file changed, 7 insertions(+), 70 deletions(-)
4a28fbd5 Implement password policies to avoid weak passwords (#4008)
 .../util/checker/AuthUserPasswordChecker.java      | 68 ++++++++++++++++++++++
 1 file changed, 68 insertions(+)
24-import com.ctrip.framework.apollo.portal.spi.UserInfoHolder;
25-import com.ctrip.framework.apollo.portal.spi.UserService;
26-import com.ctrip.framework.apollo.portal.spi.springsecurity.SpringSecurityUserService;
27:import com.ctrip.framework.apollo.portal.util.checker.AuthUserPasswordChecker;
28-import com.ctrip.framework.apollo.portal.util.checker.CheckResult;
29-import java.io.IOException;
30-import java.util.List;
31-import javax.servlet.http.HttpServletRequest;
32-import javax.servlet.http.HttpServletResponse;
33-import org.springframework.security.access.prepost.PreAuthorize;
34-import org.springframework.web.bind.annotation.GetMapping;
35-import org.springframework.web.bind.annotation.PathVariable;
--
44-  private final UserInfoHolder userInfoHolder;
45-  private final LogoutHandler logoutHandler;
46-  private final UserService userService;
47:  private final AuthUserPasswordChecker passwordChecker;
48-
49-  public UserInfoController(
50-      final UserInfoHolder userInfoHolder,
51-      final LogoutHandler logoutHandler,
52-      final UserService userService,
53:      final AuthUserPasswordChecker passwordChecker) {
54-    this.userInfoHolder = userInfoHolder;
55-    this.logoutHandler = logoutHandler;
56-    this.userService = userService;
57-    this.passwordChecker = passwordChecker;
58-  }
59-
60-  @PreAuthorize(value = "@permissionValidator.isSuperAdmin()")
61-  @PostMapping("/users")
application.properties
application.yml
logback-test.xml
sql
yaml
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
package com.ctrip.framework.apollo.portal.config;


import com.ctrip.framework.apollo.portal.AbstractUnitTest;
import com.ctrip.framework.apollo.portal.component.config.PortalConfig;

import org.junit.Assert;
import org.junit.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.springframework.core.env.ConfigurableEnvironment;

import static org.mockito.Mockito.when;

public class ConfigTest extends AbstractUnitTest{

  @Mock
  private ConfigurableEnvironment environment;
  @InjectMocks
  private PortalConfig config;


  @Test
  public void testGetNotExistValue() {
    String testKey = "key";
    String testDefaultValue = "value";

    when(environment.getProperty(testKey, testDefaultValue)).thenReturn(testDefaultValue);

    Assert.assertEquals(testDefaultValue, config.getValue(testKey, testDefaultValue));
  }

  @Test
  public void testGetArrayProperty() {
    String testKey = "key";
    String testValue = "a,b,c";

    when(environment.getProperty(testKey)).thenReturn(testValue);

    String[] result = config.getArrayProperty(testKey, null);

    Assert.assertEquals(3, result.length);
    Assert.assertEquals("a", result[0]);
    Assert.assertEquals("b", result[1]);
    Assert.assertEquals("c", result[2]);
  }

  @Test
  public void testGetBooleanProperty() {
    String testKey = "key";
    String testValue = "true";

    when(environment.getProperty(testKey)).thenReturn(testValue);

    boolean result = config.getBooleanProperty(testKey, false);

    Assert.assertTrue(result);
  }

  @Test
  public void testGetIntProperty() {
    String testKey = "key";
    String testValue = "1024";

    when(environment.getProperty(testKey)).thenReturn(testValue);

    int result = config.getIntProperty(testKey, 0);

    Assert.assertEquals(1024, result);

  }


}

~~~

#### 5. bash

~~~
cd /testbed; sed -n 1125,1145p docs/zh/deployment/distributed-deployment-guide.md; sed -n 1205,1236p docs/zh/deployment/distributed-deployment-guide.md; wc docs/en/deployment/distributed-deployment-guide.md; head -20 docs/en/deployment/distributed-deployment-guide.md; grep -rln "4008\|1q2w\|弱密码\|密码" docs | head; ls apollo-portal/src/test/java/com/ctrip/framework/apollo/portal; tail -c 700 CHANGES.md
~~~

**Result 5**

~~~
exit code 0, 0.3s
## 3.1 调整ApolloPortalDB配置
配置项统一存储在ApolloPortalDB.ServerConfig表中，也可以通过`管理员工具 - 系统参数`页面进行配置，无特殊说明则修改完一分钟实时生效。

### 3.1.1 apollo.portal.envs - 可支持的环境列表

默认值是dev，如果portal需要管理多个环境的话，以逗号分隔即可（大小写不敏感），如：
```
DEV,FAT,UAT,PRO
```

修改完需要重启生效。

>注1：一套Portal可以管理多个环境，但是每个环境都需要独立部署一套Config Service、Admin Service和ApolloConfigDB，具体请参考：[2.1.2 创建ApolloConfigDB](#_212-创建apolloconfigdb)，[3.2 调整ApolloConfigDB配置](zh/deployment/distributed-deployment-guide?id=_32-调整apolloconfigdb配置)，[2.2.1.1.2 配置数据库连接信息](#_22112-配置数据库连接信息)，另外如果是为已经运行了一段时间的Apollo配置中心增加环境，别忘了参考[2.1.2.4 从别的环境导入ApolloConfigDB的项目数据](#_2124-从别的环境导入apolloconfigdb的项目数据)对新的环境做初始化。

>注2：只在数据库添加环境是不起作用的，还需要为apollo-portal添加新增环境对应的meta server地址，具体参考：[2.2.1.1.2.4 配置apollo-portal的meta service信息](#_221124-配置apollo-portal的meta-service信息)。apollo-client在新的环境下使用时也需要做好相应的配置，具体参考：[1.2.2 Apollo Meta Server](zh/usage/java-sdk-user-guide#_122-apollo-meta-server)。

>注3：如果希望添加自定义的环境名称，具体步骤可以参考[Portal如何增加环境](zh/faq/common-issues-in-deployment-and-development-phase?id=_4-portal如何增加环境？)。

>注4：1.1.0版本增加了系统信息页面（`管理员工具` -> `系统信息`），可以通过该页面检查配置是否正确

### 3.1.2 apollo.portal.meta.servers - 各环境Meta Service列表

> 适用于1.5.0及以上版本

默认为false，所有用户都可以创建项目

如果设置为true，那么只有超级管理员和拥有创建项目权限的帐号可以创建项目，超级管理员可以通过`管理员工具 - 系统权限管理`给用户分配创建项目权限

### 3.1.11 role.manage-app-master.enabled - 是否开启项目管理员分配权限控制

> 适用于1.5.0及以上版本

默认为false，所有项目的管理员可以为项目添加/删除管理员

如果设置为true，那么只有超级管理员和拥有项目管理员分配权限的帐号可以为特定项目添加/删除管理员，超级管理员可以通过`管理员工具 - 系统权限管理`给用户分配特定项目的管理员分配权限

### 3.1.12 admin-service.access.tokens - 设置apollo-portal访问各环境apollo-adminservice所需的access token

### 3.1.13 searchByItem.switch - 控制台搜索框是否支持按配置项搜索

默认为 true，可以方便的按配置项快速搜索配置

如果设置为 false，则关闭此功能

> 适用于1.7.1及以上版本

如果对应环境的apollo-adminservice开启了[访问控制](#_326-admin-serviceaccesscontrolenabled-配置apollo-adminservice是否开启访问控制)，那么需要在此配置apollo-portal访问该环境apollo-adminservice所需的access token，否则会访问失败

格式为json，如下所示：

```json
{
    "dev" : "098f6bcd4621d373cade4e832627b4f6",
1 1 5 docs/en/deployment/distributed-deployment-guide.md
TODO
docs/zh/README.md
docs/zh/deployment/distributed-deployment-guide.md
docs/zh/deployment/quick-start-docker.md
docs/zh/deployment/quick-start.md
docs/zh/design/apollo-introduction.md
docs/zh/usage/apollo-user-guide.md
docs/zh/development/apollo-development-guide.md
docs/zh/development/portal-how-to-enable-email-service.md
docs/zh/development/portal-how-to-implement-user-login-function.md
AbstractIntegrationTest.java
AbstractUnitTest.java
RetryableRestTemplateTest.java
ServiceExceptionTest.java
component
config
controller
environment
service
spi
util
 display issue when it's longer than 16](https://github.com/apolloconfig/apollo/pull/4183)
* [Bump client springboot version](https://github.com/apolloconfig/apollo/pull/4189)
* [The release history of namespaces that are not properties will also show comments and release times](https://github.com/apolloconfig/apollo/pull/4198)
* [Add unit tests for Utils](https://github.com/apolloconfig/apollo/pull/4193)
* [Change Copy Right year to 2022](https://github.com/apolloconfig/apollo/pull/4202)
* [Allow disable apollo client cache](https://github.com/apolloconfig/apollo/pull/4199)

------------------
All issues and pull requests are [here](https://github.com/ctripcorp/apollo/milestone/8?closed=1)

~~~

#### 6. bash

~~~
cd /testbed; f=apollo-portal/src/test/java/com/ctrip/framework/apollo/portal; sed -n 17,80p $f/AbstractIntegrationTest.java $f/AbstractUnitTest.java; ls $f/controller $f/service; grep -rl "extends AbstractIntegrationTest" apollo-portal/src/test
~~~

**Result 6**

~~~
exit code 0, 0.3s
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
package com.ctrip.framework.apollo.portal;

import org.junit.runner.RunWith;
import org.mockito.junit.MockitoJUnitRunner;

@RunWith(MockitoJUnitRunner.Silent.class)
public abstract class AbstractUnitTest {

}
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
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/v1/controller/AppControllerIntegrationTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service/ConsumerRolePermissionServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/openapi/service/ConsumerServiceIntegrationTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/spi/defaultImpl/RolePermissionServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/AppNamespaceServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/service/FavoriteServiceTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/CommitControllerTest.java
apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/controller/ServerConfigControllerTest.java

~~~

**Assistant**

~~~
Tests first: config parsing in `ConfigTest`, checker behaviour in `AuthUserPasswordCheckerTest`.
~~~

#### 7. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java",
 "old": "    Assert.assertEquals(1024, result);\n\n  }\n\n",
 "new": "    Assert.assertEquals(1024, result);\n\n  }\n\n  @Test\n  public void testGetUserPasswordNotAllowListDefault() {\n    for (String notConfigured : new String[]{null, \"\", \"  \", \",\", \" , \"}) {\n      when(environment.getProperty(NOT_ALLOW_LIST_KEY)).thenReturn(notConfigured);\n\n      List<String> result = config.getUserPasswordNotAllowList();\n\n      Assert.assertEquals(50, result.size());\n      Assert.assertTrue(result.containsAll(Arrays.asList(\"111\", \"001122\", \"0123\", \"1q2w\", \"zxcv\")));\n    }\n  }\n\n  @Test\n  public void testGetUserPasswordNotAllowListCustomized() {\n    when(environment.getProperty(NOT_ALLOW_LIST_KEY)).thenReturn(\"apollo, 1111 ,,Company,\");\n\n    Assert.assertEquals(Arrays.asList(\"apollo\", \"1111\", \"Company\"),\n        config.getUserPasswordNotAllowList());\n  }\n\n  @Test\n  public void testGetUserPasswordNotAllowListChangedAtRuntime() {\n    when(environment.getProperty(NOT_ALLOW_LIST_KEY)).thenReturn(\"apollo\");\n    Assert.assertEquals(Arrays.asList(\"apollo\"), config.getUserPasswordNotAllowList());\n\n    when(environment.getProperty(NOT_ALLOW_LIST_KEY)).thenReturn(\"company\");\n    Assert.assertEquals(Arrays.asList(\"company\"), config.getUserPasswordNotAllowList());\n  }\n"
}
~~~

**Result 7**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java",
 "old": "public class ConfigTest extends AbstractUnitTest{\n",
 "new": "public class ConfigTest extends AbstractUnitTest{\n\n  private static final String NOT_ALLOW_LIST_KEY = \"apollo.portal.auth.user-password-not-allow-list\";\n"
}
~~~

**Result 8**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java",
 "old": "import org.junit.Assert;",
 "new": "import java.util.Arrays;\nimport java.util.List;\nimport org.junit.Assert;"
}
~~~

**Result 9**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java",
 "old": "    CheckResult res = checker.checkWeakPassword(\"1s39gvisk\");\n    Assert.assertTrue(res.isSuccess());\n  }\n",
 "new": "    CheckResult res = checker.checkWeakPassword(\"1s39gvisk\");\n    Assert.assertTrue(res.isSuccess());\n  }\n\n  @Test\n  public void testCustomizedNotAllowList() {\n    PortalConfig portalConfig = Mockito.mock(PortalConfig.class);\n    checker = new AuthUserPasswordChecker(portalConfig);\n\n    Mockito.when(portalConfig.getUserPasswordNotAllowList())\n        .thenReturn(Arrays.asList(\"Apollo\", \"company\"));\n    Assert.assertFalse(checker.checkWeakPassword(\"apollo829\").isSuccess());\n    Assert.assertFalse(checker.checkWeakPassword(\"829APOLLO\").isSuccess());\n    Assert.assertFalse(checker.checkWeakPassword(\"myCompany7\").isSuccess());\n    // the customized list replaces the default one\n    Assert.assertTrue(checker.checkWeakPassword(\"a1234567\").isSuccess());\n\n    // changes take effect without recreating the checker\n    Mockito.when(portalConfig.getUserPasswordNotAllowList())\n        .thenReturn(Arrays.asList(\"1234\"));\n    Assert.assertTrue(checker.checkWeakPassword(\"apollo829\").isSuccess());\n    Assert.assertFalse(checker.checkWeakPassword(\"a1234567\").isSuccess());\n  }\n"
}
~~~

**Result 10**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java",
 "old": "import com.ctrip.framework.apollo.portal.util.checker.AuthUserPasswordChecker;",
 "new": "import com.ctrip.framework.apollo.portal.component.config.PortalConfig;\nimport com.ctrip.framework.apollo.portal.util.checker.AuthUserPasswordChecker;"
}
~~~

**Result 11**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java",
 "old": "import org.junit.Test;\n",
 "new": "import org.junit.Test;\nimport org.mockito.Mockito;\n"
}
~~~

**Result 12**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl apollo-portal -am test -DfailIfNoTests=false -Dtest='ConfigTest,AuthUserPasswordCheckerTest' 2>&1 | tail -30",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 29.4s
[ERROR]   found: com.ctrip.framework.apollo.portal.component.config.PortalConfig
[ERROR]   reason: actual and formal argument lists differ in length
[ERROR] /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java:[91,30] cannot find symbol
[ERROR]   symbol:   method getUserPasswordNotAllowList()
[ERROR]   location: variable portalConfig of type com.ctrip.framework.apollo.portal.component.config.PortalConfig
[ERROR] /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java:[100,30] cannot find symbol
[ERROR]   symbol:   method getUserPasswordNotAllowList()
[ERROR]   location: variable portalConfig of type com.ctrip.framework.apollo.portal.component.config.PortalConfig
[ERROR] /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java:[98,35] cannot find symbol
[ERROR]   symbol:   method getUserPasswordNotAllowList()
[ERROR]   location: variable config of type com.ctrip.framework.apollo.portal.component.config.PortalConfig
[ERROR] /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java:[110,15] cannot find symbol
[ERROR]   symbol:   method getUserPasswordNotAllowList()
[ERROR]   location: variable config of type com.ctrip.framework.apollo.portal.component.config.PortalConfig
[ERROR] /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java:[116,56] cannot find symbol
[ERROR]   symbol:   method getUserPasswordNotAllowList()
[ERROR]   location: variable config of type com.ctrip.framework.apollo.portal.component.config.PortalConfig
[ERROR] /testbed/apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java:[119,57] cannot find symbol
[ERROR]   symbol:   method getUserPasswordNotAllowList()
[ERROR]   location: variable config of type com.ctrip.framework.apollo.portal.component.config.PortalConfig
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

~~~

**Assistant**

~~~
The tests fail to compile only because the feature doesn't exist yet. The hardcoded list has 52 entries, so the 50 in my test is a miscount and I'll fix it. Now the source.
~~~

#### 14. edit

~~~
{
 "path": "apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java",
 "old": "assertEquals(50, ",
 "new": "assertEquals(52, "
}
~~~

**Result 14**

~~~
Edited apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java",
 "old": "  private static final Type META_SERVERS = new TypeToken<Map<String, String>>(){}.getType();\n",
 "new": "  private static final Type META_SERVERS = new TypeToken<Map<String, String>>(){}.getType();\n\n  /**\n   * fragments not allowed in user passwords when no list is configured\n   */\n  public static final List<String> DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST =\n      Collections.unmodifiableList(Arrays.asList(\n          \"111\", \"222\", \"333\", \"444\", \"555\", \"666\", \"777\", \"888\", \"999\", \"000\",\n          \"001122\", \"112233\", \"223344\", \"334455\", \"445566\", \"556677\", \"667788\", \"778899\", \"889900\",\n          \"009988\", \"998877\", \"887766\", \"776655\", \"665544\", \"554433\", \"443322\", \"332211\", \"221100\",\n          \"0123\", \"1234\", \"2345\", \"3456\", \"4567\", \"5678\", \"6789\", \"7890\",\n          \"0987\", \"9876\", \"8765\", \"7654\", \"6543\", \"5432\", \"4321\", \"3210\",\n          \"1q2w\", \"2w3e\", \"3e4r\", \"5t6y\", \"abcd\", \"qwer\", \"asdf\", \"zxcv\"\n      ));\n"
}
~~~

**Result 15**

~~~
Edited apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java",
 "old": "    return getBooleanProperty(\"searchByItem.switch\", true);\n  }\n",
 "new": "    return getBooleanProperty(\"searchByItem.switch\", true);\n  }\n\n  /**\n   * @return the fragments not allowed in user passwords, the default ones if none is configured\n   */\n  public List<String> getUserPasswordNotAllowList() {\n    String notAllowList = getValue(\"apollo.portal.auth.user-password-not-allow-list\");\n    if (Strings.isNullOrEmpty(notAllowList)) {\n      return DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST;\n    }\n    // blank fragments must be omitted, otherwise every password would be rejected\n    List<String> fragments = splitter.splitToList(notAllowList);\n    return fragments.isEmpty() ? DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST : fragments;\n  }\n"
}
~~~

**Result 16**

~~~
Edited apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java",
 "old": "import java.util.Collections;",
 "new": "import java.util.Arrays;\nimport java.util.Collections;"
}
~~~

**Result 17**

~~~
Edited apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java",
 "old": "  private static final List<String> LIST_OF_CODE_FRAGMENT = Arrays.asList(\n      \"111\", \"222\", \"333\", \"444\", \"555\", \"666\", \"777\", \"888\", \"999\", \"000\",\n      \"001122\", \"112233\", \"223344\", \"334455\", \"445566\", \"556677\", \"667788\", \"778899\", \"889900\",\n      \"009988\", \"998877\", \"887766\", \"776655\", \"665544\", \"554433\", \"443322\", \"332211\", \"221100\",\n      \"0123\", \"1234\", \"2345\", \"3456\", \"4567\", \"5678\", \"6789\", \"7890\",\n      \"0987\", \"9876\", \"8765\", \"7654\", \"6543\", \"5432\", \"4321\", \"3210\",\n      \"1q2w\", \"2w3e\", \"3e4r\", \"5t6y\", \"abcd\", \"qwer\", \"asdf\", \"zxcv\"\n  );\n",
 "new": "  /**\n   * Evaluated on every check, so that configuration changes take effect at runtime.\n   */\n  private final Supplier<List<String>> notAllowList;\n\n  /**\n   * Uses the default not allow list.\n   */\n  public AuthUserPasswordChecker() {\n    this.notAllowList = () -> PortalConfig.DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST;\n  }\n\n  @Autowired\n  public AuthUserPasswordChecker(final PortalConfig portalConfig) {\n    this.notAllowList = portalConfig::getUserPasswordNotAllowList;\n  }\n"
}
~~~

**Result 18**

~~~
Edited apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java",
 "old": "    for (String s : LIST_OF_CODE_FRAGMENT) {\n      if (password.toLowerCase().contains(s)) {",
 "new": "    String lowerCasePassword = password.toLowerCase();\n    for (String s : notAllowList.get()) {\n      if (lowerCasePassword.contains(s.toLowerCase())) {"
}
~~~

**Result 19**

~~~
Edited apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java",
 "old": "import com.google.common.base.Strings;\nimport java.util.Arrays;\nimport java.util.List;\nimport java.util.regex.Pattern;\n",
 "new": "import com.ctrip.framework.apollo.portal.component.config.PortalConfig;\nimport com.google.common.base.Strings;\nimport java.util.List;\nimport java.util.function.Supplier;\nimport java.util.regex.Pattern;\nimport org.springframework.beans.factory.annotation.Autowired;\n"
}
~~~

**Result 20**

~~~
Edited apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; sed -n 1232,1248p docs/zh/deployment/distributed-deployment-guide.md; grep -n \"Allow disable apollo\" CHANGES.md; mvn -o -q -pl apollo-portal -am test -DfailIfNoTests=false -Dtest='com.ctrip.framework.apollo.portal.**,com.ctrip.framework.apollo.openapi.**' 2>&1 | grep -E \"Tests run|ERROR|FAIL|BUILD\" | tail -30; grep -ho 'testsuite .*' apollo-portal/target/surefire-reports/*.xml | grep -o ' tests=\"[0-9]*\"\\| name=\"[^\"]*\"\\| failures=\"[0-9]*\"\\| errors=\"[0-9]*\"' | paste - - - - ; git status --short",
 "timeout_s": 1500
}
~~~

**Result 21**

~~~
exit code 0, 207.4s
格式为json，如下所示：

```json
{
    "dev" : "098f6bcd4621d373cade4e832627b4f6",
    "pro" : "ad0234829205b9033196ba818f7a872b"
}
```

## 3.2 调整ApolloConfigDB配置
配置项统一存储在ApolloConfigDB.ServerConfig表中，需要注意每个环境的ApolloConfigDB.ServerConfig都需要单独配置，修改完一分钟实时生效。

### 3.2.1 eureka.service.url - Eureka服务Url

> 不适用于基于Kubernetes原生服务发现场景

不管是apollo-configservice还是apollo-adminservice都需要向eureka服务注册，所以需要配置eureka服务地址。
38:* [Allow disable apollo client cache](https://github.com/apolloconfig/apollo/pull/4199)
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - find.size: size should be positive number
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.827 sec - in com.ctrip.framework.apollo.portal.controller.CommitControllerTest
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env is down. env: LOCAL, failed times: 6, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed for 1 times which less than down threshold. down threshold:2, env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env is down. env: LOCAL, failed times: 5, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - ServerConfig.Key cannot be blank
[ERROR] com.ctrip.framework.apollo.common.controller.GlobalDefaultExceptionHandler - ServerConfig.Value cannot be blank
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 9.139 sec - in com.ctrip.framework.apollo.portal.controller.ServerConfigControllerTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 sec - in com.ctrip.framework.apollo.portal.util.AuthUserPasswordCheckerTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 sec - in com.ctrip.framework.apollo.portal.util.KeyValueUtilsTest
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 sec - in com.ctrip.framework.apollo.portal.util.ConfigFileUtilsTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec - in com.ctrip.framework.apollo.portal.util.RoleUtilsTest
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator - Get admin server address from meta server failed. env: LOCAL, meta server address:http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env health check failed, maybe because of meta server down or configure wrong meta server address. env: LOCAL, meta server address: http://localhost:8080
[ERROR] com.ctrip.framework.apollo.portal.component.PortalSettings - Env is down. env: LOCAL, failed times: 10, meta server address: http://localhost:8080
Tests run: 167, Failures: 0, Errors: 0, Skipped: 1
 name="com.ctrip.framework.apollo.openapi.filter.ConsumerAuthenticationFilterTest"	 tests="2"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.service.ConsumerRolePermissionServiceTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.service.ConsumerServiceIntegrationTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.service.ConsumerServiceTest"	 tests="9"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.util.ConsumerAuditUtilTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.util.ConsumerAuthUtilTest"	 tests="5"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.v1.controller.AppControllerIntegrationTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.v1.controller.AppControllerTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.v1.controller.NamespaceControllerTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.openapi.v1.controller.NamespaceControllerWithAuthorizationTest"	 tests="4"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.RetryableRestTemplateTest"	 tests="14"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.ServiceExceptionTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.component.txtresolver.FileTextResolverTest"	 tests="2"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.component.txtresolver.PropertyResolverTest"	 tests="12"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.config.ConfigTest"	 tests="7"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.controller.CommitControllerTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.controller.ItemControllerTest"	 tests="3"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.controller.SearchControllerTest"	 tests="4"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.controller.ServerConfigControllerTest"	 tests="2"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.controller.UserInfoControllerTest"	 tests="2"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.environment.DatabasePortalMetaServerProviderTest"	 tests="2"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.environment.DefaultPortalMetaServerProviderTest"	 tests="2"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.environment.EnvTest"	 tests="18"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.environment.PortalMetaDomainServiceTest"	 tests="3"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.service.AppNamespaceServiceTest"	 tests="14"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.service.ConfigServiceTest"	 tests="3"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.service.ConfigsExportServiceTest"	 tests="1"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.service.FavoriteServiceTest"	 tests="10"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.service.NamespaceServiceTest"	 tests="6"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.spi.defaultImpl.RoleInitializationServiceTest"	 tests="5"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.spi.defaultImpl.RolePermissionServiceTest"	 tests="13"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.util.AuthUserPasswordCheckerTest"	 tests="3"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.util.ConfigFileUtilsTest"	 tests="9"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.util.KeyValueUtilsTest"	 tests="2"	 errors="0"	 failures="0"
 name="com.ctrip.framework.apollo.portal.util.RoleUtilsTest"	 tests="2"	 errors="0"	 failures="0"
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java
 M apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java
 M apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/config/ConfigTest.java
 M apollo-portal/src/test/java/com/ctrip/framework/apollo/portal/util/AuthUserPasswordCheckerTest.java

~~~

**Assistant**

~~~
All green, including the Spring context tests that wire the new constructor. Last, the docs and changelog.
~~~

#### 22. edit

~~~
{
 "path": "docs/zh/deployment/distributed-deployment-guide.md",
 "old": "## 3.2 调整ApolloConfigDB配置\n",
 "new": "### 3.1.14 apollo.portal.auth.user-password-not-allow-list - 用户密码中不允许包含的片段列表\n\n> 适用于2.0.0及以上版本\n\n创建或修改用户时，如果密码包含列表中的任意一个片段（大小写不敏感），则会被认为是弱密码而拒绝\n\n多个片段以英文逗号分隔，如：\n```\n111,1234,abcd,qwer,apollo\n```\n\n如果没有配置或者配置为空，则使用内置的默认列表。注意配置后会替换（而不是追加到）默认列表，如需保留默认的片段，请一并填写：\n```\n111,222,333,444,555,666,777,888,999,000,001122,112233,223344,334455,445566,556677,667788,778899,889900,009988,998877,887766,776655,665544,554433,443322,332211,221100,0123,1234,2345,3456,4567,5678,6789,7890,0987,9876,8765,7654,6543,5432,4321,3210,1q2w,2w3e,3e4r,5t6y,abcd,qwer,asdf,zxcv\n```\n\n## 3.2 调整ApolloConfigDB配置\n"
}
~~~

**Result 22**

~~~
Edited docs/zh/deployment/distributed-deployment-guide.md (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "CHANGES.md",
 "old": "* [Allow disable apollo client cache](https://github.com/apolloconfig/apollo/pull/4199)\n",
 "new": "* [Allow disable apollo client cache](https://github.com/apolloconfig/apollo/pull/4199)\n* Make the list of fragments not allowed in user passwords configurable\n"
}
~~~

#### 24. bash

~~~
cd /testbed; git diff -- CHANGES.md docs apollo-portal/src/main
~~~

**Result 23**

~~~
Edited CHANGES.md (1 replacement(s)).
~~~

**Result 24**

~~~
exit code 0, 0.7s
diff --git a/CHANGES.md b/CHANGES.md
index 30573633..585ba571 100644
--- a/CHANGES.md
+++ b/CHANGES.md
@@ -36,6 +36,7 @@ Apollo 2.0.0
 * [Add unit tests for Utils](https://github.com/apolloconfig/apollo/pull/4193)
 * [Change Copy Right year to 2022](https://github.com/apolloconfig/apollo/pull/4202)
 * [Allow disable apollo client cache](https://github.com/apolloconfig/apollo/pull/4199)
+* Make the list of fragments not allowed in user passwords configurable

 ------------------
 All issues and pull requests are [here](https://github.com/ctripcorp/apollo/milestone/8?closed=1)
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java
index 8ae2a4ac..fba4886a 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/component/config/PortalConfig.java
@@ -29,6 +29,7 @@ import com.google.common.collect.Sets;
 import com.google.gson.Gson;
 import com.google.gson.reflect.TypeToken;
 import java.lang.reflect.Type;
+import java.util.Arrays;
 import java.util.Collections;
 import java.util.List;
 import java.util.Map;
@@ -52,6 +53,19 @@ public class PortalConfig extends RefreshableConfig {
    */
   private static final Type META_SERVERS = new TypeToken<Map<String, String>>(){}.getType();

+  /**
+   * fragments not allowed in user passwords when no list is configured
+   */
+  public static final List<String> DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST =
+      Collections.unmodifiableList(Arrays.asList(
+          "111", "222", "333", "444", "555", "666", "777", "888", "999", "000",
+          "001122", "112233", "223344", "334455", "445566", "556677", "667788", "778899", "889900",
+          "009988", "998877", "887766", "776655", "665544", "554433", "443322", "332211", "221100",
+          "0123", "1234", "2345", "3456", "4567", "5678", "6789", "7890",
+          "0987", "9876", "8765", "7654", "6543", "5432", "4321", "3210",
+          "1q2w", "2w3e", "3e4r", "5t6y", "abcd", "qwer", "asdf", "zxcv"
+      ));
+
   private final PortalDBPropertySource portalDBPropertySource;

   public PortalConfig(final PortalDBPropertySource portalDBPropertySource) {
@@ -273,4 +287,17 @@ public class PortalConfig extends RefreshableConfig {
   public boolean supportSearchByItem() {
     return getBooleanProperty("searchByItem.switch", true);
   }
+
+  /**
+   * @return the fragments not allowed in user passwords, the default ones if none is configured
+   */
+  public List<String> getUserPasswordNotAllowList() {
+    String notAllowList = getValue("apollo.portal.auth.user-password-not-allow-list");
+    if (Strings.isNullOrEmpty(notAllowList)) {
+      return DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST;
+    }
+    // blank fragments must be omitted, otherwise every password would be rejected
+    List<String> fragments = splitter.splitToList(notAllowList);
+    return fragments.isEmpty() ? DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST : fragments;
+  }
 }
diff --git a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java
index a5199706..b8c135f8 100644
--- a/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java
+++ b/apollo-portal/src/main/java/com/ctrip/framework/apollo/portal/util/checker/AuthUserPasswordChecker.java
@@ -16,10 +16,12 @@
  */
 package com.ctrip.framework.apollo.portal.util.checker;

+import com.ctrip.framework.apollo.portal.component.config.PortalConfig;
 import com.google.common.base.Strings;
-import java.util.Arrays;
 import java.util.List;
+import java.util.function.Supplier;
 import java.util.regex.Pattern;
+import org.springframework.beans.factory.annotation.Autowired;
 import org.springframework.stereotype.Component;

 @Component
@@ -28,14 +30,22 @@ public class AuthUserPasswordChecker implements UserPasswordChecker {
   private static final Pattern PWD_PATTERN = Pattern
       .compile("^(?=.*[0-9].*)(?=.*[a-zA-Z].*).{8,20}$");

-  private static final List<String> LIST_OF_CODE_FRAGMENT = Arrays.asList(
-      "111", "222", "333", "444", "555", "666", "777", "888", "999", "000",
-      "001122", "112233", "223344", "334455", "445566", "556677", "667788", "778899", "889900",
-      "009988", "998877", "887766", "776655", "665544", "554433", "443322", "332211", "221100",
-      "0123", "1234", "2345", "3456", "4567", "5678", "6789", "7890",
-      "0987", "9876", "8765", "7654", "6543", "5432", "4321", "3210",
-      "1q2w", "2w3e", "3e4r", "5t6y", "abcd", "qwer", "asdf", "zxcv"
-  );
+  /**
+   * Evaluated on every check, so that configuration changes take effect at runtime.
+   */
+  private final Supplier<List<String>> notAllowList;
+
+  /**
+   * Uses the default not allow list.
+   */
+  public AuthUserPasswordChecker() {
+    this.notAllowList = () -> PortalConfig.DEFAULT_USER_PASSWORD_NOT_ALLOW_LIST;
+  }
+
+  @Autowired
+  public AuthUserPasswordChecker(final PortalConfig portalConfig) {
+    this.notAllowList = portalConfig::getUserPasswordNotAllowList;
+  }

   @Override
   public CheckResult checkWeakPassword(String password) {
@@ -58,8 +68,9 @@ public class AuthUserPasswordChecker implements UserPasswordChecker {
     if (Strings.isNullOrEmpty(password)) {
       return true;
     }
-    for (String s : LIST_OF_CODE_FRAGMENT) {
-      if (password.toLowerCase().contains(s)) {
+    String lowerCasePassword = password.toLowerCase();
+    for (String s : notAllowList.get()) {
+      if (lowerCasePassword.contains(s.toLowerCase())) {
         return true;
       }
     }
diff --git a/docs/zh/deployment/distributed-deployment-guide.md b/docs/zh/deployment/distributed-deployment-guide.md
index 10640503..36fbe2b7 100644
--- a/docs/zh/deployment/distributed-deployment-guide.md
+++ b/docs/zh/deployment/distributed-deployment-guide.md
@@ -1238,6 +1238,22 @@ portal上“帮助”链接的地址，默认是Apollo github的wiki首页，可
 }
 ```

+### 3.1.14 apollo.portal.auth.user-password-not-allow-list - 用户密码中不允许包含的片段列表
+
+> 适用于2.0.0及以上版本
+
+创建或修改用户时，如果密码包含列表中的任意一个片段（大小写不敏感），则会被认为是弱密码而拒绝
+
+多个片段以英文逗号分隔，如：
+```
+111,1234,abcd,qwer,apollo
+```
+
+如果没有配置或者配置为空，则使用内置的默认列表。注意配置后会替换（而不是追加到）默认列表，如需保留默认的片段，请一并填写：
+```
+111,222,333,444,555,666,777,888,999,000,001122,112233,223344,334455,445566,556677,667788,778899,889900,009988,998877,887766,776655,665544,554433,443322,332211,221100,0123,1234,2345,3456,4567,5678,6789,7890,0987,9876,8765,7654,6543,5432,4321,3210,1q2w,2w3e,3e4r,5t6y,abcd,qwer,asdf,zxcv
+```
+
 ## 3.2 调整ApolloConfigDB配置
 配置项统一存储在ApolloConfigDB.ServerConfig表中，需要注意每个环境的ApolloConfigDB.ServerConfig都需要单独配置，修改完一分钟实时生效。


~~~

**Assistant**

~~~
The list of forbidden password fragments can now be changed while the portal is running, with the old hardcoded list as the default. The full `apollo-portal` test suite passes, including the tests I added.

**How to set it:** add the key `apollo.portal.auth.user-password-not-allow-list` with comma-separated fragments, for example `111,1234,abcd,mycompany`. You can do this in `ApolloPortalDB.ServerConfig` or on the portal's system parameters page, and it takes effect within about a minute without a restart.

**How it behaves:**
- **Not set or blank:** the original 52 fragments apply, so existing installations see no change.
- **Set:** your list replaces the default rather than adding to it. The docs include the full default list so it can be copied and extended.
- **Matching:** upper and lower case are treated the same. Spaces around fragments and empty entries are ignored, so a stray comma can't block every password.

**Database instead of a file:** the issue's first suggestion was a file at a configurable location. I used the database option it lists as an alternative, because that is how the portal's other settings work and it already has live refresh and an admin page.

**Code changes:** the default list and the setting are in `PortalConfig`, and `AuthUserPasswordChecker` reads it on every check. I kept the checker's no-argument constructor, which uses the default list, so existing code and tests still work.

I also added a section to the Chinese deployment guide (the English one is only a "TODO" page) and a line in `CHANGES.md`, which still needs its pull request link.
~~~

Session completed.
