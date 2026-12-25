# google__gson-2420

Local evaluation result: resolved.

Submitted patch SHA-256: `e5302ac14efdf3d59983a40be3456a6bdc738bfa4b647918fe6d960eb727068a`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat gson/src/main/resources/META-INF/proguard/gson.pro; grep -rn "r8-abstract\|getDeclaredConstructors\|Abstract classes can't\|proguard/gson.pro\|gson.pro" --include=* -r . --exclude-dir=.git --exclude-dir=target | grep -v "^Binary"; ls shrinker-test; find shrinker-test -type f | grep -v target; cat Troubleshooting.md | tail -60
~~~

**Result 1**

~~~
exit code 0, 0.4s
a589ef20 Improve creation of `ParameterizedType` (#2375)
9cf0f8d3 Update to latest Error Prone and fix some newly-flagged problems. (#2426)
500ec501 Bump error_prone_annotations from 2.19.1 to 2.20.0 (#2421)
5fa61b25 Bump maven-shade-plugin from 3.4.1 to 3.5.0 (#2423)
fd8c8ac0 Bump truth from 1.1.4 to 1.1.5 (#2424)
### Gson ProGuard and R8 rules which are relevant for all users
### This file is automatically recognized by ProGuard and R8, see https://developer.android.com/build/shrink-code#configuration-files
###
### IMPORTANT:
### - These rules are additive; don't include anything here which is not specific to Gson (such as completely
###   disabling obfuscation for all classes); the user would be unable to disable that then
### - These rules are not complete; users will most likely have to add additional rules for their specific
###   classes, for example to disable obfuscation for certain fields or to keep no-args constructors
###

# Keep generic signatures; needed for correct type resolution
-keepattributes Signature

# Keep Gson annotations
# Note: Cannot perform finer selection here to only cover Gson annotations, see also https://stackoverflow.com/q/47515093
-keepattributes *Annotation*


### The following rules are needed for R8 in "full mode" which only adheres to `-keepattribtues` if
### the corresponding class or field is matches by a `-keep` rule as well, see
### https://r8.googlesource.com/r8/+/refs/heads/main/compatibility-faq.md#r8-full-mode

# Keep class TypeToken (respectively its generic signature)
-keep class com.google.gson.reflect.TypeToken { *; }

# Keep any (anonymous) classes extending TypeToken
-keep class * extends com.google.gson.reflect.TypeToken

# Keep classes with @JsonAdapter annotation
-keep @com.google.gson.annotations.JsonAdapter class *

# Keep fields with @SerializedName annotation, but allow obfuscation of their names
-keepclassmembers,allowobfuscation class * {
  @com.google.gson.annotations.SerializedName <fields>;
}

# Keep fields with any other Gson annotation
-keepclassmembers class * {
  @com.google.gson.annotations.Expose <fields>;
  @com.google.gson.annotations.JsonAdapter <fields>;
  @com.google.gson.annotations.Since <fields>;
  @com.google.gson.annotations.Until <fields>;
}

# Keep no-args constructor of classes which can be used with @JsonAdapter
# By default their no-args constructor is invoked to create an adapter instance
-keep class * extends com.google.gson.TypeAdapter {
  <init>();
}
-keep class * implements com.google.gson.TypeAdapterFactory {
  <init>();
}
-keep class * implements com.google.gson.JsonSerializer {
  <init>();
}
-keep class * implements com.google.gson.JsonDeserializer {
  <init>();
}
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:79:      if (c.getDeclaredConstructors().length == 0) {
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:80:        return "Abstract classes can't be instantiated! Adjust the R8 configuration or register"
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:82:            + "\nSee " + TroubleshootingGuide.createUrl("r8-abstract-class");
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:85:      return "Abstract classes can't be instantiated! Register an InstanceCreator"
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:393:      if (rawType.getDeclaredConstructors().length == 0) {
./gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java:52:      assertThat(exception).hasMessageThat().isEqualTo("Abstract classes can't be instantiated! "
./gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:430:            .isEqualTo("Abstract classes can't be instantiated! Register an InstanceCreator or a TypeAdapter for"
./proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java:17:package com.google.gson.protobuf;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:16:package com.google.gson.protobuf.functional;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:24:import com.google.gson.protobuf.ProtoTypeAdapter;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:25:import com.google.gson.protobuf.ProtoTypeAdapter.EnumSerialization;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:26:import com.google.gson.protobuf.generated.Bag.SimpleProto;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:16:package com.google.gson.protobuf.functional;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:25:import com.google.gson.protobuf.ProtoTypeAdapter;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:26:import com.google.gson.protobuf.ProtoTypeAdapter.EnumSerialization;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:27:import com.google.gson.protobuf.generated.Bag.ProtoWithDifferentCaseFormat;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:28:import com.google.gson.protobuf.generated.Bag.ProtoWithRepeatedFields;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:29:import com.google.gson.protobuf.generated.Bag.SimpleProto;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:16:package com.google.gson.protobuf.functional;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:25:import com.google.gson.protobuf.ProtoTypeAdapter;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:26:import com.google.gson.protobuf.ProtoTypeAdapter.EnumSerialization;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:27:import com.google.gson.protobuf.generated.Annotations;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:28:import com.google.gson.protobuf.generated.Bag.OuterMessage;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:29:import com.google.gson.protobuf.generated.Bag.ProtoWithAnnotations;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:30:import com.google.gson.protobuf.generated.Bag.ProtoWithAnnotations.InnerMessage;
./proto/src/test/proto/annotations.proto:19:package google.gson.protobuf.generated;
./proto/src/test/proto/annotations.proto:20:option java_package = "com.google.gson.protobuf.generated";
./proto/src/test/proto/bag.proto:19:package google.gson.protobuf.generated;
./proto/src/test/proto/bag.proto:20:option java_package = "com.google.gson.protobuf.generated";
./proto/.gitignore:1:src/main/java/com/google/gson/protobuf/generated/
./proto/pom.xml:70:    <finalName>gson-proto</finalName>
./shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java:195:            "Abstract classes can't be instantiated! Adjust the R8 configuration or register an InstanceCreator"
./shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java:197:            + "\nSee https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class"
./shrinker-test/pom.xml:104:            <option>-include</option><option>${project.basedir}/../gson/src/main/resources/META-INF/proguard/gson.pro</option>
./examples/android-proguard-example/README.md:16:see the file [`gson/META-INF/proguard/gson.pro`](/gson/src/main/resources/META-INF/proguard/gson.pro) for
./Troubleshooting.md:312:## <a id="r8-abstract-class"></a> `JsonIOException`: 'Abstract classes can't be instantiated!' (R8)
./Troubleshooting.md:314:**Symptom:** A `JsonIOException` with the message 'Abstract classes can't be instantiated!' is thrown; the class mentioned in the exception message is not actually `abstract` in your source code, and you are using the code shrinking tool R8 (Android app builds normally have this configured by default).
README.md
pom.xml
proguard.pro
r8.pro
src
target
shrinker-test/README.md
shrinker-test/src/main/java/com/example/EnumClassWithSerializedName.java
shrinker-test/src/main/java/com/example/ClassWithSerializedName.java
shrinker-test/src/main/java/com/example/EnumClass.java
shrinker-test/src/main/java/com/example/TestExecutor.java
shrinker-test/src/main/java/com/example/ClassWithNamedFields.java
shrinker-test/src/main/java/com/example/ClassWithDefaultConstructor.java
shrinker-test/src/main/java/com/example/DefaultConstructorMain.java
shrinker-test/src/main/java/com/example/Main.java
shrinker-test/src/main/java/com/example/ClassWithExposeAnnotation.java
shrinker-test/src/main/java/com/example/ClassWithVersionAnnotations.java
shrinker-test/src/main/java/com/example/ClassWithJsonAdapterAnnotation.java
shrinker-test/src/main/java/com/example/ClassWithAdapter.java
shrinker-test/src/main/java/com/example/GenericClasses.java
shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
shrinker-test/proguard.pro
shrinker-test/r8.pro
shrinker-test/pom.xml

## <a id="java-lang-class-unsupported"></a> `UnsupportedOperationException` when serializing or deserializing `java.lang.Class`

**Symptom:** An `UnsupportedOperationException` is thrown when trying to serialize or deserialize `java.lang.Class`

**Reason:** Gson intentionally does not permit serializing and deserializing `java.lang.Class` for security reasons. Otherwise a malicious user could make your application load an arbitrary class from the classpath and, depending on what your application does with the `Class`, in the worst case perform a remote code execution attack.

**Solution:** First check if you really need to serialize or deserialize a `Class`. Often it is possible to use string aliases and then map them to the known `Class`; you could write a custom [`TypeAdapter`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/TypeAdapter.html) to do this. If the `Class` values are not known in advance, try to introduce a common base class or interface for all these classes and then verify that the deserialized class is a subclass. For example assuming the base class is called `MyBaseClass`, your custom `TypeAdapter` should load the class like this:

```java
Class.forName(jsonString, false, getClass().getClassLoader()).asSubclass(MyBaseClass.class)
```

This will not initialize arbitrary classes, and it will throw a `ClassCastException` if the loaded class is not the same as or a subclass of `MyBaseClass`.

## <a id="type-token-raw"></a> `IllegalStateException`: 'TypeToken must be created with a type argument' <br> `RuntimeException`: 'Missing type parameter'

**Symptom:** An `IllegalStateException` with the message 'TypeToken must be created with a type argument' is thrown.
For older Gson versions a `RuntimeException` with message 'Missing type parameter' is thrown.

**Reason:**

- You created a `TypeToken` without type argument, for example `new TypeToken() {}` (note the missing `<...>`). You always have to provide the type argument, for example like this: `new TypeToken<List<String>>() {}`. Normally the compiler will also emit a 'raw types' warning when you forget the `<...>`.
- You are using a code shrinking tool such as ProGuard or R8 (Android app builds normally have this enabled by default) but have not configured it correctly for usage with Gson.

**Solution:** When you are using a code shrinking tool such as ProGuard or R8 you have to adjust your configuration to include the following rules:

```
# Keep generic signatures; needed for correct type resolution
-keepattributes Signature

# Keep class TypeToken (respectively its generic signature)
-keep class com.google.gson.reflect.TypeToken { *; }

# Keep any (anonymous) classes extending TypeToken
-keep class * extends com.google.gson.reflect.TypeToken
```

See also the [Android example](examples/android-proguard-example/README.md) for more information.

Note: For newer Gson versions these rules might be applied automatically; make sure you are using the latest Gson version and the latest version of the code shrinking tool.

## <a id="r8-abstract-class"></a> `JsonIOException`: 'Abstract classes can't be instantiated!' (R8)

**Symptom:** A `JsonIOException` with the message 'Abstract classes can't be instantiated!' is thrown; the class mentioned in the exception message is not actually `abstract` in your source code, and you are using the code shrinking tool R8 (Android app builds normally have this configured by default).

**Reason:** The code shrinking tool R8 performs optimizations where it removes the no-args constructor from a class and makes the class `abstract`. Due to this Gson cannot create an instance of the class.

**Solution:** Make sure the class has a no-args constructor, then adjust your R8 configuration file to keep the constructor of the class. For example:

```
# Keep the no-args constructor of the deserialized class
-keepclassmembers class com.example.MyClass {
  <init>();
}
```

For Android you can add this rule to the `proguard-rules.pro` file, see also the [Android documentation](https://developer.android.com/build/shrink-code#keep-code). In case the class name in the exception message is obfuscated, see the Android documentation about [retracing](https://developer.android.com/build/shrink-code#retracing).

Note: If the class which you are trying to deserialize is actually abstract, then this exception is probably unrelated to R8 and you will have to implement a custom [`InstanceCreator`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/InstanceCreator.html) or [`TypeAdapter`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/TypeAdapter.html) which creates an instance of a non-abstract subclass of the class.

~~~

#### 2. bash

~~~
cd /testbed; cat gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java; cat gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java; cat shrinker-test/*.pro shrinker-test/README.md; cat shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
~~~

**Result 2**

~~~
exit code 0, 0.2s
/*
 * Copyright (C) 2011 Google Inc.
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
 */

package com.google.gson.internal;

import com.google.gson.InstanceCreator;
import com.google.gson.JsonIOException;
import com.google.gson.ReflectionAccessFilter;
import com.google.gson.ReflectionAccessFilter.FilterResult;
import com.google.gson.internal.reflect.ReflectionHelper;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Modifier;
import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Type;
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Collection;
import java.util.EnumMap;
import java.util.EnumSet;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;
import java.util.SortedMap;
import java.util.SortedSet;
import java.util.TreeMap;
import java.util.TreeSet;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.ConcurrentNavigableMap;
import java.util.concurrent.ConcurrentSkipListMap;

/**
 * Returns a function that can construct an instance of a requested type.
 */
public final class ConstructorConstructor {
  private final Map<Type, InstanceCreator<?>> instanceCreators;
  private final boolean useJdkUnsafe;
  private final List<ReflectionAccessFilter> reflectionFilters;

  public ConstructorConstructor(Map<Type, InstanceCreator<?>> instanceCreators, boolean useJdkUnsafe, List<ReflectionAccessFilter> reflectionFilters) {
    this.instanceCreators = instanceCreators;
    this.useJdkUnsafe = useJdkUnsafe;
    this.reflectionFilters = reflectionFilters;
  }

  /**
   * Check if the class can be instantiated by Unsafe allocator. If the instance has interface or abstract modifiers
   * return an exception message.
   * @param c instance of the class to be checked
   * @return if instantiable {@code null}, else a non-{@code null} exception message
   */
  static String checkInstantiable(Class<?> c) {
    int modifiers = c.getModifiers();
    if (Modifier.isInterface(modifiers)) {
      return "Interfaces can't be instantiated! Register an InstanceCreator"
          + " or a TypeAdapter for this type. Interface name: " + c.getName();
    }
    if (Modifier.isAbstract(modifiers)) {
      // R8 performs aggressive optimizations where it removes the default constructor of a class
      // and makes the class `abstract`; check for that here explicitly
      if (c.getDeclaredConstructors().length == 0) {
        return "Abstract classes can't be instantiated! Adjust the R8 configuration or register"
            + " an InstanceCreator or a TypeAdapter for this type. Class name: " + c.getName()
            + "\nSee " + TroubleshootingGuide.createUrl("r8-abstract-class");
      }

      return "Abstract classes can't be instantiated! Register an InstanceCreator"
          + " or a TypeAdapter for this type. Class name: " + c.getName();
    }
    return null;
  }

  public <T> ObjectConstructor<T> get(TypeToken<T> typeToken) {
    final Type type = typeToken.getType();
    final Class<? super T> rawType = typeToken.getRawType();

    // first try an instance creator

    @SuppressWarnings("unchecked") // types must agree
    final InstanceCreator<T> typeCreator = (InstanceCreator<T>) instanceCreators.get(type);
    if (typeCreator != null) {
      return new ObjectConstructor<T>() {
        @Override public T construct() {
          return typeCreator.createInstance(type);
        }
      };
    }

    // Next try raw type match for instance creators
    @SuppressWarnings("unchecked") // types must agree
    final InstanceCreator<T> rawTypeCreator =
        (InstanceCreator<T>) instanceCreators.get(rawType);
    if (rawTypeCreator != null) {
      return new ObjectConstructor<T>() {
        @Override public T construct() {
          return rawTypeCreator.createInstance(type);
        }
      };
    }

    // First consider special constructors before checking for no-args constructors
    // below to avoid matching internal no-args constructors which might be added in
    // future JDK versions
    ObjectConstructor<T> specialConstructor = newSpecialCollectionConstructor(type, rawType);
    if (specialConstructor != null) {
      return specialConstructor;
    }

    FilterResult filterResult = ReflectionAccessFilterHelper.getFilterResult(reflectionFilters, rawType);
    ObjectConstructor<T> defaultConstructor = newDefaultConstructor(rawType, filterResult);
    if (defaultConstructor != null) {
      return defaultConstructor;
    }

    ObjectConstructor<T> defaultImplementation = newDefaultImplementationConstructor(type, rawType);
    if (defaultImplementation != null) {
      return defaultImplementation;
    }

    // Check whether type is instantiable; otherwise ReflectionAccessFilter recommendation
    // of adjusting filter suggested below is irrelevant since it would not solve the problem
    final String exceptionMessage = checkInstantiable(rawType);
    if (exceptionMessage != null) {
      return new ObjectConstructor<T>() {
        @Override public T construct() {
          throw new JsonIOException(exceptionMessage);
        }
      };
    }

    // Consider usage of Unsafe as reflection, so don't use if BLOCK_ALL
    // Additionally, since it is not calling any constructor at all, don't use
...[14020 characters omitted]...
rules
-include proguard.pro

### The following rules are needed for R8 in "full mode", which performs more aggressive optimizations than ProGuard
### See https://r8.googlesource.com/r8/+/refs/heads/main/compatibility-faq.md#r8-full-mode

# Keep the no-args constructor of deserialized classes
-keepclassmembers class com.example.ClassWithDefaultConstructor {
  <init>();
}
-keepclassmembers class com.example.GenericClasses$GenericClass {
  <init>();
}
-keepclassmembers class com.example.GenericClasses$UsingGenericClass {
  <init>();
}
-keepclassmembers class com.example.GenericClasses$GenericUsingGenericClass {
  <init>();
}

# For classes with generic type parameter R8 in "full mode" requires to have a keep rule to
# preserve the generic signature
-keep,allowshrinking,allowoptimization,allowobfuscation,allowaccessmodification class com.example.GenericClasses$GenericClass
-keep,allowshrinking,allowoptimization,allowobfuscation,allowaccessmodification class com.example.GenericClasses$GenericUsingGenericClass

# Don't obfuscate class name, to check it in exception message
-keep,allowshrinking,allowoptimization class com.example.DefaultConstructorMain$TestClass
# This rule has the side-effect that R8 still removes the no-args constructor, but does not make the class abstract
-keep class com.example.DefaultConstructorMain$TestClassNotAbstract {
  @com.google.gson.annotations.SerializedName <fields>;
}

# Keep enum constants which are not explicitly used in code
-keep class com.example.EnumClass {
  ** SECOND;
}
# shrinker-test

This Maven module contains integration tests which check the behavior of Gson when used in combination with code shrinking and obfuscation tools, such as ProGuard or R8.

The code which is shrunken is under `src/main/java`; it should not contain any important assertions in case the code shrinking tools affect these assertions in any way. The test code under `src/test/java` executes the shrunken and obfuscated JAR and verifies that it behaves as expected.

The tests might be a bit brittle, especially the R8 test setup. Future ProGuard and R8 versions might cause the tests to behave differently. In case tests fail the ProGuard and R8 mapping files created in the `target` directory can help with debugging. If necessary rewrite tests or even remove them if they cannot be implemented anymore for newer ProGuard or R8 versions.

**Important:** Because execution of the code shrinking tools is performed during the Maven build, trying to directly run the integration tests from the IDE might not work, or might use stale results if you changed the configuration in between. Run `mvn clean verify` before trying to run the integration tests from the IDE.
/*
 * Copyright (C) 2023 Google Inc.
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
 */

package com.google.gson.it;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.assertThrows;
import static org.junit.Assert.fail;

import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;
import java.net.URL;
import java.net.URLClassLoader;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.Arrays;
import java.util.List;
import java.util.function.BiConsumer;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;
import org.junit.runners.Parameterized.Parameter;
import org.junit.runners.Parameterized.Parameters;

/**
 * Integration test verifying behavior of shrunken and obfuscated JARs.
 */
@RunWith(Parameterized.class)
public class ShrinkingIT {
  // These JAR files are prepared by the Maven build
  public static final Path PROGUARD_RESULT_PATH = Paths.get("target/proguard-output.jar");
  public static final Path R8_RESULT_PATH = Paths.get("target/r8-output.jar");

  @Parameters(name = "{index}: {0}")
  public static List<Path> jarsToTest() {
    return Arrays.asList(PROGUARD_RESULT_PATH, R8_RESULT_PATH);
  }

  @Parameter
  public Path jarToTest;

  @Before
  public void verifyJarExists() {
    if (!Files.isRegularFile(jarToTest)) {
      fail("JAR file " + jarToTest + " does not exist; run this test with `mvn clean verify`");
    }
  }

  @FunctionalInterface
  interface TestAction {
    void run(Class<?> c) throws Exception;
  }

  private void runTest(String className, TestAction testAction) throws Exception {
    // Use bootstrap class loader; load all custom classes from JAR and not
    // from dependencies of this test
    ClassLoader classLoader = null;

    // Load the shrunken and obfuscated JARs with a separate class loader, then load
    // the main test class from it and let the test action invoke its test methods
    try (URLClassLoader loader = new URLClassLoader(new URL[] {jarToTest.toUri().toURL()}, classLoader)) {
      Class<?> c = loader.loadClass(className);
      testAction.run(c);
    }
  }

  @Test
  public void test() throws Exception {
    StringBuilder output = new StringBuilder();

    runTest("com.example.Main", c -> {
      Method m = c.getMethod("runTests", BiConsumer.class);
      m.invoke(null, (BiConsumer<String, String>) (name, content) -> output.append(name + "\n" + content + "\n===\n"));
    });

    assertThat(output.toString()).isEqualTo(String.join("\n",
        "Write: TypeToken anonymous",
        "[",
        "  {",
        "    \"custom\": 1",
        "  }",
        "]",
        "===",
        "Read: TypeToken anonymous",
        "[ClassWithAdapter[3]]",
        "===",
        "Write: TypeToken manual",
        "[",
        "  {",
        "    \"custom\": 1",
        "  }",
        "]",
        "===",
        "Read: TypeToken manual",
        "[ClassWithAdapter[3]]",
        "===",
        "Write: Named fields",
        "{",
        "  \"myField\": 2,",
        "  \"notAccessedField\": -1",
        "}",
        "===",
        "Read: Named fields",
        "3",
        "===",
        "Write: SerializedName",
        "{",
        "  \"myField\": 2,",
        "  \"notAccessed\": -1",
        "}",
        "===",
        "Read: SerializedName",
        "3",
        "===",
        "Read: No JDK Unsafe; initial constructor value",
        "-3",
        "===",
        "Read: No JDK Unsafe; custom value",
        "3",
        "===",
        "Write: Enum",
        "\"FIRST\"",
        "===",
        "Read: Enum",
        "SECOND",
        "===",
        "Write: Enum SerializedName",
        "\"one\"",
        "===",
        "Read: Enum SerializedName",
        "SECOND",
        "===",
        "Write: @Expose",
        "{\"i\":0}",
        "===",
        "Write: Version annotations",
        "{\"i1\":0,\"i4\":0}",
        "===",
        "Write: JsonAdapter on fields",
        "{",
        "  \"f\": \"adapter-null\",",
        "  \"f1\": \"adapter-1\",",
        "  \"f2\": \"factory-2\",",
        "  \"f3\": \"serializer-3\",",
        // For f4 only a JsonDeserializer is registered, so serialization falls back to reflection
        "  \"f4\": {",
        "    \"s\": \"4\"",
        "  }",
        "}",
        "===",
        "Read: JsonAdapter on fields",
        // For f3 only a JsonSerializer is registered, so for deserialization value is read as is using reflection
        "ClassWithJsonAdapterAnnotation[f1=adapter-1, f2=factory-2, f3=3, f4=deserializer-4]",
        "===",
        "Read: Generic TypeToken",
        "{t=read-1}",
        "===",
        "Read: Using Generic",
        "{g={t=read-1}}",
        "===",
        "Read: Using Generic TypeToken",
        "{g={t=read-1}}",
        "===",
        ""
      ));
  }

  @Test
  public void testDefaultConstructor() throws Exception {
    runTest("com.example.DefaultConstructorMain", c -> {
      Method m = c.getMethod("runTest");

      if (jarToTest.equals(PROGUARD_RESULT_PATH)) {
        Object result = m.invoke(null);
        assertThat(result).isEqualTo("value");
      } else {
        // R8 performs more aggressive optimizations
        Exception e = assertThrows(InvocationTargetException.class, () -> m.invoke(null));
        assertThat(e).hasCauseThat().hasMessageThat().isEqualTo(
            "Abstract classes can't be instantiated! Adjust the R8 configuration or register an InstanceCreator"
            + " or a TypeAdapter for this type. Class name: com.example.DefaultConstructorMain$TestClass"
            + "\nSee https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class"
        );
      }
    });
  }

  @Test
  public void testDefaultConstructorNoJdkUnsafe() throws Exception {
    runTest("com.example.DefaultConstructorMain", c -> {
      Method m = c.getMethod("runTestNoJdkUnsafe");

      if (jarToTest.equals(PROGUARD_RESULT_PATH)) {
        Object result = m.invoke(null);
        assertThat(result).isEqualTo("value");
      } else {
        // R8 performs more aggressive optimizations
        Exception e = assertThrows(InvocationTargetException.class, () -> m.invoke(null));
        assertThat(e).hasCauseThat().hasMessageThat().isEqualTo(
            "Unable to create instance of class com.example.DefaultConstructorMain$TestClassNotAbstract;"
            + " usage of JDK Unsafe is disabled. Registering an InstanceCreator or a TypeAdapter for this type,"
            + " adding a no-args constructor, or enabling usage of JDK Unsafe may fix this problem. Or adjust"
            + " your R8 configuration to keep the no-args constructor of the class."
        );
      }
    });
  }
}

~~~

#### 3. bash

~~~
cd /testbed; cat shrinker-test/pom.xml; for f in $(find shrinker-test/src/main -name '*.java'); do echo "== $f"; sed -n '1,400p' $f; done; cat examples/android-proguard-example/*.cfg examples/android-proguard-example/README*; ls ~/.m2/repository/com/android/tools ~/.m2/repository/com/github/wvengen ~/.m2/repository/com/guardsquare; git log --stat -3 -- shrinker-test
~~~

**Result 3**

~~~
exit code 0, 0.4s
<?xml version="1.0" encoding="UTF-8"?>
<!--
  Copyright 2023 Google Inc.

  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.
-->
<project xmlns="http://maven.apache.org/POM/4.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson-parent</artifactId>
    <version>2.10.2-SNAPSHOT</version>
  </parent>

  <artifactId>shrinker-test</artifactId>

  <properties>
    <maven.compiler.release>8</maven.compiler.release>
  </properties>

  <pluginRepositories>
    <!-- R8 currently only exists in Google Maven repository -->
    <pluginRepository>
      <id>google</id>
      <url>https://maven.google.com</url>
    </pluginRepository>
  </pluginRepositories>

  <dependencies>
    <dependency>
      <groupId>com.google.code.gson</groupId>
      <artifactId>gson</artifactId>
      <version>${project.parent.version}</version>
    </dependency>

    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>com.google.truth</groupId>
      <artifactId>truth</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <pluginManagement>
      <plugins>
        <plugin>
          <groupId>com.github.siom79.japicmp</groupId>
          <artifactId>japicmp-maven-plugin</artifactId>
          <configuration>
            <!-- This module is not supposed to be consumed as library, so no need to check API -->
            <skip>true</skip>
          </configuration>
        </plugin>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-deploy-plugin</artifactId>
          <configuration>
            <!-- Not deployed -->
            <skip>true</skip>
          </configuration>
        </plugin>
      </plugins>
    </pluginManagement>

    <plugins>
      <!-- Process JAR with ProGuard -->
      <plugin>
        <groupId>com.github.wvengen</groupId>
        <artifactId>proguard-maven-plugin</artifactId>
        <version>2.6.0</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>proguard</goal>
            </goals>
          </execution>
        </executions>
        <configuration>
          <obfuscate>true</obfuscate>
          <proguardInclude>${project.basedir}/proguard.pro</proguardInclude>
          <options>
            <!-- Hacky solution to make ProGuard use the library rules file; only the Android plugin of ProGuard
              seems to consider it automatically at the moment, see https://github.com/Guardsquare/proguard/issues/337
              However, R8 defined further below always considers it automatically -->
            <option>-include</option><option>${project.basedir}/../gson/src/main/resources/META-INF/proguard/gson.pro</option>
          </options>
          <libs>
            <lib>${java.home}/jmods/java.base.jmod</lib>
            <!-- Used by Gson for optional SQL types support -->
            <lib>${java.home}/jmods/java.sql.jmod</lib>
            <!-- Used by transitive Error Prone annotations dependency -->
            <lib>${java.home}/jmods/java.compiler.jmod</lib>
          </libs>
          <!-- Include dependencies in the final JAR -->
          <includeDependencyInjar>true</includeDependencyInjar>
          <outjar>proguard-output.jar</outjar>
        </configuration>
      </plugin>

      <!-- Prepare a JAR with dependencies for R8 -->
      <!-- Once there is a proper R8 Maven plugin in the future, prefer that and provide
        dependencies as additional input JARs there instead of using the Shade plugin -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.5.0</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
            <configuration>
              <createDependencyReducedPom>false</createDependencyReducedPom>
              <!-- Replace the main JAR -->
              <shadedArtifactAttached>false</shadedArtifactAttached>
              <filters>
                <filter>
                  <artifact>*:*</artifact>
                  <excludes>
                    <!-- Ignore duplicate files in dependencies -->
                    <exclude>META-INF/MANIFEST.MF</exclude>
                  </excludes>
                </filter>
              </filters>
            </configuration>
          </execution>
        </executions>
      </plugin>

      <!-- Process JAR with R8; currently has no dedicated plugin so use Exec Maven Plugin instead -->
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.1.0</version>
        <executions>
          <execution>
            <id>r8</id>
            <phase>package</phase>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <!-- R8 runs as standalone JAR, does not need any of the project classes -->
              <addOutputToClasspath>false</addOutputToClasspath>
              <includeProjectDependencies>false</includeProjectDependencies>
              <!-- R8 is specifi
...[15730 characters omitted]...
` here to not refer to it anywhere in code
  }

  @Override
  public String toString() {
    return "ClassWithJsonAdapterAnnotation[f1=" + f1 + ", f2=" + f2 + ", f3=" + f3 + ", f4=" + f4 + "]";
  }

  static class Adapter extends TypeAdapter<DummyClass> {
    @Override
    public DummyClass read(JsonReader in) throws IOException {
      return new DummyClass("adapter-" + in.nextInt());
    }

    @Override
    public void write(JsonWriter out, DummyClass value) throws IOException {
      out.value("adapter-" + value);
    }
  }

  static class Factory implements TypeAdapterFactory {
    @Override
    public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {
      @SuppressWarnings("unchecked") // the code below is not type safe, but does not matter for this test
      TypeAdapter<T> r = (TypeAdapter<T>) new TypeAdapter<DummyClass>() {
        @Override
        public DummyClass read(JsonReader in) throws IOException {
          return new DummyClass("factory-" + in.nextInt());
        }

        @Override
        public void write(JsonWriter out, DummyClass value) throws IOException {
          out.value("factory-" + value.s);
        }
      };

      return r;
    }
  }

  static class Serializer implements JsonSerializer<DummyClass> {
    @Override
    public JsonElement serialize(DummyClass src, Type typeOfSrc, JsonSerializationContext context) {
      return new JsonPrimitive("serializer-" + src.s);
    }
  }

  static class Deserializer implements JsonDeserializer<DummyClass> {
    @Override
    public DummyClass deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context) throws JsonParseException {
      return new DummyClass("deserializer-" + json.getAsInt());
    }
  }

  // Use this separate class mainly to work around incorrect delegation behavior for JsonSerializer
  // and JsonDeserializer used with @JsonAdapter, see https://github.com/google/gson/issues/1783
  static class DummyClass {
    @SerializedName("s")
    String s;

    DummyClass(String s) {
      this.s = s;
    }

    @Override
    public String toString() {
      return s;
    }
  }
}
== shrinker-test/src/main/java/com/example/ClassWithAdapter.java
package com.example;

import com.google.gson.TypeAdapter;
import com.google.gson.annotations.JsonAdapter;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;

@JsonAdapter(ClassWithAdapter.Adapter.class)
public class ClassWithAdapter {
  static class Adapter extends TypeAdapter<ClassWithAdapter> {
    @Override
    public ClassWithAdapter read(JsonReader in) throws IOException {
      in.beginObject();
      String name = in.nextName();
      if (!name.equals("custom")) {
        throw new IllegalArgumentException("Unexpected name: " + name);
      }
      int i = in.nextInt();
      in.endObject();

      return new ClassWithAdapter(i);
    }

    @Override
    public void write(JsonWriter out, ClassWithAdapter value) throws IOException {
      out.beginObject();
      out.name("custom");
      out.value(value.i);
      out.endObject();
    }
  }

  public Integer i;

  public ClassWithAdapter(int i) {
    this.i = i;
  }

  @Override
  public String toString() {
    return "ClassWithAdapter[" + i + "]";
  }
}
== shrinker-test/src/main/java/com/example/GenericClasses.java
package com.example;

import com.google.gson.TypeAdapter;
import com.google.gson.annotations.JsonAdapter;
import com.google.gson.annotations.SerializedName;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;

public class GenericClasses {
  static class GenericClass<T> {
    @SerializedName("t")
    T t;

    @Override
    public String toString() {
      return "{t=" + t + "}";
    }
  }

  static class UsingGenericClass {
    @SerializedName("g")
    GenericClass<DummyClass> g;

    @Override
    public String toString() {
      return "{g=" + g + "}";
    }
  }

  static class GenericUsingGenericClass<T> {
    @SerializedName("g")
    GenericClass<T> g;

    @Override
    public String toString() {
      return "{g=" + g + "}";
    }
  }

  @JsonAdapter(DummyClass.Adapter.class)
  static class DummyClass {
    String s;

    DummyClass(String s) {
      this.s = s;
    }

    @Override
    public String toString() {
      return s;
    }

    static class Adapter extends TypeAdapter<DummyClass> {
      @Override
      public DummyClass read(JsonReader in) throws IOException {
        return new DummyClass("read-" + in.nextInt());
      }

      @Override
      public void write(JsonWriter out, DummyClass value) throws IOException {
        throw new UnsupportedOperationException();
      }
    }
  }
}
##---------------Begin: proguard configuration for Gson  ----------
# Gson uses generic type information stored in a class file when working with fields. Proguard
# removes such information by default, so configure it to keep all of it.
-keepattributes Signature

# For using GSON @Expose annotation
-keepattributes *Annotation*

# Gson specific classes
-dontwarn sun.misc.**
#-keep class com.google.gson.stream.** { *; }

# Application classes that will be serialized/deserialized over Gson
-keep class com.google.gson.examples.android.model.** { <fields>; }

# Prevent proguard from stripping interface information from TypeAdapter, TypeAdapterFactory,
# JsonSerializer, JsonDeserializer instances (so they can be used in @JsonAdapter)
-keep class * extends com.google.gson.TypeAdapter
-keep class * implements com.google.gson.TypeAdapterFactory
-keep class * implements com.google.gson.JsonSerializer
-keep class * implements com.google.gson.JsonDeserializer

# Prevent R8 from leaving Data object members always null
-keepclassmembers,allowobfuscation class * {
  @com.google.gson.annotations.SerializedName <fields>;
}

# Retain generic signatures of TypeToken and its subclasses with R8 version 3.0 and higher.
-keep,allowobfuscation,allowshrinking class com.google.gson.reflect.TypeToken
-keep,allowobfuscation,allowshrinking class * extends com.google.gson.reflect.TypeToken

##---------------End: proguard configuration for Gson  ----------
# android-proguard-example

Example Android project showing how to properly configure [ProGuard](https://www.guardsquare.com/proguard).
ProGuard is a tool for 'shrinking' and obfuscating compiled classes. It can rename methods and fields,
or remove them if they appear to be unused. This can cause issues for Gson which uses Java reflection to
access the fields of a class. It is necessary to configure ProGuard to make sure that Gson works correctly.

Also have a look at the [ProGuard manual](https://www.guardsquare.com/manual/configuration/usage#keepoverview)
and the [ProGuard Gson examples](https://www.guardsquare.com/manual/configuration/examples#gson) for more
details on how ProGuard can be configured.

The R8 code shrinker uses the same rule format as ProGuard, but there are differences between these two
tools. Have a look at R8's Compatibility FAQ, and especially at the [Gson section](https://r8.googlesource.com/r8/+/refs/heads/main/compatibility-faq.md#gson).

Note that newer Gson versions apply some of the rules shown in `proguard.cfg` automatically by default,
see the file [`gson/META-INF/proguard/gson.pro`](/gson/src/main/resources/META-INF/proguard/gson.pro) for
the Gson version you are using.
ls: cannot access '/root/.m2/repository/com/android/tools': No such file or directory
/root/.m2/repository/com/github/wvengen:
proguard-maven-plugin

/root/.m2/repository/com/guardsquare:
proguard-base
proguard-core
commit 5fa61b25b40571872d9e331c1bd1a9ef8c816e7b
Author: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
Date:   Mon Jun 19 08:44:18 2023 -0700

    Bump maven-shade-plugin from 3.4.1 to 3.5.0 (#2423)

    Bumps [maven-shade-plugin](https://github.com/apache/maven-shade-plugin) from 3.4.1 to 3.5.0.
    - [Release notes](https://github.com/apache/maven-shade-plugin/releases)
    - [Commits](https://github.com/apache/maven-shade-plugin/compare/maven-shade-plugin-3.4.1...maven-shade-plugin-3.5.0)

    ---
    updated-dependencies:
    - dependency-name: org.apache.maven.plugins:maven-shade-plugin
      dependency-type: direct:production
      update-type: version-update:semver-minor
    ...

    Signed-off-by: dependabot[bot] <[email removed]>
    Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
    Co-authored-by: Éamonn McManus <[email removed]>

 shrinker-test/pom.xml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

commit a80bc24e04d0747314bffcc5779a1412c86f6468
Author: [author removed]
Date:   Wed Jun 7 11:02:13 2023 -0700

    Rename `master` to `main` everywhere. (#2410)

 shrinker-test/pom.xml                                           | 2 +-
 shrinker-test/r8.pro                                            | 2 +-
 shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java | 2 +-
 3 files changed, 3 insertions(+), 3 deletions(-)

commit 144626ddd9e17fa18fcd2b3904ac8227cbbed8f6
Author: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
Date:   Wed Jun 7 08:16:59 2023 -0700

    Bump maven-failsafe-plugin from 3.1.0 to 3.1.2 (#2412)

    Bumps [maven-failsafe-plugin](https://github.com/apache/maven-surefire) from 3.1.0 to 3.1.2.
    - [Release notes](https://github.com/apache/maven-surefire/releases)
    - [Commits](https://github.com/apache/maven-surefire/compare/surefire-3.1.0...surefire-3.1.2)

    ---
    updated-dependencies:
    - dependency-name: org.apache.maven.plugins:maven-failsafe-plugin
      dependency-type: direct:production
      update-type: version-update:semver-patch
    ...

    Signed-off-by: dependabot[bot] <[email removed]>
    Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

 shrinker-test/pom.xml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

~~~

#### 4. bash

~~~
cd /testbed; sed -n 340,420p gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java; sed -n 17,80p gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java; sed -n 405,440p gson/src/test/java/com/google/gson/functional/Java17RecordTest.java; grep -rn "checkInstantiable\|can't be instantiated\|Register an InstanceCreator" --include=*.java --include=*.md . ; cat gson/src/main/java/com/google/gson/internal/UnsafeAllocator.java | sed -n 30,130p; java -version 2>&1
~~~

**Result 4**

~~~
exit code 0, 0.4s
        };
      } else if (ConcurrentMap.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new ConcurrentHashMap<>();
          }
        };
      } else if (SortedMap.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new TreeMap<>();
          }
        };
      } else if (type instanceof ParameterizedType && !String.class.isAssignableFrom(
          TypeToken.get(((ParameterizedType) type).getActualTypeArguments()[0]).getRawType())) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new LinkedHashMap<>();
          }
        };
      } else {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new LinkedTreeMap<>();
          }
        };
      }
    }

    return null;
  }

  private <T> ObjectConstructor<T> newUnsafeAllocator(final Class<? super T> rawType) {
    if (useJdkUnsafe) {
      return new ObjectConstructor<T>() {
        @Override public T construct() {
          try {
            @SuppressWarnings("unchecked")
            T newInstance = (T) UnsafeAllocator.INSTANCE.newInstance(rawType);
            return newInstance;
          } catch (Exception e) {
            throw new RuntimeException(("Unable to create instance of " + rawType + "."
                + " Registering an InstanceCreator or a TypeAdapter for this type, or adding a no-args"
                + " constructor may fix this problem."), e);
          }
        }
      };
    } else {
      String exceptionMessage = "Unable to create instance of " + rawType + "; usage of JDK Unsafe"
          + " is disabled. Registering an InstanceCreator or a TypeAdapter for this type, adding a no-args"
          + " constructor, or enabling usage of JDK Unsafe may fix this problem.";

      // Check if R8 removed all constructors
      if (rawType.getDeclaredConstructors().length == 0) {
        // R8 with Unsafe disabled might not be common enough to warrant a separate Troubleshooting Guide entry
        exceptionMessage += " Or adjust your R8 configuration to keep the no-args constructor of the class.";
      }

      // Explicit final variable to allow usage in the anonymous class below
      final String exceptionMessageF = exceptionMessage;

      return new ObjectConstructor<T>() {
        @Override public T construct() {
          throw new JsonIOException(exceptionMessageF);
        }
      };
    }
  }

  @Override public String toString() {
    return instanceCreators.toString();
  }
}
package com.google.gson.internal;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.gson.InstanceCreator;
import com.google.gson.ReflectionAccessFilter;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.Collections;
import org.junit.Test;

public class ConstructorConstructorTest {
  private ConstructorConstructor constructorConstructor = new ConstructorConstructor(
      Collections.<Type, InstanceCreator<?>>emptyMap(), true,
      Collections.<ReflectionAccessFilter>emptyList()
  );

  private abstract static class AbstractClass {
    @SuppressWarnings("unused")
    public AbstractClass() { }
  }
  private interface Interface { }

  /**
   * Verify that ConstructorConstructor does not try to invoke no-arg constructor
   * of abstract class.
   */
  @Test
  public void testGet_AbstractClassNoArgConstructor() {
    ObjectConstructor<AbstractClass> constructor = constructorConstructor.get(TypeToken.get(AbstractClass.class));
    try {
      constructor.construct();
      fail("Expected exception");
    } catch (RuntimeException exception) {
      assertThat(exception).hasMessageThat().isEqualTo("Abstract classes can't be instantiated! "
          + "Register an InstanceCreator or a TypeAdapter for this type. "
          + "Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass");
    }
  }

  @Test
  public void testGet_Interface() {
    ObjectConstructor<Interface> constructor = constructorConstructor.get(TypeToken.get(Interface.class));
    try {
      constructor.construct();
      fail("Expected exception");
    } catch (RuntimeException exception) {
      assertThat(exception).hasMessageThat().isEqualTo("Interfaces can't be instantiated! "
          + "Register an InstanceCreator or a TypeAdapter for this type. "
          + "Interface name: com.google.gson.internal.ConstructorConstructorTest$Interface");
    }
  }
}
            .isEqualTo("Constructor 'com.google.gson.functional.Java17RecordTest$PrivateRecord(int)' is not accessible and"
                + " ReflectionAccessFilter does not permit making it accessible. Register a TypeAdapter for the declaring"
                + " type, adjust the access filter or increase the visibility of the element and its declaring type.");

    assertThat(gson.toJson(new PublicRecord(1))).isEqualTo("{\"i\":1}");
    assertThat(gson.fromJson("{\"i\":2}", PublicRecord.class)).isEqualTo(new PublicRecord(2));
  }

  @SuppressWarnings("unused")
  private record PrivateRecord(int i) {}
  @SuppressWarnings("unused")
  public record PublicRecord(int i) {}

  /**
   * Tests behavior when {@code java.lang.Record} is used as type for serialization
   * and deserialization.
   */
  @Test
  public void testRecordBaseClass() {
    record LocalRecord(int i) {}

    assertThat(gson.toJson(new LocalRecord(1), Record.class)).isEqualTo("{}");

    var exception = assertThrows(JsonIOException.class, () -> gson.fromJson("{}", Record.class));
    assertThat(exception).hasMessageThat()
            .isEqualTo("Abstract classes can't be instantiated! Register an InstanceCreator or a TypeAdapter for"
                + " this type. Class name: java.lang.Record");
  }
}
./gson/src/main/java/com/google/gson/internal/UnsafeAllocator.java:39:    String exceptionMessage = ConstructorConstructor.checkInstantiable(c);
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:70:  static String checkInstantiable(Class<?> c) {
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:73:      return "Interfaces can't be instantiated! Register an InstanceCreator"
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:80:        return "Abstract classes can't be instantiated! Adjust the R8 configuration or register"
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:85:      return "Abstract classes can't be instantiated! Register an InstanceCreator"
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:140:    final String exceptionMessage = checkInstantiable(rawType);
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:156:          + " does not permit using reflection or Unsafe. Register an InstanceCreator or a TypeAdapter"
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:232:          + " it accessible. Register an InstanceCreator or a TypeAdapter for this type, change"
./gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java:52:      assertThat(exception).hasMessageThat().isEqualTo("Abstract classes can't be instantiated! "
./gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java:53:          + "Register an InstanceCreator or a TypeAdapter for this type. "
./gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java:65:      assertThat(exception).hasMessageThat().isEqualTo("Interfaces can't be instantiated! "
./gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java:66:          + "Register an InstanceCreator or a TypeAdapter for this type. "
./gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:430:            .isEqualTo("Abstract classes can't be instantiated! Register an InstanceCreator or a TypeAdapter for"
./gson/src/test/java/com/google/gson/functional/ReflectionAccessFilterTest.java:310:        + " ReflectionAccessFilter does not permit using reflection or Unsafe. Register an InstanceCreator"
./gson/src/test/java/com/google/gson/functional/ReflectionAccessFilterTest.java:425:      assertThat(expected).hasMessageThat().isEqualTo("Interfaces can't be instantiated! Register an InstanceCreator or a TypeAdapter for"
./shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java:195:            "Abstract classes can't be instantiated! Adjust the R8 configuration or register an InstanceCreator"
./Troubleshooting.md:312:## <a id="r8-abstract-class"></a> `JsonIOException`: 'Abstract classes can't be instantiated!' (R8)
./Troubleshooting.md:314:**Symptom:** A `JsonIOException` with the message 'Abstract classes can't be instantiated!' is thrown; the class mentioned in the exception message is not actually `abstract` in your source code, and you are using the code shrinking tool R8 (Android app builds normally have this configured by default).
public abstract class UnsafeAllocator {
  public abstract <T> T newInstance(Class<T> c) throws Exception;

  /**
   * Asserts that the class is instantiable. This check should have already occurred
   * in {@link ConstructorConstructor}; this check here acts as safeguard since trying
   * to use Unsafe for non-instantiable classes might crash the JVM on some devices.
   */
  private static void assertInstantiable(Class<?> c) {
    String exceptionMessage = ConstructorConstructor.checkInstantiable(c);
    if (exceptionMessage != null) {
      throw new AssertionError("UnsafeAllocator is used for non-instantiable type: " + exceptionMessage);
    }
  }

  public static final UnsafeAllocator INSTANCE = create();

  private static UnsafeAllocator create() {
    // try JVM
    // public class Unsafe {
    //   public Object allocateInstance(Class<?> type);
    // }
    try {
      Class<?> unsafeClass = Class.forName("sun.misc.Unsafe");
      Field f = unsafeClass.getDeclaredField("theUnsafe");
      f.setAccessible(true);
      final Object unsafe = f.get(null);
      final Method allocateInstance = unsafeClass.getMethod("allocateInstance", Class.class);
      return new UnsafeAllocator() {
        @Override
        @SuppressWarnings("unchecked")
        public <T> T newInstance(Class<T> c) throws Exception {
          assertInstantiable(c);
          return (T) allocateInstance.invoke(unsafe, c);
        }
      };
    } catch (Exception ignored) {
      // OK: try the next way
    }

    // try dalvikvm, post-gingerbread
    // public class ObjectStreamClass {
    //   private static native int getConstructorId(Class<?> c);
    //   private static native Object newInstance(Class<?> instantiationClass, int methodId);
    // }
    try {
      Method getConstructorId = ObjectStreamClass.class
          .getDeclaredMethod("getConstructorId", Class.class);
      getConstructorId.setAccessible(true);
      final int constructorId = (Integer) getConstructorId.invoke(null, Object.class);
      final Method newInstance = ObjectStreamClass.class
          .getDeclaredMethod("newInstance", Class.class, int.class);
      newInstance.setAccessible(true);
      return new UnsafeAllocator() {
        @Override
        @SuppressWarnings("unchecked")
        public <T> T newInstance(Class<T> c) throws Exception {
          assertInstantiable(c);
          return (T) newInstance.invoke(null, c, constructorId);
        }
      };
    } catch (Exception ignored) {
      // OK: try the next way
    }

    // try dalvikvm, pre-gingerbread
    // public class ObjectInputStream {
    //   private static native Object newInstance(
    //     Class<?> instantiationClass, Class<?> constructorClass);
    // }
    try {
      final Method newInstance = ObjectInputStream.class
          .getDeclaredMethod("newInstance", Class.class, Class.class);
      newInstance.setAccessible(true);
      return new UnsafeAllocator() {
        @Override
        @SuppressWarnings("unchecked")
        public <T> T newInstance(Class<T> c) throws Exception {
          assertInstantiable(c);
          return (T) newInstance.invoke(null, c, Object.class);
        }
      };
    } catch (Exception ignored) {
      // OK: try the next way
    }

    // give up
    return new UnsafeAllocator() {
      @Override
      public <T> T newInstance(Class<T> c) {
        throw new UnsupportedOperationException("Cannot allocate " + c + ". Usage of JDK sun.misc.Unsafe is enabled, "
            + "but it could not be used. Make sure your runtime is configured correctly.");
      }
    };
  }
}
openjdk version "11.0.28" 2025-07-15 LTS
OpenJDK Runtime Environment Corretto-11.0.28.6.1 (build 11.0.28+6-LTS)
OpenJDK 64-Bit Server VM Corretto-11.0.28.6.1 (build 11.0.28+6-LTS, mixed mode)

~~~

#### 5. bash

~~~
cd /testbed; cat shrinker-test/proguard.pro shrinker-test/r8.pro; sed -n 190,260p shrinker-test/pom.xml; cat shrinker-test/src/main/java/com/example/DefaultConstructorMain.java; find / -name "*r8*" -not -path "/proc/*" -not -path "/sys/*" 2>/dev/null | head; find ~/.m2 -name "proguard*.jar" -o -name "maven-shade*.jar" -o -name "failsafe*.jar" -o -name "exec-maven*.jar"; ls shrinker-test/target
~~~

#### 6. bash

~~~
cd /testbed; for f in Main ClassWithDefaultConstructor ClassWithNamedFields ClassWithSerializedName ClassWithExposeAnnotation ClassWithVersionAnnotations; do echo "== $f"; cat shrinker-test/src/main/java/com/example/$f.java; done; grep -n "R8\|ProGuard" *.md; git log -S"r8-abstract" --stat --oneline
~~~

**Result 5**

~~~
exit code 0, 1.5s
### Common rules for ProGuard and R8
### Should only contains rules needed specifically for the integration test;
### any general rules which are relevant for all users should not be here but in `META-INF/proguard` of Gson

-allowaccessmodification

# On Windows mixed case class names might cause problems
-dontusemixedcaseclassnames

# Ignore notes about duplicate JDK classes
-dontnote module-info,jdk.internal.**


# Keep test entrypoints
-keep class com.example.Main {
  public static void runTests(...);
}
-keep class com.example.DefaultConstructorMain {
  public static java.lang.String runTest();
  public static java.lang.String runTestNoJdkUnsafe();
}


### Test data setup

# Keep fields without annotations which should be preserved
-keepclassmembers class com.example.ClassWithNamedFields {
  !transient <fields>;
}
# Extend the ProGuard rules
-include proguard.pro

### The following rules are needed for R8 in "full mode", which performs more aggressive optimizations than ProGuard
### See https://r8.googlesource.com/r8/+/refs/heads/main/compatibility-faq.md#r8-full-mode

# Keep the no-args constructor of deserialized classes
-keepclassmembers class com.example.ClassWithDefaultConstructor {
  <init>();
}
-keepclassmembers class com.example.GenericClasses$GenericClass {
  <init>();
}
-keepclassmembers class com.example.GenericClasses$UsingGenericClass {
  <init>();
}
-keepclassmembers class com.example.GenericClasses$GenericUsingGenericClass {
  <init>();
}

# For classes with generic type parameter R8 in "full mode" requires to have a keep rule to
# preserve the generic signature
-keep,allowshrinking,allowoptimization,allowobfuscation,allowaccessmodification class com.example.GenericClasses$GenericClass
-keep,allowshrinking,allowoptimization,allowobfuscation,allowaccessmodification class com.example.GenericClasses$GenericUsingGenericClass

# Don't obfuscate class name, to check it in exception message
-keep,allowshrinking,allowoptimization class com.example.DefaultConstructorMain$TestClass
# This rule has the side-effect that R8 still removes the no-args constructor, but does not make the class abstract
-keep class com.example.DefaultConstructorMain$TestClassNotAbstract {
  @com.google.gson.annotations.SerializedName <fields>;
}

# Keep enum constants which are not explicitly used in code
-keep class com.example.EnumClass {
  ** SECOND;
}
        </executions>
        <dependencies>
          <dependency>
            <!-- R8 dependency used above -->
            <groupId>com.android.tools</groupId>
            <artifactId>r8</artifactId>
            <version>8.0.40</version>
          </dependency>
        </dependencies>
      </plugin>


      <!-- Run integration tests to verify shrunken JAR behavior -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-failsafe-plugin</artifactId>
        <version>3.1.2</version>
        <executions>
          <execution>
            <goals>
              <goal>integration-test</goal>
              <goal>verify</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
package com.example;

import static com.example.TestExecutor.same;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.annotations.SerializedName;

public class DefaultConstructorMain {
  static class TestClass {
    @SerializedName("s")
    public String s;
  }

  // R8 rule for this class still removes no-args constructor, but doesn't make class abstract
  static class TestClassNotAbstract {
    @SerializedName("s")
    public String s;
  }

  /**
   * Main entrypoint, called by {@code ShrinkingIT.testDefaultConstructor()}.
   */
  public static String runTest() {
    TestClass deserialized = new Gson().fromJson("{\"s\":\"value\"}", same(TestClass.class));
    return deserialized.s;
  }

  /**
   * Main entrypoint, called by {@code ShrinkingIT.testDefaultConstructorNoJdkUnsafe()}.
   */
  public static String runTestNoJdkUnsafe() {
    Gson gson = new GsonBuilder().disableJdkUnsafe().create();
    TestClassNotAbstract deserialized = gson.fromJson("{\"s\": \"value\"}", same(TestClassNotAbstract.class));
    return deserialized.s;
  }
}
/testbed/shrinker-test/r8.pro
/root/.m2/repository/com/github/wvengen/proguard-maven-plugin/2.6.0/proguard-maven-plugin-2.6.0.jar
/root/.m2/repository/com/guardsquare/proguard-core/9.0.1/proguard-core-9.0.1.jar
/root/.m2/repository/com/guardsquare/proguard-base/7.2.2/proguard-base-7.2.2.jar
classes
generated-sources
generated-test-sources
maven-status
test-classes

~~~

**Result 6**

~~~
exit code 0, 0.4s
== Main
package com.example;

import static com.example.TestExecutor.same;

import com.example.GenericClasses.DummyClass;
import com.example.GenericClasses.GenericClass;
import com.example.GenericClasses.GenericUsingGenericClass;
import com.example.GenericClasses.UsingGenericClass;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.reflect.TypeToken;
import java.util.Arrays;
import java.util.List;
import java.util.function.BiConsumer;
import java.util.function.Supplier;

public class Main {
  /**
   * Main entrypoint, called by {@code ShrinkingIT.test()}.
   *
   * <p>To be safe let all tests put their output to the consumer and let integration test verify it;
   * don't perform any relevant assertions in this code because code shrinkers could affect it.
   *
   * @param outputConsumer consumes the test output: {@code name, content} pairs
   */
  public static void runTests(BiConsumer<String, String> outputConsumer) {
    // Create the TypeToken instances on demand because creation of them can fail when
    // generic signatures were erased
    testTypeTokenWriteRead(outputConsumer, "anonymous", () -> new TypeToken<List<ClassWithAdapter>>() {});
    testTypeTokenWriteRead(outputConsumer, "manual", () -> TypeToken.getParameterized(List.class, ClassWithAdapter.class));

    testNamedFields(outputConsumer);
    testSerializedName(outputConsumer);

    testNoJdkUnsafe(outputConsumer);

    testEnum(outputConsumer);
    testEnumSerializedName(outputConsumer);

    testExposeAnnotation(outputConsumer);
    testVersionAnnotations(outputConsumer);
    testJsonAdapterAnnotation(outputConsumer);

    testGenericClasses(outputConsumer);
  }

  private static void testTypeTokenWriteRead(BiConsumer<String, String> outputConsumer, String description, Supplier<TypeToken<?>> typeTokenSupplier) {
    Gson gson = new GsonBuilder().setPrettyPrinting().create();

    TestExecutor.run(outputConsumer, "Write: TypeToken " + description,
        () -> gson.toJson(Arrays.asList(new ClassWithAdapter(1)), typeTokenSupplier.get().getType()));
    TestExecutor.run(outputConsumer, "Read: TypeToken " + description, () -> {
      Object deserialized = gson.fromJson("[{\"custom\": 3}]", typeTokenSupplier.get());
      return deserialized.toString();
    });
  }

  /**
   * Calls {@link Gson#toJson}, but (hopefully) in a way which prevents code shrinkers
   * from understanding that reflection is used for {@code obj}.
   */
  private static String toJson(Gson gson, Object obj) {
    return gson.toJson(same(obj));
  }

  /**
   * Calls {@link Gson#fromJson}, but (hopefully) in a way which prevents code shrinkers
   * from understanding that reflection is used for {@code c}.
   */
  private static <T> T fromJson(Gson gson, String json, Class<T> c) {
    return gson.fromJson(json, same(c));
  }

  private static void testNamedFields(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().setPrettyPrinting().create();
    TestExecutor.run(outputConsumer, "Write: Named fields", () -> toJson(gson, new ClassWithNamedFields(2)));
    TestExecutor.run(outputConsumer, "Read: Named fields", () -> {
      ClassWithNamedFields deserialized = fromJson(gson, "{\"myField\": 3}", ClassWithNamedFields.class);
      return Integer.toString(deserialized.myField);
    });
  }

  private static void testSerializedName(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().setPrettyPrinting().create();
    TestExecutor.run(outputConsumer, "Write: SerializedName", () -> toJson(gson, new ClassWithSerializedName(2)));
    TestExecutor.run(outputConsumer, "Read: SerializedName", () -> {
      ClassWithSerializedName deserialized = fromJson(gson, "{\"myField\": 3}", ClassWithSerializedName.class);
      return Integer.toString(deserialized.i);
    });
  }

  private static void testNoJdkUnsafe(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().disableJdkUnsafe().create();
    TestExecutor.run(outputConsumer, "Read: No JDK Unsafe; initial constructor value", () -> {
      ClassWithDefaultConstructor deserialized = fromJson(gson, "{}", ClassWithDefaultConstructor.class);
      return Integer.toString(deserialized.i);
    });
    TestExecutor.run(outputConsumer, "Read: No JDK Unsafe; custom value", () -> {
      ClassWithDefaultConstructor deserialized = fromJson(gson, "{\"myField\": 3}", ClassWithDefaultConstructor.class);
      return Integer.toString(deserialized.i);
    });
  }

  private static void testEnum(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().setPrettyPrinting().create();
    TestExecutor.run(outputConsumer, "Write: Enum", () -> toJson(gson, EnumClass.FIRST));
    TestExecutor.run(outputConsumer, "Read: Enum", () -> fromJson(gson, "\"SECOND\"", EnumClass.class).toString());
  }

  private static void testEnumSerializedName(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().setPrettyPrinting().create();
    TestExecutor.run(outputConsumer, "Write: Enum SerializedName",
        () -> toJson(gson, EnumClassWithSerializedName.FIRST));
    TestExecutor.run(outputConsumer, "Read: Enum SerializedName",
        () -> fromJson(gson, "\"two\"", EnumClassWithSerializedName.class).toString());
  }

  private static void testExposeAnnotation(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().excludeFieldsWithoutExposeAnnotation().create();
    TestExecutor.run(outputConsumer, "Write: @Expose", () -> toJson(gson, new ClassWithExposeAnnotation()));
  }

  private static void testVersionAnnotations(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().setVersion(1).create();
    TestExecutor.run(outputConsumer, "Write: Version annotations", () -> toJson(gson, new ClassWithVersionAnnotations()));
  }

  private static void testJsonAdapterAnnotation(BiConsumer<String, String> outputConsumer) {
    Gson gson = new GsonBuilder().setPrettyPrinting().create();
    TestExecutor.run(outputConsumer, "Write: JsonAdapter on fields", () -> toJson(gson, new ClassWithJsonAdapterAnnotation(1, 2, 3, 4)));

    String json = "{\"f1\": 1, \"f2\": 2, \"f3\": {\"s\": \"3\"}, \"f4\": 4}";
    TestExecutor.run(outputConsumer, "Read: JsonAdapter on fields", () -> fromJson(gson, json, ClassWithJsonAdapterAnnotation.class).toString());
  }

  private static void testGenericClasses(BiConsumer<String, String> outputConsumer) {
    Gson gson = new Gson();
    TestExecutor.run(outputConsumer, "Read: Generic TypeToken", () -> gson.fromJson("{\"t\": 1}", new TypeToken<GenericClass<DummyClass>>() {}).toString());
    TestExecutor.run(outputConsumer, "Read: Using Generic", () -> fromJson(gson, "{\"g\": {\"t\": 1}}", UsingGenericClass.class).toString());
    TestExecutor.run(outputConsumer, "Read: Using Generic TypeToken", () -> gson.fromJson("{\"g\": {\"t\": 1}}", new TypeToken<GenericUsingGenericClass<DummyClass>>() {}).toString());
  }
}
== ClassWithDefaultConstructor
package com.example;

import com.google.gson.annotations.SerializedName;

public class ClassWithDefaultConstructor {
  @SerializedName("myField")
  public int i;

  public ClassWithDefaultConstructor() {
    i = -3;
  }
}
== ClassWithNamedFields
package com.example;

public class ClassWithNamedFields {
  public int myField;
  public short notAccessedField = -1;

  public ClassWithNamedFields(int i) {
    myField = i;
  }
}
== ClassWithSerializedName
package com.example;

import com.google.gson.annotations.SerializedName;

public class ClassWithSerializedName {
  @SerializedName("myField")
  public int i;

  @SerializedName("notAccessed")
  public short notAccessedField = -1;

  public ClassWithSerializedName(int i) {
    this.i = i;
  }
}
== ClassWithExposeAnnotation
package com.example;

import com.google.gson.annotations.Expose;

/**
 * Uses {@link Expose} annotation.
 */
public class ClassWithExposeAnnotation {
  @Expose
  int i;

  int i2;
}
== ClassWithVersionAnnotations
package com.example;

import com.google.gson.annotations.Since;
import com.google.gson.annotations.Until;

/**
 * Uses {@link Since} and {@link Until} annotations.
 */
public class ClassWithVersionAnnotations {
  @Since(1)
  int i1;

  @Until(1) // will be ignored with GsonBuilder.setVersion(1)
  int i2;

  @Since(2) // will be ignored with GsonBuilder.setVersion(1)
  int i3;

  @Until(2)
  int i4;
}
CHANGELOG.md:80:* `EnumTypeAdapter` now works better when ProGuard has obfuscated enum fields (https://github.com/google/gson/pull/1495).
Troubleshooting.md:61:**Reason:** You probably have not configured ProGuard / R8 correctly
Troubleshooting.md:63:**Solution:** Make sure you have configured ProGuard / R8 correctly to preserve the names of your fields. See the [Android example](examples/android-proguard-example/README.md) for more information.
Troubleshooting.md:69:**Reason:** You probably have not configured ProGuard / R8 correctly; probably the fields names are being obfuscated and their naming changed between the versions of your app
Troubleshooting.md:71:**Solution:** Make sure you have configured ProGuard / R8 correctly to preserve the names of your fields. See the [Android example](examples/android-proguard-example/README.md) for more information.
Troubleshooting.md:75:Normally ProGuard and R8 produce a mapping file, this makes it easier to find out the obfuscated field names instead of having to find them out through trial and error or other means. See the [Android Studio user guide](https://developer.android.com/studio/build/shrink-code.html#retracing) for more information.
Troubleshooting.md:211:**Reason:** Gson by default omits JSON null from the output (or: ProGuard / R8 is not configured correctly and removed unused fields)
Troubleshooting.md:247:- Or, you are using a code shrinking tool such as ProGuard or R8 which removed methods from Gson
Troubleshooting.md:249:**Solution:** First disable any code shrinking tools such as ProGuard or R8 and check if the issue persists. If not, you have to tweak the configuration of that tool to not modify Gson classes. Otherwise verify that the Gson JAR on your classpath is the same you are compiling against, and that there is only one Gson JAR on your classpath. See [this Stack Overflow question](https://stackoverflow.com/q/227486) to find out where a class is loaded from. For example, for debugging you could include the following code:
Troubleshooting.md:293:- You are using a code shrinking tool such as ProGuard or R8 (Android app builds normally have this enabled by default) but have not configured it correctly for usage with Gson.
Troubleshooting.md:295:**Solution:** When you are using a code shrinking tool such as ProGuard or R8 you have to adjust your configuration to include the following rules:
Troubleshooting.md:312:## <a id="r8-abstract-class"></a> `JsonIOException`: 'Abstract classes can't be instantiated!' (R8)
Troubleshooting.md:314:**Symptom:** A `JsonIOException` with the message 'Abstract classes can't be instantiated!' is thrown; the class mentioned in the exception message is not actually `abstract` in your source code, and you are using the code shrinking tool R8 (Android app builds normally have this configured by default).
Troubleshooting.md:316:**Reason:** The code shrinking tool R8 performs optimizations where it removes the no-args constructor from a class and makes the class `abstract`. Due to this Gson cannot create an instance of the class.
Troubleshooting.md:318:**Solution:** Make sure the class has a no-args constructor, then adjust your R8 configuration file to keep the constructor of the class. For example:
Troubleshooting.md:329:Note: If the class which you are trying to deserialize is actually abstract, then this exception is probably unrelated to R8 and you will have to implement a custom [`InstanceCreator`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/InstanceCreator.html) or [`TypeAdapter`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/TypeAdapter.html) which creates an instance of a non-abstract subclass of the class.
43396e45 Add ProGuard / R8 integration tests & add default ProGuard rules (#2397)
 Troubleshooting.md                                 |  46 +++++
 .../gson/internal/ConstructorConstructor.java      |  54 +++--
 .../test/java/com/google/gson/it/ShrinkingIT.java  | 223 +++++++++++++++++++++
 3 files changed, 305 insertions(+), 18 deletions(-)

~~~

**Assistant**

~~~
Neither R8 nor the failsafe plugin is available offline, but ProGuard is. I'll write the tests first.
~~~

#### 7. bash

~~~
cd /testbed; cat shrinker-test/src/main/java/com/example/TestExecutor.java; ls ~/.m2/repository/com/guardsquare/*/* ; cat ~/.m2/repository/com/guardsquare/proguard-base/7.2.2/*.pom | grep -A6 "<dependency>"; find ~/.m2 -name "kotlin-stdlib*.jar" -o -name "log4j-*.jar" -o -name "truth-1*.jar" -o -name "junit-4*.jar" -o -name "gson-2*.jar" -o -name "kotlinx-metadata*.jar" -o -name "guava-3*.jar" -o -name "hamcrest*.jar"; ls /usr/lib/jvm; sed -n 95,190p shrinker-test/pom.xml; grep -n "setFieldNam\|disableJdkUnsafe" -B28 gson/src/main/java/com/google/gson/GsonBuilder.java | grep -n "Unsafe"
~~~

**Result 7**

~~~
exit code 0, 0.3s
package com.example;

import java.util.Optional;
import java.util.function.BiConsumer;
import java.util.function.Supplier;

public class TestExecutor {
  /**
   * Helper method for running individual tests. In case of an exception wraps it and
   * includes the {@code name} of the test to make debugging issues with the obfuscated
   * JARs a bit easier.
   */
  public static void run(BiConsumer<String, String> outputConsumer, String name, Supplier<String> resultSupplier) {
    String result;
    try {
      result = resultSupplier.get();
    } catch (Throwable t) {
      throw new RuntimeException("Test failed: " + name, t);
    }
    outputConsumer.accept(name, result);
  }

  /**
   * Returns {@code t}, but in a way which (hopefully) prevents code shrinkers from
   * simplifying this.
   */
  public static <T> T same(T t) {
    // This is essentially `return t`, but contains some redundant code to try
    // prevent the code shrinkers from simplifying this
    return Optional.of(t)
        .map(v -> Optional.of(v).get())
        .orElseThrow(() -> new AssertionError("unreachable"));
  }
}
/root/.m2/repository/com/guardsquare/proguard-base/7.2.2:
_remote.repositories
proguard-base-7.2.2.jar
proguard-base-7.2.2.jar.sha1
proguard-base-7.2.2.pom
proguard-base-7.2.2.pom.sha1

/root/.m2/repository/com/guardsquare/proguard-core/9.0.1:
_remote.repositories
proguard-core-9.0.1.jar
proguard-core-9.0.1.jar.sha1
proguard-core-9.0.1.pom
proguard-core-9.0.1.pom.sha1
    <dependency>
      <groupId>com.guardsquare</groupId>
      <artifactId>proguard-core</artifactId>
      <version>9.0.1</version>
      <scope>compile</scope>
    </dependency>
    <dependency>
      <groupId>org.jetbrains.kotlin</groupId>
      <artifactId>kotlin-stdlib-jdk8</artifactId>
      <version>1.6.10</version>
      <scope>compile</scope>
    </dependency>
    <dependency>
      <groupId>com.google.code.gson</groupId>
      <artifactId>gson</artifactId>
      <version>2.8.5</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-api</artifactId>
      <version>2.17.1</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-core</artifactId>
      <version>2.17.1</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.json</groupId>
      <artifactId>json</artifactId>
      <version>20211205</version>
      <scope>runtime</scope>
    </dependency>
  </dependencies>
/root/.m2/repository/junit/junit/4.13.2/junit-4.13.2.jar
/root/.m2/repository/com/google/code/gson/gson/2.8.5/gson-2.8.5.jar
/root/.m2/repository/com/google/guava/guava/30.1.1-jre/guava-30.1.1-jre.jar
/root/.m2/repository/com/google/guava/guava/31.1-jre/guava-31.1-jre.jar
/root/.m2/repository/com/google/guava/guava/32.0.1-android/guava-32.0.1-android.jar
/root/.m2/repository/com/google/guava/guava/32.0.1-jre/guava-32.0.1-jre.jar
/root/.m2/repository/com/google/truth/truth/1.1.5/truth-1.1.5.jar
/root/.m2/repository/org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar
/root/.m2/repository/org/jetbrains/kotlinx/kotlinx-metadata-jvm/0.4.1/kotlinx-metadata-jvm-0.4.1.jar
/root/.m2/repository/org/jetbrains/kotlin/kotlin-stdlib-jdk8/1.6.10/kotlin-stdlib-jdk8-1.6.10.jar
/root/.m2/repository/org/jetbrains/kotlin/kotlin-stdlib-common/1.6.10/kotlin-stdlib-common-1.6.10.jar
/root/.m2/repository/org/jetbrains/kotlin/kotlin-stdlib/1.6.10/kotlin-stdlib-1.6.10.jar
/root/.m2/repository/org/jetbrains/kotlin/kotlin-stdlib-jdk7/1.6.10/kotlin-stdlib-jdk7-1.6.10.jar
/root/.m2/repository/org/apache/logging/log4j/log4j-core/2.17.1/log4j-core-2.17.1.jar
/root/.m2/repository/org/apache/logging/log4j/log4j-api/2.17.1/log4j-api-2.17.1.jar
java
java-1.8.0
java-1.8.0-amazon-corretto.x86_64
java-1.8.0-openjdk
java-11
java-11-amazon-corretto
java-11-amazon-corretto.x86_64
java-11-openjdk
java-17
java-17-amazon-corretto.x86_64
java-17-openjdk
jre
jre-1.8.0
jre-1.8.0-openjdk
jre-11
jre-11-openjdk
jre-17
jre-17-openjdk
          </execution>
        </executions>
        <configuration>
          <obfuscate>true</obfuscate>
          <proguardInclude>${project.basedir}/proguard.pro</proguardInclude>
          <options>
            <!-- Hacky solution to make ProGuard use the library rules file; only the Android plugin of ProGuard
              seems to consider it automatically at the moment, see https://github.com/Guardsquare/proguard/issues/337
              However, R8 defined further below always considers it automatically -->
            <option>-include</option><option>${project.basedir}/../gson/src/main/resources/META-INF/proguard/gson.pro</option>
          </options>
          <libs>
            <lib>${java.home}/jmods/java.base.jmod</lib>
            <!-- Used by Gson for optional SQL types support -->
            <lib>${java.home}/jmods/java.sql.jmod</lib>
            <!-- Used by transitive Error Prone annotations dependency -->
            <lib>${java.home}/jmods/java.compiler.jmod</lib>
          </libs>
          <!-- Include dependencies in the final JAR -->
          <includeDependencyInjar>true</includeDependencyInjar>
          <outjar>proguard-output.jar</outjar>
        </configuration>
      </plugin>

      <!-- Prepare a JAR with dependencies for R8 -->
      <!-- Once there is a proper R8 Maven plugin in the future, prefer that and provide
        dependencies as additional input JARs there instead of using the Shade plugin -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.5.0</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
            <configuration>
              <createDependencyReducedPom>false</createDependencyReducedPom>
              <!-- Replace the main JAR -->
              <shadedArtifactAttached>false</shadedArtifactAttached>
              <filters>
                <filter>
                  <artifact>*:*</artifact>
                  <excludes>
                    <!-- Ignore duplicate files in dependencies -->
                    <exclude>META-INF/MANIFEST.MF</exclude>
                  </excludes>
                </filter>
              </filters>
            </configuration>
          </execution>
        </executions>
      </plugin>

      <!-- Process JAR with R8; currently has no dedicated plugin so use Exec Maven Plugin instead -->
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.1.0</version>
        <executions>
          <execution>
            <id>r8</id>
            <phase>package</phase>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <!-- R8 runs as standalone JAR, does not need any of the project classes -->
              <addOutputToClasspath>false</addOutputToClasspath>
              <includeProjectDependencies>false</includeProjectDependencies>
              <!-- R8 is specified as plugin dependency, see further below -->
              <includePluginDependencies>true</includePluginDependencies>
              <executableDependency>
                <!-- Uses R8 dependency declared below -->
                <groupId>com.android.tools</groupId>
                <artifactId>r8</artifactId>
              </executableDependency>
              <!-- See https://r8.googlesource.com/r8/+/refs/heads/main/README.md#running-r8 -->
              <!-- Without `pg-compat` argument this acts like "full mode", see
                https://r8.googlesource.com/r8/+/refs/heads/main/compatibility-faq.md#r8-full-mode -->
              <mainClass>com.android.tools.r8.R8</mainClass>
              <arguments>
                <argument>--release</argument>
                <!-- Produce Java class files instead of Android DEX files -->
                <argument>--classfile</argument>
                <argument>--lib</argument><argument>${java.home}</argument>
                <argument>--pg-conf</argument><argument>${project.basedir}/r8.pro</argument>
                <!-- Create mapping file to make debugging test failures easier -->
                <argument>--pg-map-output</argument><argument>${project.build.directory}/r8_map.txt</argument>
                <argument>--output</argument><argument>${project.build.directory}/r8-output.jar</argument>
                <argument>${project.build.directory}/${project.build.finalName}.jar</argument>
              </arguments>
            </configuration>
          </execution>
        </executions>
59:330:   * enclosing instance. Deserialization might not be possible at all when {@link #disableJdkUnsafe()}
123:741-   * Disables usage of JDK's {@code sun.misc.Unsafe}.
125:743-   * <p>By default Gson uses {@code Unsafe} to create instances of classes which don't have
126:744-   * a no-args constructor. However, {@code Unsafe} might not be available for all Java
127:745-   * runtimes. For example Android does not provide {@code Unsafe}, or only with limited
128:746-   * functionality. Additionally {@code Unsafe} creates instances without executing any
133:751-   * disabling usage of {@code Unsafe}.
139:757:  public GsonBuilder disableJdkUnsafe() {

~~~

#### 8. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java",
 "old": "          + \"Register an InstanceCreator or a TypeAdapter for this type. \"\n          + \"Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass\");\n    }\n  }\n",
 "new": "          + \"Adjust the R8 configuration or register an InstanceCreator or a TypeAdapter for this type. \"\n          + \"Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass\"\n          + \"\\nSee https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class\");\n    }\n  }\n\n  /**\n   * R8 might make a class abstract but still keep constructors with parameters; the\n   * Troubleshooting Guide should be mentioned in that case as well.\n   */\n  @Test\n  public void testGet_AbstractClassArgsConstructor() {\n    ObjectConstructor<AbstractClassArgsConstructor> constructor = constructorConstructor.get(TypeToken.get(AbstractClassArgsConstructor.class));\n    try {\n      constructor.construct();\n      fail(\"Expected exception\");\n    } catch (RuntimeException exception) {\n      assertThat(exception).hasMessageThat().isEqualTo(\"Abstract classes can't be instantiated! \"\n          + \"Adjust the R8 configuration or register an InstanceCreator or a TypeAdapter for this type. \"\n          + \"Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClassArgsConstructor\"\n          + \"\\nSee https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class\");\n    }\n  }\n"
}
~~~

**Result 8**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java",
 "old": "  private interface Interface { }",
 "new": "  private abstract static class AbstractClassArgsConstructor {\n    @SuppressWarnings(\"unused\")\n    public AbstractClassArgsConstructor(String s) { }\n  }\n  private interface Interface { }"
}
~~~

**Result 9**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/Java17RecordTest.java",
 "old": "instantiated! Register an InstanceCreator or a TypeAdapter for\"\n                + \" this type. Class name: java.lang.Record\");",
 "new": "instantiated! Adjust the R8 configuration or register an InstanceCreator or a TypeAdapter for\"\n                + \" this type. Class name: java.lang.Record\"\n                + \"\\nSee https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class\");"
}
~~~

**Result 10**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/Java17RecordTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
Next, the shrinker test entry points and the integration tests.
~~~

#### 11. edit

~~~
{
 "path": "/testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java",
 "old": "public class DefaultConstructorMain {\n  static class TestClass {\n    @SerializedName(\"s\")\n    public String s;\n  }\n\n  // R8 rule for this class still removes no-args constructor, but doesn't make class abstract\n  static class TestClassNotAbstract {\n    @SerializedName(\"s\")\n    public String s;\n  }\n",
 "new": "/**\n * Covers classes which use Gson annotations on their fields, and are therefore matched\n * by the default {@code gson.pro} rules.\n */\npublic class DefaultConstructorMain {\n  static class TestClass {\n    @SerializedName(\"s\")\n    public String s;\n  }\n\n  static class TestClassNotAbstract {\n    @SerializedName(\"s\")\n    public String s;\n  }\n\n  static class TestClassHasArgsConstructor {\n    @SerializedName(\"s\")\n    public String s;\n\n    // Specify explicit constructor with args to remove implicit no-args default constructor\n    public TestClassHasArgsConstructor(String s) {\n      this.s = s;\n    }\n  }\n\n  static class TestClassExpose {\n    @Expose\n    public String s;\n  }\n\n  static class TestClassJsonAdapter {\n    @JsonAdapter(StringAdapter.class)\n    public String s;\n  }\n\n  static class TestClassSince {\n    @Since(1)\n    public String s;\n  }\n\n  static class TestClassUntil {\n    @Until(2)\n    public String s;\n  }\n\n  @JsonAdapter(DelegatingFactory.class)\n  static class TestClassWithJsonAdapter {\n    @SerializedName(\"s\")\n    public String s;\n  }\n\n  static class StringAdapter extends TypeAdapter<String> {\n    @Override\n    public String read(JsonReader in) throws IOException {\n      return \"adapter-\" + in.nextString();\n    }\n\n    @Override\n    public void write(JsonWriter out, String value) throws IOException {\n      out.value(value);\n    }\n  }\n\n  static class DelegatingFactory implements TypeAdapterFactory {\n    @Override\n    public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {\n      return gson.getDelegateAdapter(this, type);\n    }\n  }\n"
}
~~~

**Result 11**

~~~
Edited /testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java",
 "old": "    TestClassNotAbstract deserialized = gson.fromJson(\"{\\\"s\\\": \\\"value\\\"}\", same(TestClassNotAbstract.class));\n    return deserialized.s;\n  }\n",
 "new": "    TestClassNotAbstract deserialized = gson.fromJson(\"{\\\"s\\\": \\\"value\\\"}\", same(TestClassNotAbstract.class));\n    return deserialized.s;\n  }\n\n  /**\n   * Main entrypoint, called by {@code ShrinkingIT.testNoDefaultConstructor()}.\n   */\n  public static String runTestNoDefaultConstructor() {\n    TestClassHasArgsConstructor deserialized = new Gson().fromJson(\"{\\\"s\\\":\\\"value\\\"}\", same(TestClassHasArgsConstructor.class));\n    return deserialized.s;\n  }\n\n  /**\n   * Main entrypoint, called by {@code ShrinkingIT.testDefaultConstructorOtherAnnotations()}.\n   */\n  public static String runTestOtherAnnotations() {\n    // Disable JDK Unsafe to verify that no-args constructor was kept\n    Gson gson = new GsonBuilder().disableJdkUnsafe().create();\n    String json = \"{\\\"s\\\":\\\"value\\\"}\";\n    return String.join(\",\",\n        gson.fromJson(json, same(TestClassExpose.class)).s,\n        gson.fromJson(json, same(TestClassJsonAdapter.class)).s,\n        gson.fromJson(json, same(TestClassSince.class)).s,\n        gson.fromJson(json, same(TestClassUntil.class)).s,\n        gson.fromJson(json, same(TestClassWithJsonAdapter.class)).s\n    );\n  }\n"
}
~~~

**Result 12**

~~~
Edited /testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java",
 "old": "import com.google.gson.annotations.SerializedName;\n",
 "new": "import com.google.gson.TypeAdapter;\nimport com.google.gson.TypeAdapterFactory;\nimport com.google.gson.annotations.Expose;\nimport com.google.gson.annotations.JsonAdapter;\nimport com.google.gson.annotations.SerializedName;\nimport com.google.gson.annotations.Since;\nimport com.google.gson.annotations.Until;\nimport com.google.gson.reflect.TypeToken;\nimport com.google.gson.stream.JsonReader;\nimport com.google.gson.stream.JsonWriter;\nimport java.io.IOException;\n"
}
~~~

**Result 13**

~~~
Edited /testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java (1 replacement(s)).
~~~

#### 14. create

~~~
{
 "path": "/testbed/shrinker-test/src/main/java/com/example/NoSerializedNameMain.java",
 "content": "package com.example;\n\nimport static com.example.TestExecutor.same;\n\nimport com.google.gson.Gson;\nimport com.google.gson.GsonBuilder;\n\n/**\n * Covers classes which don't use any Gson annotations on their fields, and are therefore\n * not matched by the default {@code gson.pro} rules.\n */\npublic class NoSerializedNameMain {\n  static class TestClassNoArgsConstructor {\n    // Has a no-args default constructor\n    public String s;\n  }\n\n  // R8 rule for this class still removes no-args constructor, but doesn't make class abstract\n  static class TestClassNotAbstract {\n    public String s;\n  }\n\n  static class TestClassHasArgsConstructor {\n    public String s;\n\n    // Specify explicit constructor with args to remove implicit no-args default constructor\n    public TestClassHasArgsConstructor(String s) {\n      this.s = s;\n    }\n  }\n\n  /**\n   * Main entrypoint, called by {@code ShrinkingIT.testNoSerializedName_NoArgsConstructor()}.\n   */\n  public static String runTestNoArgsConstructor() {\n    TestClassNoArgsConstructor deserialized = new Gson().fromJson(\"{\\\"s\\\":\\\"value\\\"}\", same(TestClassNoArgsConstructor.class));\n    return deserialized.s;\n  }\n\n  /**\n   * Main entrypoint, called by {@code ShrinkingIT.testNoSerializedName_NoArgsConstructorNoJdkUnsafe()}.\n   */\n  public static String runTestNoJdkUnsafe() {\n    Gson gson = new GsonBuilder().disableJdkUnsafe().create();\n    TestClassNotAbstract deserialized = gson.fromJson(\"{\\\"s\\\": \\\"value\\\"}\", same(TestClassNotAbstract.class));\n    return deserialized.s;\n  }\n\n  /**\n   * Main entrypoint, called by {@code ShrinkingIT.testNoSerializedName_HasArgsConstructor()}.\n   */\n  public static String runTestHasArgsConstructor() {\n    TestClassHasArgsConstructor deserialized = new Gson().fromJson(\"{\\\"s\\\":\\\"value\\\"}\", same(TestClassHasArgsConstructor.class));\n    return deserialized.s;\n  }\n}\n"
}
~~~

**Result 14**

~~~
Created /testbed/shrinker-test/src/main/java/com/example/NoSerializedNameMain.java.
~~~

#### 15. edit

~~~
{
 "path": "/testbed/shrinker-test/proguard.pro",
 "old": "  public static java.lang.String runTestNoJdkUnsafe();\n}\n\n\n### Test data setup\n\n# Keep fields without annotations which should be preserved\n-keepclassmembers class com.example.ClassWithNamedFields {\n  !transient <fields>;\n}",
 "new": "  public static java.lang.String runTestNoJdkUnsafe();\n  public static java.lang.String runTestNoDefaultConstructor();\n  public static java.lang.String runTestOtherAnnotations();\n}\n-keep class com.example.NoSerializedNameMain {\n  public static java.lang.String runTestNoArgsConstructor();\n  public static java.lang.String runTestNoJdkUnsafe();\n  public static java.lang.String runTestHasArgsConstructor();\n}\n\n\n### Test data setup\n\n# Keep fields without annotations which should be preserved\n-keepclassmembers class com.example.ClassWithNamedFields {\n  !transient <fields>;\n}\n-keepclassmembers class com.example.NoSerializedNameMain$TestClass* {\n  <fields>;\n}"
}
~~~

**Result 15**

~~~
Edited /testbed/shrinker-test/proguard.pro (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/shrinker-test/r8.pro",
 "old": "# Keep the no-args constructor of deserialized classes\n-keepclassmembers class com.example.ClassWithDefaultConstructor {\n  <init>();\n}\n-keepclassmembers class com.example.GenericClasses$GenericClass {\n  <init>();\n}\n-keepclassmembers class com.example.GenericClasses$UsingGenericClass {\n  <init>();\n}\n-keepclassmembers class com.example.GenericClasses$GenericUsingGenericClass {\n  <init>();\n}\n\n",
 "new": ""
}
~~~

**Result 16**

~~~
Edited /testbed/shrinker-test/r8.pro (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/shrinker-test/r8.pro",
 "old": "-keep,allowshrinking,allowoptimization class com.example.DefaultConstructorMain$TestClass\n# This rule has the side-effect that R8 still removes the no-args constructor, but does not make the class abstract\n-keep class com.example.DefaultConstructorMain$TestClassNotAbstract {\n  @com.google.gson.annotations.SerializedName <fields>;\n}",
 "new": "-keep,allowshrinking,allowoptimization class com.example.NoSerializedNameMain$TestClassNoArgsConstructor\n-keep,allowshrinking,allowoptimization class com.example.NoSerializedNameMain$TestClassHasArgsConstructor\n# This rule has the side-effect that R8 still removes the no-args constructor, but does not make the class abstract\n-keep class com.example.NoSerializedNameMain$TestClassNotAbstract {\n  <fields>;\n}"
}
~~~

**Result 17**

~~~
Edited /testbed/shrinker-test/r8.pro (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; grep -n \"testDefaultConstructor() throws\" shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java; mvn -o -q -pl gson test -Dtest=ConstructorConstructorTest 2>&1 | tail -40",
 "timeout_s": 400
}
~~~

**Result 18**

~~~
exit code 0, 42.7s
184:  public void testDefaultConstructor() throws Exception {
[ERROR] com.google.gson.internal.ConstructorConstructorTest.testGet_AbstractClassNoArgConstructor -- Time elapsed: 0.021 s <<< FAILURE!
value of:
    throwable.getMessage()
expected:
    Abstract classes can't be instantiated! Adjust the R8 configuration or register an InstanceCreator or a TypeAdapter for this type. Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass
    See https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class
but was:
    Abstract classes can't be instantiated! Register an InstanceCreator or a TypeAdapter for this type. Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass
	at com.google.gson.internal.ConstructorConstructorTest.testGet_AbstractClassNoArgConstructor(ConstructorConstructorTest.java:56)
Caused by: com.google.gson.JsonIOException: Abstract classes can't be instantiated! Register an InstanceCreator or a TypeAdapter for this type. Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass
	at com.google.gson.internal.ConstructorConstructor$3.construct(ConstructorConstructor.java:144)
	at com.google.gson.internal.ConstructorConstructorTest.testGet_AbstractClassNoArgConstructor(ConstructorConstructorTest.java:53)

[ERROR] Failures:
[ERROR]   ConstructorConstructorTest.testGet_AbstractClassArgsConstructor:74 value of:
    throwable.getMessage()
expected:
    Abstract classes can't be instantiated! Adjust the R8 configuration or register an InstanceCreator or a TypeAdapter for this type. Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClassArgsConstructor
    See https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class
but was:
    Abstract classes can't be instantiated! Register an InstanceCreator or a TypeAdapter for this type. Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClassArgsConstructor
[ERROR]   ConstructorConstructorTest.testGet_AbstractClassNoArgConstructor:56 value of:
    throwable.getMessage()
expected:
    Abstract classes can't be instantiated! Adjust the R8 configuration or register an InstanceCreator or a TypeAdapter for this type. Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass
    See https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class
but was:
    Abstract classes can't be instantiated! Register an InstanceCreator or a TypeAdapter for this type. Class name: com.google.gson.internal.ConstructorConstructorTest$AbstractClass
[ERROR] Tests run: 3, Failures: 2, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.1.2:test (default-test) on project gson: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/gson/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

~~~

**Assistant**

~~~
These fail for the issue's reason. Now the integration test, then the fix.
~~~

#### 19. bash

~~~
cd /testbed; sed -n 180,232p shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
~~~

**Result 19**

~~~
exit code 0, 0.2s
      ));
  }

  @Test
  public void testDefaultConstructor() throws Exception {
    runTest("com.example.DefaultConstructorMain", c -> {
      Method m = c.getMethod("runTest");

      if (jarToTest.equals(PROGUARD_RESULT_PATH)) {
        Object result = m.invoke(null);
        assertThat(result).isEqualTo("value");
      } else {
        // R8 performs more aggressive optimizations
        Exception e = assertThrows(InvocationTargetException.class, () -> m.invoke(null));
        assertThat(e).hasCauseThat().hasMessageThat().isEqualTo(
            "Abstract classes can't be instantiated! Adjust the R8 configuration or register an InstanceCreator"
            + " or a TypeAdapter for this type. Class name: com.example.DefaultConstructorMain$TestClass"
            + "\nSee https://github.com/google/gson/blob/main/Troubleshooting.md#r8-abstract-class"
        );
      }
    });
  }

  @Test
  public void testDefaultConstructorNoJdkUnsafe() throws Exception {
    runTest("com.example.DefaultConstructorMain", c -> {
      Method m = c.getMethod("runTestNoJdkUnsafe");

      if (jarToTest.equals(PROGUARD_RESULT_PATH)) {
        Object result = m.invoke(null);
        assertThat(result).isEqualTo("value");
      } else {
        // R8 performs more aggressive optimizations
        Exception e = assertThrows(InvocationTargetException.class, () -> m.invoke(null));
        assertThat(e).hasCauseThat().hasMessageThat().isEqualTo(
            "Unable to create instance of class com.example.DefaultConstructorMain$TestClassNotAbstract;"
            + " usage of JDK Unsafe is disabled. Registering an InstanceCreator or a TypeAdapter for this type,"
            + " adding a no-args constructor, or enabling usage of JDK Unsafe may fix this problem. Or adjust"
            + " your R8 configuration to keep the no-args constructor of the class."
        );
      }
    });
  }
}

~~~

#### 20. edit

~~~
{
 "path": "/testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java",
 "old": "  @Test\n  public void testDefaultConstructor() throws Exception {\n    runTest(\"com.example.DefaultConstructorMain\", c -> {\n      Method m = c.getMethod(\"runTest\");\n\n      if (jarToTest.equals(PROGUARD_RESULT_PATH)) {",
 "new": "  private void assertDefaultConstructorMain(String methodName, String expected) throws Exception {\n    runTest(\"com.example.DefaultConstructorMain\", c -> {\n      Method m = c.getMethod(methodName);\n      assertThat(m.invoke(null)).isEqualTo(expected);\n    });\n  }\n\n  @Test\n  public void testDefaultConstructor() throws Exception {\n    assertDefaultConstructorMain(\"runTest\", \"value\");\n  }\n\n  @Test\n  public void testDefaultConstructorNoJdkUnsafe() throws Exception {\n    assertDefaultConstructorMain(\"runTestNoJdkUnsafe\", \"value\");\n  }\n\n  @Test\n  public void testNoDefaultConstructor() throws Exception {\n    assertDefaultConstructorMain(\"runTestNoDefaultConstructor\", \"value\");\n  }\n\n  @Test\n  public void testDefaultConstructorOtherAnnotations() throws Exception {\n    assertDefaultConstructorMain(\"runTestOtherAnnotations\", \"value,adapter-value,value,value,value\");\n  }\n\n  @Test\n  public void testNoSerializedName_NoArgsConstructor() throws Exception {\n    testNoSerializedNameAbstract(\"runTestNoArgsConstructor\", \"TestClassNoArgsConstructor\");\n  }\n\n  @Test\n  public void testNoSerializedName_HasArgsConstructor() throws Exception {\n    testNoSerializedNameAbstract(\"runTestHasArgsConstructor\", \"TestClassHasArgsConstructor\");\n  }\n\n  private void testNoSerializedNameAbstract(String methodName, String className) throws Exception {\n    runTest(\"com.example.NoSerializedNameMain\", c -> {\n      Method m = c.getMethod(methodName);\n\n      if (jarToTest.equals(PROGUARD_RESULT_PATH)) {"
}
~~~

**Result 20**

~~~
Edited /testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java",
 "old": "com.example.DefaultConstructorMain$TestClass\"\n",
 "new": "com.example.NoSerializedNameMain$\" + className\n"
}
~~~

**Result 21**

~~~
Edited /testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java",
 "old": "  public void testDefaultConstructorNoJdkUnsafe() throws Exception {\n    runTest(\"com.example.DefaultConstructorMain\", c -> {",
 "new": "  public void testNoSerializedName_NoArgsConstructorNoJdkUnsafe() throws Exception {\n    runTest(\"com.example.NoSerializedNameMain\", c -> {"
}
~~~

**Result 22**

~~~
Edited /testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java",
 "old": "com.example.DefaultConstructorMain$TestClassNotAbstract;\"",
 "new": "com.example.NoSerializedNameMain$TestClassNotAbstract;\""
}
~~~

**Result 23**

~~~
Edited /testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java",
 "old": "      // R8 performs aggressive optimizations where it removes the default constructor of a class\n      // and makes the class `abstract`; check for that here explicitly\n      if (c.getDeclaredConstructors().length == 0) {\n        return \"Abstract classes can't be instantiated! Adjust the R8 configuration or register\"\n            + \" an InstanceCreator or a TypeAdapter for this type. Class name: \" + c.getName()\n            + \"\\nSee \" + TroubleshootingGuide.createUrl(\"r8-abstract-class\");\n      }\n\n      return \"Abstract classes can't be instantiated! Register an InstanceCreator\"\n          + \" or a TypeAdapter for this type. Class name: \" + c.getName();\n    }",
 "new": "      // R8 performs aggressive optimizations where it removes the default constructor of a class\n      // and makes the class `abstract`. This cannot be reliably detected here: R8 does not always\n      // remove all constructors (especially for Android apps), so checking for the absence of\n      // constructors is not enough. Therefore always mention R8 and the Troubleshooting Guide,\n      // which also covers classes which are `abstract` in the source code.\n      return \"Abstract classes can't be instantiated! Adjust the R8 configuration or register\"\n          + \" an InstanceCreator or a TypeAdapter for this type. Class name: \" + c.getName()\n          + \"\\nSee \" + TroubleshootingGuide.createUrl(\"r8-abstract-class\");\n    }"
}
~~~

**Result 24**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java (1 replacement(s)).
~~~

#### 25. create

~~~
{
 "path": "/tmp/pg/run.sh",
 "content": "#!/bin/bash\n# Mirrors the ProGuard configuration of shrinker-test/pom.xml; usage: run.sh <gson.pro>\nset -e\ncd /testbed\nM=~/.m2/repository\nW=/tmp/pg/work; rm -rf $W; mkdir -p $W/main $W/test $W/target\nEP=$(find $M/com/google/errorprone/error_prone_annotations -name '*2.20.0.jar')\ncp -r gson/target/classes $W/gson\njavac -nowarn --release 8 -cp $W/gson -d $W/main $(find shrinker-test/src/main -name '*.java') 2>&1 | grep -v warning || true\njar cf $W/main.jar -C $W/main .\njar cf $W/gson.jar -C $W/gson .\nPG=$(find $M/com/guardsquare $M/org/jetbrains $M/org/apache/logging $M/org/json $M/com/google/code/gson/gson/2.8.5 -name '*.jar' | tr '\\n' ':')\nJ=$(dirname $(dirname $(readlink -f $(which javac))))/jmods\njava -cp \"$PG\" proguard.ProGuard -include shrinker-test/proguard.pro -include \"$1\" \\\n  -injars $W/main.jar -injars \"$W/gson.jar(!META-INF/**)\" -injars \"$EP(!META-INF/**)\" \\\n  -outjars $W/target/proguard-output.jar \\\n  -libraryjars $J/java.base.jmod -libraryjars $J/java.sql.jmod -libraryjars $J/java.compiler.jmod \\\n  -printmapping $W/map.txt -printseeds $W/seeds.txt > $W/log.txt 2>&1 || { tail -30 $W/log.txt; exit 1; }\ngrep -i \"warning\\|note\" $W/log.txt || true\nT=$(find $M/junit/junit/4.13.2 $M/org/hamcrest/hamcrest-core/1.3 $M/com/google/truth/truth/1.1.5 $M/com/google/guava/guava/32.0.1-jre $M/com/google/guava/failureaccess -name '*.jar' | tr '\\n' ':')\njavac -nowarn -cp \"$T\" -d $W/test shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java 2>&1 | grep error || true\ncd $W; java -cp \"test:$T\" org.junit.runner.JUnitCore com.google.gson.it.ShrinkingIT | grep -v \"^\tat\" | grep -v \"r8-output.jar does not exist\" | head -60\n"
}
~~~

**Result 25**

~~~
Created /tmp/pg/run.sh.
~~~

#### 26. bash

~~~
{
 "command": "cd /testbed; bash /tmp/pg/run.sh /testbed/gson/src/main/resources/META-INF/proguard/gson.pro; grep \"DefaultConstructorMain\" /tmp/pg/work/map.txt; git status --short",
 "timeout_s": 400
}
~~~

**Result 26**

~~~
exit code 0, 6.0s
/tmp/pg/run.sh: line 13: which: command not found
readlink: missing operand
Try 'readlink --help' for more information.
dirname: missing operand
Try 'dirname --help' for more information.
dirname: missing operand
Try 'dirname --help' for more information.
/usr/bin/grep: /tmp/pg/work/map.txt: No such file or directory
 M gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
 M gson/src/test/java/com/google/gson/functional/Java17RecordTest.java
 M gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java
 M shrinker-test/proguard.pro
 M shrinker-test/r8.pro
 M shrinker-test/src/main/java/com/example/DefaultConstructorMain.java
 M shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
?? shrinker-test/src/main/java/com/example/NoSerializedNameMain.java

~~~

#### 27. edit

~~~
{
 "path": "/tmp/pg/run.sh",
 "old": "$(dirname $(dirname $(readlink -f $(which javac))))/jmods",
 "new": "$(dirname $(dirname $(readlink -f $(type -P javac))))/jmods"
}
~~~

**Result 27**

~~~
Edited /tmp/pg/run.sh (1 replacement(s)).
~~~

#### 28. bash

~~~
{
 "command": "cd /testbed; bash /tmp/pg/run.sh /testbed/gson/src/main/resources/META-INF/proguard/gson.pro; grep \"^com.example\" /tmp/pg/work/map.txt; grep -n \"init\" /tmp/pg/work/map.txt | grep \"DefaultC\" ; cp gson/src/main/resources/META-INF/proguard/gson.pro /tmp/pg/old.pro",
 "timeout_s": 400
}
~~~

**Result 28**

~~~
exit code 0, 23.7s
ProGuard, version 7.2.2Note: com.google.gson.internal.$Gson$Types calls 'Class.getDeclaringClass'Note: com.google.gson.internal.UnsafeAllocator: can't find dynamically referenced class sun.misc.UnsafeNote: com.google.gson.internal.UnsafeAllocator accesses a declared field 'theUnsafe' dynamicallyNote: com.google.gson.internal.UnsafeAllocator accesses a method 'allocateInstance(java.lang.Class)' dynamicallyNote: com.google.gson.internal.reflect.ReflectionHelper$RecordSupportedHelper accesses a method 'getName()' dynamicallyNote: com.google.gson.internal.reflect.ReflectionHelper$RecordSupportedHelper accesses a method 'getType()' dynamically
JUnit version 4.13.2
.........E.E.E.E.E.E.E.E
Time: 0.709
There were 8 failures:
1) testNoSerializedName_NoArgsConstructorNoJdkUnsafe[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
2) testNoDefaultConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
3) testNoSerializedName_NoArgsConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
4) testNoSerializedName_HasArgsConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
5) test[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
6) testDefaultConstructorNoJdkUnsafe[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
7) testDefaultConstructorOtherAnnotations[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
8) testDefaultConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)

FAILURES!!!
Tests run: 16,  Failures: 8

com.example.ClassWithAdapter -> com.example.ClassWithAdapter:
com.example.ClassWithAdapter$Adapter -> com.example.ClassWithAdapter$Adapter:
com.example.ClassWithDefaultConstructor -> com.example.a:
com.example.ClassWithJsonAdapterAnnotation -> com.example.ClassWithJsonAdapterAnnotation:
com.example.ClassWithJsonAdapterAnnotation$Adapter -> com.example.ClassWithJsonAdapterAnnotation$Adapter:
com.example.ClassWithJsonAdapterAnnotation$Deserializer -> com.example.ClassWithJsonAdapterAnnotation$Deserializer:
com.example.ClassWithJsonAdapterAnnotation$DummyClass -> com.example.b:
com.example.ClassWithJsonAdapterAnnotation$Factory -> com.example.ClassWithJsonAdapterAnnotation$Factory:
com.example.ClassWithJsonAdapterAnnotation$Factory$1 -> com.example.ClassWithJsonAdapterAnnotation$Factory$1:
com.example.ClassWithJsonAdapterAnnotation$Serializer -> com.example.ClassWithJsonAdapterAnnotation$Serializer:
com.example.ClassWithNamedFields -> com.example.c:
com.example.ClassWithSerializedName -> com.example.d:
com.example.DefaultConstructorMain -> com.example.DefaultConstructorMain:
com.example.DefaultConstructorMain$DelegatingFactory -> com.example.DefaultConstructorMain$DelegatingFactory:
com.example.DefaultConstructorMain$StringAdapter -> com.example.DefaultConstructorMain$StringAdapter:
com.example.DefaultConstructorMain$TestClass -> com.example.e:
com.example.DefaultConstructorMain$TestClassExpose -> com.example.f:
com.example.DefaultConstructorMain$TestClassHasArgsConstructor -> com.example.g:
com.example.DefaultConstructorMain$TestClassJsonAdapter -> com.example.h:
com.example.DefaultConstructorMain$TestClassNotAbstract -> com.example.i:
com.example.DefaultConstructorMain$TestClassSince -> com.example.j:
com.example.DefaultConstructorMain$TestClassUntil -> com.example.k:
com.example.DefaultConstructorMain$TestClassWithJsonAdapter -> com.example.DefaultConstructorMain$TestClassWithJsonAdapter:
com.example.EnumClass -> com.example.l:
com.example.EnumClassWithSerializedName -> com.example.m:
com.example.GenericClasses -> com.example.GenericClasses:
com.example.GenericClasses$DummyClass -> com.example.GenericClasses$DummyClass:
com.example.GenericClasses$DummyClass$Adapter -> com.example.GenericClasses$DummyClass$Adapter:
com.example.GenericClasses$GenericClass -> com.example.n:
com.example.GenericClasses$GenericUsingGenericClass -> com.example.o:
com.example.GenericClasses$UsingGenericClass -> com.example.p:
com.example.Main -> com.example.Main:
com.example.Main$1 -> com.example.Main$1:
com.example.Main$2 -> com.example.Main$2:
com.example.Main$3 -> com.example.Main$3:
com.example.NoSerializedNameMain -> com.example.NoSerializedNameMain:
com.example.NoSerializedNameMain$TestClassHasArgsConstructor -> com.example.q:
com.example.NoSerializedNameMain$TestClassNoArgsConstructor -> com.example.r:
com.example.NoSerializedNameMain$TestClassNotAbstract -> com.example.s:
com.example.TestExecutor -> com.example.t:

~~~

**Assistant**

~~~
The ProGuard half passes on the baseline, and the eight failures are only the missing R8 jar. Now the rules and the guide.
~~~

#### 29. edit

~~~
{
 "path": "/testbed/gson/src/main/resources/META-INF/proguard/gson.pro",
 "old": "-keep class * implements com.google.gson.JsonDeserializer {\n  <init>();\n}\n",
 "new": "-keep class * implements com.google.gson.JsonDeserializer {\n  <init>();\n}\n\n\n### The following rules cover classes which are used by the application and which use Gson annotations.\n### Without them R8 removes the constructors and makes the class abstract if it cannot find any code which\n### creates instances of the class, and then Gson fails with \"Abstract classes can't be instantiated!\".\n###\n### For each annotation there are two rules (a single rule for all annotations is not possible because all\n### members listed in a rule have to be present for it to match):\n### 1. If the class is used, keep the class and the annotated fields. This prevents R8 from making the class\n###    abstract, even if the class has no no-args constructor (for example many Kotlin classes).\n###    The `-if class *` is needed to not keep classes which are not used at all.\n###    Based on https://issuetracker.google.com/issues/150189783#comment11\n### 2. If the class has a no-args constructor, keep it so that Gson does not depend on JDK Unsafe.\n### Obfuscation of the class name is still allowed.\n\n# @SerializedName\n-if class *\n-keepclasseswithmembers,allowobfuscation class <1> {\n  @com.google.gson.annotations.SerializedName <fields>;\n}\n-if class * {\n  @com.google.gson.annotations.SerializedName <fields>;\n}\n-keepclassmembers,allowobfuscation,allowoptimization class <1> {\n  <init>();\n}\n\n# @Expose\n-if class *\n-keepclasseswithmembers,allowobfuscation class <1> {\n  @com.google.gson.annotations.Expose <fields>;\n}\n-if class * {\n  @com.google.gson.annotations.Expose <fields>;\n}\n-keepclassmembers,allowobfuscation,allowoptimization class <1> {\n  <init>();\n}\n\n# @JsonAdapter on fields\n-if class *\n-keepclasseswithmembers,allowobfuscation class <1> {\n  @com.google.gson.annotations.JsonAdapter <fields>;\n}\n-if class * {\n  @com.google.gson.annotations.JsonAdapter <fields>;\n}\n-keepclassmembers,allowobfuscation,allowoptimization class <1> {\n  <init>();\n}\n\n# @Since\n-if class *\n-keepclasseswithmembers,allowobfuscation class <1> {\n  @com.google.gson.annotations.Since <fields>;\n}\n-if class * {\n  @com.google.gson.annotations.Since <fields>;\n}\n-keepclassmembers,allowobfuscation,allowoptimization class <1> {\n  <init>();\n}\n\n# @Until\n-if class *\n-keepclasseswithmembers,allowobfuscation class <1> {\n  @com.google.gson.annotations.Until <fields>;\n}\n-if class * {\n  @com.google.gson.annotations.Until <fields>;\n}\n-keepclassmembers,allowobfuscation,allowoptimization class <1> {\n  <init>();\n}\n\n# @JsonAdapter, @Since and @Until on classes\n# Classes with @JsonAdapter are already kept by a rule above; only have to keep the no-args constructor, which\n# is needed when the adapter factory delegates to the reflection-based adapter\n-keepclassmembers,allowobfuscation,allowoptimization @com.google.gson.annotations.JsonAdapter class * {\n  <init>();\n}\n"
}
~~~

**Result 29**

~~~
Edited /testbed/gson/src/main/resources/META-INF/proguard/gson.pro (1 replacement(s)).
~~~

#### 30. bash

~~~
cd /testbed; grep -n "@Target" gson/src/main/java/com/google/gson/annotations/*.java; sed -n 312,330p Troubleshooting.md | cut -c1-80; head -30 CHANGELOG.md; grep -n "R8\|proguard" -i UserGuide.md README.md
~~~

**Result 30**

~~~
exit code 1, 0.3s
gson/src/main/java/com/google/gson/annotations/Expose.java:63:@Target(ElementType.FIELD)
gson/src/main/java/com/google/gson/annotations/JsonAdapter.java:101:@Target({ElementType.TYPE, ElementType.FIELD})
gson/src/main/java/com/google/gson/annotations/SerializedName.java:82:@Target({ElementType.FIELD, ElementType.METHOD})
gson/src/main/java/com/google/gson/annotations/Since.java:58:@Target({ElementType.FIELD, ElementType.TYPE})
gson/src/main/java/com/google/gson/annotations/Until.java:62:@Target({ElementType.FIELD, ElementType.TYPE})
## <a id="r8-abstract-class"></a> `JsonIOException`: 'Abstract classes can't be

**Symptom:** A `JsonIOException` with the message 'Abstract classes can't be ins

**Reason:** The code shrinking tool R8 performs optimizations where it removes t

**Solution:** Make sure the class has a no-args constructor, then adjust your R8

```
# Keep the no-args constructor of the deserialized class
-keepclassmembers class com.example.MyClass {
  <init>();
}
```

For Android you can add this rule to the `proguard-rules.pro` file, see also the

Note: If the class which you are trying to deserialize is actually abstract, the
Change Log
==========

The change log for versions newer than 2.10 is available only on the [GitHub Releases page](https://github.com/google/gson/releases).

## Version 2.10

* Support for serializing and deserializing Java records, on Java ≥ 16. (https://github.com/google/gson/pull/2201)
* Add `JsonArray.asList` and `JsonObject.asMap` view methods (https://github.com/google/gson/pull/2225)
* Fix `TypeAdapterRuntimeTypeWrapper` not detecting reflective `TreeTypeAdapter` and `FutureTypeAdapter` (https://github.com/google/gson/pull/1787)
* Improve `JsonReader.skipValue()` (https://github.com/google/gson/pull/2062)
* Perform numeric conversion for primitive numeric type adapters (https://github.com/google/gson/pull/2158)
* Add `Gson.fromJson(..., TypeToken)` overloads (https://github.com/google/gson/pull/1700)
* Fix changes to `GsonBuilder` affecting existing `Gson` instances (https://github.com/google/gson/pull/1815)
* Make `JsonElement` conversion methods more consistent and fix javadoc (https://github.com/google/gson/pull/2178)
* Throw `UnsupportedOperationException` when `JsonWriter.jsonValue` is not supported (https://github.com/google/gson/pull/1651)
* Disallow `JsonObject` `Entry.setValue(null)` (https://github.com/google/gson/pull/2167)
* Fix `TypeAdapter.toJson` throwing AssertionError for custom IOException (https://github.com/google/gson/pull/2172)
* Convert null to JsonNull for `JsonArray.set` (https://github.com/google/gson/pull/2170)
* Fixed nullSafe usage. (https://github.com/google/gson/pull/1555)
* Validate `TypeToken.getParameterized` arguments (https://github.com/google/gson/pull/2166)
* Fix #1702: Gson.toJson creates CharSequence which does not implement toString (https://github.com/google/gson/pull/1703)
* Prefer existing adapter for concurrent `Gson.getAdapter` calls (https://github.com/google/gson/pull/2153)
* Improve `ArrayTypeAdapter` for `Object[]` (https://github.com/google/gson/pull/1716)
* Improve `AppendableWriter` performance (https://github.com/google/gson/pull/1706)

## Version 2.9.1

* Make `Object` and `JsonElement` deserialization iterative rather than
  recursive (https://github.com/google/gson/pull/1912)

~~~

**Assistant**

~~~
`@Since` and `@Until` can also go on classes, so I'll make the class-level rules actually cover them.
~~~

#### 31. edit

~~~
{
 "path": "/testbed/gson/src/main/resources/META-INF/proguard/gson.pro",
 "old": "# @JsonAdapter, @Since and @Until on classes\n# Classes with @JsonAdapter are already kept by a rule above; only have to keep the no-args constructor, which\n# is needed when the adapter factory delegates to the reflection-based adapter\n-keepclassmembers,allowobfuscation,allowoptimization @com.google.gson.annotations.JsonAdapter class * {\n  <init>();\n}\n",
 "new": "# @JsonAdapter, @Since and @Until on classes\n# For @JsonAdapter the constructor is needed when the factory delegates to the reflection-based adapter\n-if @com.google.gson.annotations.JsonAdapter class *\n-keep,allowobfuscation class <1> {\n  <init>();\n}\n-if @com.google.gson.annotations.Since class *\n-keep,allowobfuscation class <1> {\n  <init>();\n}\n-if @com.google.gson.annotations.Until class *\n-keep,allowobfuscation class <1> {\n  <init>();\n}\n"
}
~~~

**Result 31**

~~~
Edited /testbed/gson/src/main/resources/META-INF/proguard/gson.pro (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java",
 "old": "  static class StringAdapter extends",
 "new": "  // The fields of the following two classes are kept by a rule in proguard.pro\n\n  @Since(1)\n  static class TestClassWithSince {\n    public String s;\n  }\n\n  @Until(2)\n  static class TestClassWithUntil {\n    public String s;\n  }\n\n  static class StringAdapter extends"
}
~~~

**Result 32**

~~~
Edited /testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java",
 "old": "        gson.fromJson(json, same(TestClassWithJsonAdapter.class)).s\n",
 "new": "        gson.fromJson(json, same(TestClassWithJsonAdapter.class)).s,\n        gson.fromJson(json, same(TestClassWithSince.class)).s,\n        gson.fromJson(json, same(TestClassWithUntil.class)).s\n"
}
~~~

**Result 33**

~~~
Edited /testbed/shrinker-test/src/main/java/com/example/DefaultConstructorMain.java (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/shrinker-test/proguard.pro",
 "old": "-keepclassmembers class com.example.NoSerializedNameMain$TestClass* {\n  <fields>;\n}",
 "new": "-keepclassmembers class com.example.DefaultConstructorMain$TestClassWith* {\n  <fields>;\n}\n-keepclassmembers class com.example.NoSerializedNameMain$TestClass* {\n  <fields>;\n}"
}
~~~

**Result 34**

~~~
Edited /testbed/shrinker-test/proguard.pro (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java",
 "old": "\"value,adapter-value,value,value,value\"",
 "new": "\"value,adapter-value,value,value,value,value,value\""
}
~~~

**Result 35**

~~~
Edited /testbed/shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 36. edit

~~~
{
 "path": "/testbed/Troubleshooting.md",
 "old": "**Symptom:** A `JsonIOException` with the message 'Abstract classes can't be instantiated!' is thrown; the class mentioned in the exception message is not actually `abstract` in your source code, and you are using the code shrinking tool R8 (Android app builds normally have this configured by default).\n\n**Reason:** The code shrinking tool R8 performs optimizations where it removes the no-args constructor from a class and makes the class `abstract`. Due to this Gson cannot create an instance of the class.\n\n**Solution:** Make sure the class has a no-args constructor, then adjust your R8 configuration file to keep the constructor of the class. For example:\n\n```\n# Keep the no-args constructor of the deserialized class\n-keepclassmembers class com.example.MyClass {\n  <init>();\n}\n```\n\nFor Android you can",
 "new": "**Symptom:** A `JsonIOException` with the message 'Abstract classes can't be instantiated!' is thrown. The solution depends on whether the class mentioned in the exception message is `abstract` in your source code.\n\n### The class is `abstract` in your source code\n\n**Reason:** Gson cannot create instances of abstract classes, and it does not know which subclass it should use instead. This is unrelated to R8.\n\n**Solution:** Deserialize a non-abstract subclass, or register a custom [`InstanceCreator`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/InstanceCreator.html) or [`TypeAdapter`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/TypeAdapter.html) which creates an instance of a non-abstract subclass.\n\n### The class is not `abstract` in your source code\n\n**Reason:** You are probably using the code shrinking tool R8 (Android app builds normally have this configured by default). It performs optimizations where it removes the no-args constructor from a class and makes the class `abstract`. Due to this Gson cannot create an instance of the class.\n\n**Solution:** Make sure the class has a no-args constructor, then adjust your R8 configuration file to keep the class and its constructor. For example:\n\n```\n# Keep the deserialized class and its no-args constructor\n-keep class com.example.MyClass {\n  <init>();\n}\n```\n\nYou can also use `<init>(...);` to keep all constructors of the class. However, Gson only calls the no-args constructor; if there is none (which is common for Kotlin classes which declare their properties in the primary constructor) Gson has to rely on `sun.misc.Unsafe` to create instances without calling any constructor. This does not work if you use [`GsonBuilder.disableJdkUnsafe()`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/GsonBuilder.html#disableJdkUnsafe()), see its documentation for more information.\n\nFor Android you can alternatively use the [`@Keep` annotation](https://developer.android.com/studio/write/annotations#keep) on the class or constructor you want to keep. That might be easier than having to maintain a custom R8 configuration.\n\nIf you want to use an R8 rule for Android, you can"
}
~~~

**Result 36**

~~~
Edited /testbed/Troubleshooting.md (1 replacement(s)).
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; tail -8 Troubleshooting.md; N=gson/src/main/resources/META-INF/proguard/gson.pro; bash /tmp/pg/run.sh /testbed/$N | tail -n +2; \nJ=$(ls -d /usr/lib/jvm/java-11-amazon*64/bin 2>/dev/null | head -1); L=/tmp/pg/work/target/proguard-output.jar; grep \"^com.example.Def\" /tmp/pg/work/map.txt; grep \"DefaultConstructorMain\\|ClassWithE\\|ClassWithV\" /tmp/pg/work/seeds.txt",
 "timeout_s": 400
}
~~~

**Result 37**

~~~
exit code 0, 28.0s

You can also use `<init>(...);` to keep all constructors of the class. However, Gson only calls the no-args constructor; if there is none (which is common for Kotlin classes which declare their properties in the primary constructor) Gson has to rely on `sun.misc.Unsafe` to create instances without calling any constructor. This does not work if you use [`GsonBuilder.disableJdkUnsafe()`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/GsonBuilder.html#disableJdkUnsafe()), see its documentation for more information.

For Android you can alternatively use the [`@Keep` annotation](https://developer.android.com/studio/write/annotations#keep) on the class or constructor you want to keep. That might be easier than having to maintain a custom R8 configuration.

If you want to use an R8 rule for Android, you can add this rule to the `proguard-rules.pro` file, see also the [Android documentation](https://developer.android.com/build/shrink-code#keep-code). In case the class name in the exception message is obfuscated, see the Android documentation about [retracing](https://developer.android.com/build/shrink-code#retracing).

Note: If the class which you are trying to deserialize is actually abstract, then this exception is probably unrelated to R8 and you will have to implement a custom [`InstanceCreator`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/InstanceCreator.html) or [`TypeAdapter`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/TypeAdapter.html) which creates an instance of a non-abstract subclass of the class.
JUnit version 4.13.2
.........E.E.E.E.E.E.E.E
Time: 0.914
There were 8 failures:
1) testNoSerializedName_NoArgsConstructorNoJdkUnsafe[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
2) testNoDefaultConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
3) testNoSerializedName_NoArgsConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
4) testNoSerializedName_HasArgsConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
5) test[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
6) testDefaultConstructorNoJdkUnsafe[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
7) testDefaultConstructorOtherAnnotations[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)
8) testDefaultConstructor[1: target/r8-output.jar](com.google.gson.it.ShrinkingIT)

FAILURES!!!
Tests run: 16,  Failures: 8

com.example.DefaultConstructorMain -> com.example.DefaultConstructorMain:
com.example.DefaultConstructorMain$DelegatingFactory -> com.example.DefaultConstructorMain$DelegatingFactory:
com.example.DefaultConstructorMain$StringAdapter -> com.example.DefaultConstructorMain$StringAdapter:
com.example.DefaultConstructorMain$TestClass -> com.example.g:
com.example.DefaultConstructorMain$TestClassExpose -> com.example.h:
com.example.DefaultConstructorMain$TestClassHasArgsConstructor -> com.example.i:
com.example.DefaultConstructorMain$TestClassJsonAdapter -> com.example.j:
com.example.DefaultConstructorMain$TestClassNotAbstract -> com.example.k:
com.example.DefaultConstructorMain$TestClassSince -> com.example.l:
com.example.DefaultConstructorMain$TestClassUntil -> com.example.m:
com.example.DefaultConstructorMain$TestClassWithJsonAdapter -> com.example.DefaultConstructorMain$TestClassWithJsonAdapter:
com.example.DefaultConstructorMain$TestClassWithSince -> com.example.n:
com.example.DefaultConstructorMain$TestClassWithUntil -> com.example.o:
com.example.ClassWithExposeAnnotation
com.example.ClassWithExposeAnnotation: int i
com.example.ClassWithExposeAnnotation: ClassWithExposeAnnotation()
com.example.ClassWithVersionAnnotations
com.example.ClassWithVersionAnnotations: int i1
com.example.ClassWithVersionAnnotations: int i2
com.example.ClassWithVersionAnnotations: int i3
com.example.ClassWithVersionAnnotations: int i4
com.example.ClassWithVersionAnnotations: ClassWithVersionAnnotations()
com.example.DefaultConstructorMain
com.example.DefaultConstructorMain: java.lang.String runTest()
com.example.DefaultConstructorMain: java.lang.String runTestNoJdkUnsafe()
com.example.DefaultConstructorMain: java.lang.String runTestNoDefaultConstructor()
com.example.DefaultConstructorMain: java.lang.String runTestOtherAnnotations()
com.example.DefaultConstructorMain$DelegatingFactory
com.example.DefaultConstructorMain$DelegatingFactory: DefaultConstructorMain$DelegatingFactory()
com.example.DefaultConstructorMain$StringAdapter
com.example.DefaultConstructorMain$StringAdapter: DefaultConstructorMain$StringAdapter()
com.example.DefaultConstructorMain$TestClass
com.example.DefaultConstructorMain$TestClass: java.lang.String s
com.example.DefaultConstructorMain$TestClass: DefaultConstructorMain$TestClass()
com.example.DefaultConstructorMain$TestClassExpose
com.example.DefaultConstructorMain$TestClassExpose: java.lang.String s
com.example.DefaultConstructorMain$TestClassExpose: DefaultConstructorMain$TestClassExpose()
com.example.DefaultConstructorMain$TestClassHasArgsConstructor
com.example.DefaultConstructorMain$TestClassHasArgsConstructor: java.lang.String s
com.example.DefaultConstructorMain$TestClassJsonAdapter
com.example.DefaultConstructorMain$TestClassJsonAdapter: java.lang.String s
com.example.DefaultConstructorMain$TestClassJsonAdapter: DefaultConstructorMain$TestClassJsonAdapter()
com.example.DefaultConstructorMain$TestClassNotAbstract
com.example.DefaultConstructorMain$TestClassNotAbstract: java.lang.String s
com.example.DefaultConstructorMain$TestClassNotAbstract: DefaultConstructorMain$TestClassNotAbstract()
com.example.DefaultConstructorMain$TestClassSince
com.example.DefaultConstructorMain$TestClassSince: java.lang.String s
com.example.DefaultConstructorMain$TestClassSince: DefaultConstructorMain$TestClassSince()
com.example.DefaultConstructorMain$TestClassUntil
com.example.DefaultConstructorMain$TestClassUntil: java.lang.String s
com.example.DefaultConstructorMain$TestClassUntil: DefaultConstructorMain$TestClassUntil()
com.example.DefaultConstructorMain$TestClassWithJsonAdapter
com.example.DefaultConstructorMain$TestClassWithJsonAdapter: java.lang.String s
com.example.DefaultConstructorMain$TestClassWithJsonAdapter: DefaultConstructorMain$TestClassWithJsonAdapter()
com.example.DefaultConstructorMain$TestClassWithSince
com.example.DefaultConstructorMain$TestClassWithSince: java.lang.String s
com.example.DefaultConstructorMain$TestClassWithSince: DefaultConstructorMain$TestClassWithSince()
com.example.DefaultConstructorMain$TestClassWithUntil
com.example.DefaultConstructorMain$TestClassWithUntil: java.lang.String s
com.example.DefaultConstructorMain$TestClassWithUntil: DefaultConstructorMain$TestClassWithUntil()

~~~

**Assistant**

~~~
Under ProGuard every rule matches as intended. Now I'll finish the guide and run the full suite, including Java 17 for the record test.
~~~

#### 38. edit

~~~
{
 "path": "/testbed/Troubleshooting.md",
 "old": "Note: If the class which you are trying to deserialize is actually abstract, then this exception is probably unrelated to R8 and you will have to implement a custom [`InstanceCreator`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/InstanceCreator.html) or [`TypeAdapter`](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/TypeAdapter.html) which creates an instance of a non-abstract subclass of the class.",
 "new": "Note: Newer Gson versions (> 2.10.1) include default R8 rules which are applied automatically. If the fields of your class are annotated with `@SerializedName` (or another Gson annotation), you might not have to add any R8 rules for the class; make sure you are using the latest Gson version and the latest version of the code shrinking tool."
}
~~~

**Result 38**

~~~
Edited /testbed/Troubleshooting.md (1 replacement(s)).
~~~

#### 39. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson test 2>&1 | tail -30; echo ==17; J=$(ls -d /usr/lib/jvm/java-17-amazon*); JAVA_HOME=$J mvn -o -q -pl gson test 2>&1 | tail -30; ls gson/target/surefire-reports | grep Java17; git status --short; git diff shrinker-test/r8.pro",
 "timeout_s": 900
}
~~~

**Result 39**

~~~
exit code 0, 158.9s
 [proguard] ProGuard, version 7.2.2
==17
 [proguard] ProGuard, version 7.2.2
OpenJDK 64-Bit Server VM warning: Ignoring option --illegal-access=deny; support was removed in 17.0
WARNING: A terminally deprecated method in java.lang.System has been called
WARNING: System::setSecurityManager has been called by com.google.gson.functional.ReflectionAccessTest (file:/testbed/gson/target/test-classes/)
WARNING: Please consider reporting this to the maintainers of com.google.gson.functional.ReflectionAccessTest
WARNING: System::setSecurityManager will be removed in a future release
TEST-com.google.gson.functional.Java17RecordTest.xml
TEST-com.google.gson.internal.bind.Java17ReflectiveTypeAdapterFactoryTest.xml
TEST-com.google.gson.internal.reflect.Java17ReflectionHelperTest.xml
com.google.gson.functional.Java17RecordTest.txt
com.google.gson.internal.bind.Java17ReflectiveTypeAdapterFactoryTest.txt
com.google.gson.internal.reflect.Java17ReflectionHelperTest.txt
 M Troubleshooting.md
 M gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
 M gson/src/main/resources/META-INF/proguard/gson.pro
 M gson/src/test/java/com/google/gson/functional/Java17RecordTest.java
 M gson/src/test/java/com/google/gson/internal/ConstructorConstructorTest.java
 M shrinker-test/proguard.pro
 M shrinker-test/r8.pro
 M shrinker-test/src/main/java/com/example/DefaultConstructorMain.java
 M shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
?? shrinker-test/src/main/java/com/example/NoSerializedNameMain.java
diff --git a/shrinker-test/r8.pro b/shrinker-test/r8.pro
index 690fe339..1da5f661 100644
--- a/shrinker-test/r8.pro
+++ b/shrinker-test/r8.pro
@@ -4,30 +4,17 @@
 ### The following rules are needed for R8 in "full mode", which performs more aggressive optimizations than ProGuard
 ### See https://r8.googlesource.com/r8/+/refs/heads/main/compatibility-faq.md#r8-full-mode

-# Keep the no-args constructor of deserialized classes
--keepclassmembers class com.example.ClassWithDefaultConstructor {
-  <init>();
-}
--keepclassmembers class com.example.GenericClasses$GenericClass {
-  <init>();
-}
--keepclassmembers class com.example.GenericClasses$UsingGenericClass {
-  <init>();
-}
--keepclassmembers class com.example.GenericClasses$GenericUsingGenericClass {
-  <init>();
-}
-
 # For classes with generic type parameter R8 in "full mode" requires to have a keep rule to
 # preserve the generic signature
 -keep,allowshrinking,allowoptimization,allowobfuscation,allowaccessmodification class com.example.GenericClasses$GenericClass
 -keep,allowshrinking,allowoptimization,allowobfuscation,allowaccessmodification class com.example.GenericClasses$GenericUsingGenericClass

 # Don't obfuscate class name, to check it in exception message
--keep,allowshrinking,allowoptimization class com.example.DefaultConstructorMain$TestClass
+-keep,allowshrinking,allowoptimization class com.example.NoSerializedNameMain$TestClassNoArgsConstructor
+-keep,allowshrinking,allowoptimization class com.example.NoSerializedNameMain$TestClassHasArgsConstructor
 # This rule has the side-effect that R8 still removes the no-args constructor, but does not make the class abstract
--keep class com.example.DefaultConstructorMain$TestClassNotAbstract {
-  @com.google.gson.annotations.SerializedName <fields>;
+-keep class com.example.NoSerializedNameMain$TestClassNotAbstract {
+  <fields>;
 }

 # Keep enum constants which are not explicitly used in code

~~~

**Assistant**

~~~
I've improved the default ProGuard / R8 rules, the "Abstract classes can't be instantiated!" message and the Troubleshooting Guide. **The R8 behaviour is untested**, because R8 isn't available offline here; run `mvn clean verify` online before merging.

The full `gson` test suite passes on Java 11 and 17. I also ran ProGuard 7.2.2 by hand with the shrinker module's settings. All 8 ProGuard cases in `ShrinkingIT` pass, and the new rules matched the classes and constructors I intended.

**Default rules (`gson.pro`)**
- A class that is used and has a field with `@SerializedName`, `@Expose`, `@JsonAdapter`, `@Since` or `@Until` is now kept, so R8 should no longer make it abstract. This includes classes without a no-args constructor, such as many Kotlin classes.
- If the class has a no-args constructor, that is kept too, so Gson doesn't need JDK Unsafe.
- The same applies when `@JsonAdapter`, `@Since` or `@Until` is on the class itself.
- Class names can still be obfuscated.
- ProGuard may now keep annotated classes that are never used, because I expect it to apply `-if class *` without checking for usage.

**Exception message**
- For any abstract class, the message now mentions R8 and links to the guide, whether or not constructors remain.

**Troubleshooting Guide**
- It now treats "abstract in your source code" and "made abstract by R8" as separate cases.
- It recommends `-keep` instead of `-keepclassmembers`, and explains `<init>(...)` and its reliance on Unsafe.
- It suggests `@Keep` for Android and mentions the new default rules.

**Tests**
- Some existing expectations had to change because they asserted the old behaviour:
  - The abstract-class messages in `ConstructorConstructorTest` and `Java17RecordTest`.
  - The R8 cases in `ShrinkingIT` that expected `@SerializedName` classes to fail.
- The unchanged versions of those tests will fail against this patch.
- In `shrinker-test`, I added cases for each annotation and a new `NoSerializedNameMain` for classes without annotations. I also removed the R8 test rules that the defaults should now cover.
~~~

Session completed.
