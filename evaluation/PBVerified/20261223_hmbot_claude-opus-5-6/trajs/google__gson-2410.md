# google__gson-2410

Local evaluation result: resolved.

Submitted patch SHA-256: `9f202b1f3778ba3251ba53187bc21f04bc857acc058bc76f324261ba22695163`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short; git log --oneline | head -3; git grep -n -i "master"; cat gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java; git grep -ln "TroubleshootingGuide\|Troubleshooting.md"; ls -a .github .github/*
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -5 -S"TroubleshootingGuide" ; git log --stat -3 -- gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java | head -80; git branch -a
~~~

**Result 1**

~~~
exit code 0, 1.0s
cf50a5aa Bump maven-release-plugin from 3.0.0 to 3.0.1 (#2409)
2d7cc2e9 Bump jackson-databind from 2.15.1 to 2.15.2 (#2403)
6292eafc Bump truth from 1.1.3 to 1.1.4 (#2404)
.github/pull_request_template.md:3:    Please see the contributing guide: https://github.com/google/.github/blob/master/CONTRIBUTING.md
.github/workflows/cifuzz.yml:9:      uses: google/oss-fuzz/infra/cifuzz/actions/build_fuzzers@master
.github/workflows/cifuzz.yml:15:      uses: google/oss-fuzz/infra/cifuzz/actions/run_fuzzers@master
.github/workflows/codeql-analysis.yml:7:    branches: [ master ]
.github/workflows/codeql-analysis.yml:9:    branches: [ master ]
CHANGELOG.md:191:  [autovalue]: https://github.com/google/auto/tree/master/value
README.md:83:See the [contributing guide](https://github.com/google/.github/blob/master/CONTRIBUTING.md).
gson/src/main/java/com/google/gson/Gson.java:105: * <p>See the <a href="https://github.com/google/gson/blob/master/UserGuide.md">Gson User Guide</a>
gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java:10:    return "https://github.com/google/gson/blob/master/Troubleshooting.md#" + id;
gson/src/main/resources/META-INF/proguard/gson.pro:21:### https://r8.googlesource.com/r8/+/refs/heads/master/compatibility-faq.md#r8-full-mode
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:42:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:87:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:95:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:103:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:129:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#adapter-not-null-safe");
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:136:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#adapter-not-null-safe");
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:143:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#adapter-not-null-safe");
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:150:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#adapter-not-null-safe");
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:99:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#java-lang-class-unsupported");
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:113:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#java-lang-class-unsupported");
gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java:142:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#duplicate-fields");
gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java:163:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#duplicate-fields");
gson/src/test/java/com/google/gson/functional/ObjectTest.java:181:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#duplicate-fields");
gson/src/test/java/com/google/gson/functional/ReflectionAccessTest.java:118:      assertThat(expected).hasMessageThat().endsWith("\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#reflection-inaccessible");
gson/src/test/java/com/google/gson/functional/StreamingTypeAdaptersTest.java:199:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#adapter-not-null-safe");
gson/src/test/java/com/google/gson/internal/JavaVersionTest.java:28:  // Borrowed some of test strings from https://github.com/prestodb/presto/blob/master/presto-main/src/test/java/com/facebook/presto/server/TestJavaVersion.java
gson/src/test/java/com/google/gson/reflect/TypeTokenTest.java:265:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#type-token-raw"
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:278:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:363:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:377:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:391:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:471:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:839:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1591:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1677:      assertThat(expected).hasMessageThat().isEqualTo(message + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1689:      assertThat(expected).hasMessageThat().isEqualTo(message + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1709:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1795:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1808:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1821:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1837:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1966:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1982:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:2050:          + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:2072:        + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#malformed-json");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:2078:        + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#" + troubleshootingId);
gson/src/test/resources/testcases-proguard.conf:2:# https://android.googlesource.com/platform/tools/base/+/refs/heads/studio-master-dev/build-system/gradle-core/src/main/resources/com/android/build/gradle
shrinker-test/pom.xml:175:                https://r8.googlesource.com/r8/+/refs/heads/master/compatibility-faq.md#r8-full-mode -->
shrinker-test/r8.pro:5:### See https://r8.googlesource.com/r8/+/refs/heads/master/compatibility-faq.md#r8-full-mode
shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java:197:            + "\nSee https://github.com/google/gson/blob/master/Troubleshooting.md#r8-abstract-class"
package com.google.gson.internal;

public class TroubleshootingGuide {
  private TroubleshootingGuide() {}

  /**
   * Creates a URL referring to the specified troubleshooting section.
   */
  public static String createUrl(String id) {
    return "https://github.com/google/gson/blob/master/Troubleshooting.md#" + id;
  }
}
.github/ISSUE_TEMPLATE/bug_report.md
README.md
gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java
gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java
gson/src/main/java/com/google/gson/reflect/TypeToken.java
gson/src/main/java/com/google/gson/stream/JsonReader.java
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java
gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java
gson/src/test/java/com/google/gson/functional/ObjectTest.java
gson/src/test/java/com/google/gson/functional/ReflectionAccessTest.java
gson/src/test/java/com/google/gson/functional/StreamingTypeAdaptersTest.java
gson/src/test/java/com/google/gson/reflect/TypeTokenTest.java
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java
shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
.github/dependabot.yml
.github/pull_request_template.md

.github:
.
..
ISSUE_TEMPLATE
dependabot.yml
pull_request_template.md
workflows

.github/ISSUE_TEMPLATE:
.
..
bug_report.md
config.yml
feature_request.md

.github/workflows:
.
..
build.yml
check-api-compatibility.yml
cifuzz.yml
codeql-analysis.yml

~~~

**Result 2**

~~~
exit code 0, 1.4s
43396e45 Add ProGuard / R8 integration tests & add default ProGuard rules (#2397)
cbad1aa7 Link to troubleshooting guide from exception messages (#2357)
commit cbad1aa79f9a41f0e0887c2c0159fa9aee1cdf3b
Author: [author removed]
Date:   Sat Apr 15 22:36:26 2023 +0200

    Link to troubleshooting guide from exception messages (#2357)

    * Link to troubleshooting guide from exception messages

    * Add examples to troubleshooting guide

    * Use proper anchor names for troubleshooting guide

 .../java/com/google/gson/internal/TroubleshootingGuide.java  | 12 ++++++++++++
 1 file changed, 12 insertions(+)
* _current

~~~

**Assistant**

~~~
The link is built in one place, but many tests assert it. I'll update those expectations first, including the shrinker integration test.
~~~

#### 3. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/ToNumberPolicyTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 3**

~~~
Edited gson/src/test/java/com/google/gson/ToNumberPolicyTest.java (8 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 4**

~~~
Edited gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 5**

~~~
Edited gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/ObjectTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 6**

~~~
Edited gson/src/test/java/com/google/gson/functional/ObjectTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/ReflectionAccessTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 7**

~~~
Edited gson/src/test/java/com/google/gson/functional/ReflectionAccessTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/StreamingTypeAdaptersTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 8**

~~~
Edited gson/src/test/java/com/google/gson/functional/StreamingTypeAdaptersTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/reflect/TypeTokenTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 9**

~~~
Edited gson/src/test/java/com/google/gson/reflect/TypeTokenTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/stream/JsonReaderTest.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 10**

~~~
Edited gson/src/test/java/com/google/gson/stream/JsonReaderTest.java (19 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/",
 "replace_all": true
}
~~~

**Result 11**

~~~
Edited shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; cat .github/workflows/codeql-analysis.yml .github/workflows/check-api-compatibility.yml .github/workflows/build.yml .github/ISSUE_TEMPLATE/*; git grep -n "github.com/google/gson\|gson/tree\|gson/blob" -- . ':!*/src/test/*' ':!CHANGELOG.md'
~~~

**Result 12**

~~~
exit code 0, 0.3s
# Based on default config generated by GitHub, see also https://github.com/github/codeql-action

name: "CodeQL"

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]
  schedule:
    # Run every Monday at 16:10
    - cron: '10 16 * * 1'

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    permissions:
      security-events: write

    strategy:
      fail-fast: false
      matrix:
        language: [ 'java' ]

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    # Initializes the CodeQL tools for scanning
    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}
        # Run all security queries and maintainability and reliability queries
        queries: +security-and-quality

    - name: Cache local Maven repository
      uses: actions/cache@v3
      with:
        path: ~/.m2/repository
        key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
        restore-keys: |
          ${{ runner.os }}-maven-

    # Only compile main sources, but ignore test sources because findings for them might not
    # be that relevant (though GitHub security view also allows filtering by source type)
    # Can replace this with github/codeql-action/autobuild action to run complete build
    - name: Compile sources
      run: |
        mvn compile --batch-mode --no-transfer-progress

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
name: Check API compatibility

on: pull_request

jobs:
  check-api-compatibility:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout old version
        uses: actions/checkout@v3
        with:
          ref: ${{ github.event.pull_request.base.sha }}
          path: 'gson-old-japicmp'

      - name: Set up JDK 11
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '11'
          cache: 'maven'

      - name: Build old version
        run: |
          cd gson-old-japicmp
          # Set dummy version
          mvn --batch-mode --no-transfer-progress org.codehaus.mojo:versions-maven-plugin:2.11.0:set -DnewVersion=JAPICMP-OLD
          # Install artifacts with dummy version in local repository; used later by Maven plugin for comparison
          mvn --batch-mode --no-transfer-progress install -DskipTests

      - name: Checkout new version
        uses: actions/checkout@v3

      - name: Check API compatibility
        id: check-compatibility
        run: |
          mvn --batch-mode --fail-at-end --no-transfer-progress package japicmp:cmp -DskipTests

      - name: Upload API differences artifacts
        uses: actions/upload-artifact@v3
        # Run on workflow success (in that case differences report might include added methods and classes)
        # or when API compatibility check failed
        if: success() || ( failure() && steps.check-compatibility.outcome == 'failure' )
        with:
          name: api-differences
          path: |
            **/japicmp/default-cli.html
            **/japicmp/default-cli.diff
          # Plugin should always have created report files (though they might be empty)
          if-no-files-found: error
name: Build

on: [push, pull_request]

permissions:
  contents: read #  to fetch code (actions/checkout)

jobs:
  build:
    name: "Build on JDK ${{ matrix.java }}"
    strategy:
      matrix:
        java: [ 11, 17 ]
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - name: "Set up JDK ${{ matrix.java }}"
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: ${{ matrix.java }}
          cache: 'maven'
      - name: Build with Maven
        # This also runs javadoc:jar to detect any issues with the Javadoc generated during release
        run: mvn --batch-mode --update-snapshots --no-transfer-progress verify javadoc:jar
---
name: Bug report
about: Report a Gson bug. Please have a look at the troubleshooting guide (Troubleshooting.md) first.
title: ''
labels: bug
assignees: ''

---

# Gson version
<!-- Gson version you are using, for example '2.8.8' -->


# Java / Android version
<!-- Version of the Java or Android platform on which the bug occurred -->


# Used tools
<!-- List relevant build tools and plugins with version number here which might affect Gson -->
- [ ] Maven; version:
- [ ] Gradle; version:
- [ ] ProGuard (attach the configuration file please); version:
- [ ] ...

# Description
<!-- Describe the bug you experienced -->


## Expected behavior
<!-- What behavior did you expect? -->


## Actual behavior
<!-- What happened instead? -->


# Reproduction steps
<!-- Provide exact reproduction steps for reproducing the bug -->
<!-- Provide a short code snippet or link to a demo project -->

1. ...
2. ...

# Exception stack trace
<!-- In case an exception occurred, paste the COMPLETE exception stack trace in the code block below or attach it as file -->

```

```
contact_links:
  - name: Usage question
    url: https://stackoverflow.com/questions/tagged/gson
    about: Ask usage questions on StackOverflow.
---
name: Feature request
about: Request a feature. ⚠️ Gson is in maintenance mode; large feature requests might be rejected.
title: ''
labels: enhancement
assignees: ''

---

# Problem solved by the feature
<!-- Describe which problem the requested feature solves -->


# Feature description
<!-- Describe the feature -->


# Alternatives / workarounds
<!-- Describe alternatives or workarounds in case you are aware of any -->

README.md:37:![Build Status](https://github.com/google/gson/actions/workflows/build.yml/badge.svg)
README.md:62:  * [Releases and change log](https://github.com/google/gson/releases): Latest releases and changes in these versions; for older releases see [`CHANGELOG.md`](CHANGELOG.md)
ReleaseProcess.md:16:1. Create a [GitHub release](https://github.com/google/gson/releases) for the new version. You can let GitHub [automatically generate the description for the release](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes), but you should edit it manually to point out the most important changes and potentially incompatible changes.
UserGuide.md:383:* `java.net.URL` to match it with strings like `"https://github.com/google/gson/"`
UserGuide.md:748:For the latest list of proposed enhancements or if you'd like to suggest new ones, see the [Issues section](https://github.com/google/gson/issues) under the project website.
gson/pom.xml:45:      See also discussion at https://github.com/google/gson/pull/2320#issuecomment-1455233938 -->
gson/src/main/java/com/google/gson/Gson.java:105: * <p>See the <a href="https://github.com/google/gson/blob/master/UserGuide.md">Gson User Guide</a>
gson/src/main/java/com/google/gson/Gson.java:582:       * See https://github.com/google/gson/issues/625
gson/src/main/java/com/google/gson/Gson.java:1157:  // source compatibility in certain cases, see https://github.com/google/gson/pull/1700#discussion_r973764414
gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java:10:    return "https://github.com/google/gson/blob/master/Troubleshooting.md#" + id;
gson/src/main/java/com/google/gson/internal/bind/TypeAdapterRuntimeTypeWrapper.java:57:      // wrapping adapters, see https://github.com/google/gson/pull/1787#issuecomment-1222175189
pom.xml:28:  <url>https://github.com/google/gson</url>
pom.xml:47:    <url>https://github.com/google/gson/</url>
pom.xml:48:    <connection>scm:git:https://github.com/google/gson.git</connection>
pom.xml:63:    <url>https://github.com/google/gson/issues</url>
shrinker-test/src/main/java/com/example/ClassWithJsonAdapterAnnotation.java:112:  // and JsonDeserializer used with @JsonAdapter, see https://github.com/google/gson/issues/1783

~~~

**Assistant**

~~~
Confirm the tests fail for the right reason before fixing.
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson test 2>&1 | grep -E \"Tests run|ERROR.*(Test\\.|BUILD|Failed)|expected:|but was\" | tail -50",
 "timeout_s": 900
}
~~~

**Result 13**

~~~
exit code 0, 88.2s
[ERROR]   JsonReaderTest.testStrictSingleQuotedStringsWithSkipValue:1281->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStrictUnnecessaryArraySeparators:1363->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStrictUnnecessaryArraySeparatorsWithSkipValue:1436->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStrictUnquotedNames:1165->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStrictUnquotedNamesWithSkipValue:1185->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStrictUnquotedStrings:1229->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStrictUnquotedStringsWithSkipValue:1241->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStrictVeryLongNumber:1721->assertStrictError:2071 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStringEndingInSlash:1794 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStringNullIsNotNull:982->assertUnexpectedStructureError:2077 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testStringWithLeadingSlash:1820 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testUnescapingInvalidCharacters:362 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testUnescapingTruncatedCharacters:376 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testUnescapingTruncatedSequence:390 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testUnterminatedObject:1836 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR]   JsonReaderTest.testUnterminatedStringFailure:2049 value of: throwable.getMessage()
expected: ?/google/gson/blob/main/Troubleshooting.md#?
but was : ?/google/gson/blob/master/Troubleshooting.md#?
[ERROR] Tests run: 1261, Failures: 66, Errors: 0, Skipped: 19
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.1.0:test (default-test) on project gson: There are test failures.

~~~

**Assistant**

~~~
They fail only because of the branch name. Now the source.
~~~

#### 14. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java",
 "old": "blob/master/",
 "new": "blob/main/"
}
~~~

**Result 14**

~~~
Edited gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "google/gson/blob/master/",
 "new": "google/gson/blob/main/"
}
~~~

**Result 15**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": ".github/workflows/codeql-analysis.yml",
 "old": "branches: [ master ]",
 "new": "branches: [ main ]",
 "replace_all": true
}
~~~

**Result 16**

~~~
Edited .github/workflows/codeql-analysis.yml (2 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl gson test 2>&1 | grep -E \"Tests run:|ERROR|BUILD\" | tail -8; git grep -n \"gson/blob/master\"; git diff -- .github gson/src/main; git status --short; (mvn -o -pl shrinker-test -am verify -DskipTests=false -DfailIfNoTests=false 2>&1 | grep -E \"Tests run:.*(IT|Fail)|ERROR|BUILD\" | tail -12)",
 "timeout_s": 1500
}
~~~

**Result 17**

~~~
exit code 0, 67.8s
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.JsonObjectAsMapTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s - in com.google.gson.JsonArrayAsListTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.CommentsTest
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1261, Failures: 0, Errors: 0, Skipped: 19
[INFO] BUILD SUCCESS
diff --git a/.github/workflows/codeql-analysis.yml b/.github/workflows/codeql-analysis.yml
index 01d95bdf..76822e60 100644
--- a/.github/workflows/codeql-analysis.yml
+++ b/.github/workflows/codeql-analysis.yml
@@ -4,9 +4,9 @@ name: "CodeQL"

 on:
   push:
-    branches: [ master ]
+    branches: [ main ]
   pull_request:
-    branches: [ master ]
+    branches: [ main ]
   schedule:
     # Run every Monday at 16:10
     - cron: '10 16 * * 1'
diff --git a/gson/src/main/java/com/google/gson/Gson.java b/gson/src/main/java/com/google/gson/Gson.java
index ba7bf4b4..c6f8508e 100644
--- a/gson/src/main/java/com/google/gson/Gson.java
+++ b/gson/src/main/java/com/google/gson/Gson.java
@@ -102,7 +102,7 @@ import java.util.concurrent.atomic.AtomicLongArray;
  * List&lt;MyType&gt; target2 = gson.fromJson(json, listType);
  * </pre>
  *
- * <p>See the <a href="https://github.com/google/gson/blob/master/UserGuide.md">Gson User Guide</a>
+ * <p>See the <a href="https://github.com/google/gson/blob/main/UserGuide.md">Gson User Guide</a>
  * for a more complete set of examples.</p>
  *
  * <h2 id="default-lenient">Lenient JSON handling</h2>
diff --git a/gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java b/gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java
index 69c1b06d..d0fbc1a4 100644
--- a/gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java
+++ b/gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java
@@ -7,6 +7,6 @@ public class TroubleshootingGuide {
    * Creates a URL referring to the specified troubleshooting section.
    */
   public static String createUrl(String id) {
-    return "https://github.com/google/gson/blob/master/Troubleshooting.md#" + id;
+    return "https://github.com/google/gson/blob/main/Troubleshooting.md#" + id;
   }
 }
 M .github/workflows/codeql-analysis.yml
 M gson/src/main/java/com/google/gson/Gson.java
 M gson/src/main/java/com/google/gson/internal/TroubleshootingGuide.java
 M gson/src/test/java/com/google/gson/ToNumberPolicyTest.java
 M gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java
 M gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java
 M gson/src/test/java/com/google/gson/functional/ObjectTest.java
 M gson/src/test/java/com/google/gson/functional/ReflectionAccessTest.java
 M gson/src/test/java/com/google/gson/functional/StreamingTypeAdaptersTest.java
 M gson/src/test/java/com/google/gson/reflect/TypeTokenTest.java
 M gson/src/test/java/com/google/gson/stream/JsonReaderTest.java
 M shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
[INFO] BUILD FAILURE
[ERROR] Plugin org.apache.maven.plugins:maven-jar-plugin:3.3.0 or one of its dependencies could not be resolved:
[ERROR] 	Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact org.apache.maven.plugins:maven-jar-plugin:jar:3.3.0 has not been downloaded from it before.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/PluginResolutionException

~~~

**Assistant**

~~~
The repository now refers to its own branch as `main` instead of `master`. The full `gson` module test suite passes (1,261 run, 19 skipped). The rename on GitHub itself is still yours to do in the repository settings.

**Changes**
- **Exception messages:** `TroubleshootingGuide.createUrl` now returns `https://github.com/google/gson/blob/main/Troubleshooting.md#…`. Every exception message that links to the guide gets its URL from there.
- **Javadoc:** the User Guide link in `Gson.java` points to `main`.
- **CI:** the CodeQL workflow now runs on pushes and pull requests to `main`. Without this it would have stopped running on them after the rename.

I left the other `master` links alone because they point to other projects: `google/.github`, `google/auto`, oss-fuzz, R8 and presto.

**Before you merge**
- **Test updates are not in the patch:** the existing tests hard-code the old `master` URL. I updated them in eight `gson` test classes and in `ShrinkingIT`, but test files are left out of the patch. Without the matching change, the old tests will fail: 66 failed on the URL mismatch when the tests and source disagreed.
- **`ShrinkingIT` was not run:** `maven-jar-plugin` isn't available offline here. Its only change is the same URL replacement.
- **Timing:** merge this close to the rename. Until `main` exists, the new links won't work, and CodeQL won't run on pushes or pull requests to `master`.
~~~

Session completed.
