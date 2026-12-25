# google__gson-1904

Local evaluation result: resolved.

Submitted patch SHA-256: `cc940a9d6ce2944e93cd9f444d428e168e1c8a2cac009406888c23e91ce24445`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short && grep -rln "ConstructorConstructor\|UnsafeAllocator" --include=*.java --include=*.md . && cat gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java gson/src/main/java/com/google/gson/internal/UnsafeAllocator.java && grep -rn "new ConstructorConstructor\|new Gson(.\+\|new Excluder" --include=*.java . | head -30
~~~

**Result 1**

~~~
exit code 0, 0.5s
97938283 Remove explicit ProGuard plugin dependencies (#2041)
abd2191b Add READMEs to Maven modules (#2039)
6ffcdf30 Fix Javadoc warnings and errors (#2040)
6dfbdc86 Bump jackson-databind from 2.13.0 to 2.13.1 (#2036)
1dd150e8 Bump proguard-maven-plugin from 2.5.2 to 2.5.3 (#2037)
./gson/src/main/java/com/google/gson/Gson.java
./gson/src/main/java/com/google/gson/internal/UnsafeAllocator.java
./gson/src/main/java/com/google/gson/internal/bind/CollectionTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
./gson/src/test/java/com/google/gson/internal/UnsafeAllocatorInstantiationTest.java
./extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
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

import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Type;
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Collection;
import java.util.EnumSet;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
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

import com.google.gson.InstanceCreator;
import com.google.gson.JsonIOException;
import com.google.gson.internal.reflect.ReflectionHelper;
import com.google.gson.reflect.TypeToken;

/**
 * Returns a function that can construct an instance of a requested type.
 */
public final class ConstructorConstructor {
  private final Map<Type, InstanceCreator<?>> instanceCreators;

  public ConstructorConstructor(Map<Type, InstanceCreator<?>> instanceCreators) {
    this.instanceCreators = instanceCreators;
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

    ObjectConstructor<T> defaultConstructor = newDefaultConstructor(rawType);
    if (defaultConstructor != null) {
      return defaultConstructor;
    }

    ObjectConstructor<T> defaultImplementation = newDefaultImplementationConstructor(type, rawType);
    if (defaultImplementation != null) {
      return defaultImplementation;
    }

    // finally try unsafe
    return newUnsafeAllocator(type, rawType);
  }

  private <T> ObjectConstructor<T> newDefaultConstructor(Class<? super T> rawType) {
    final Constructor<? super T> constructor;
    try {
      constructor = rawType.getDeclaredConstructor();
    } catch (NoSuchMethodException e) {
      return null;
    }

    final String exceptionMessage = ReflectionHelper.tryMakeAccessible(constructor);
    if (exceptionMessage != null) {
      /*
       * Create ObjectConstructor which throws exception.
       * This keeps backward compatibility (compared to returning `null` which
       * would then choose another way of creating object).
       * And it supports types which are only serialized but not deserialized
       * (compared to directly throwing exception here), e.g. when runtime type
       * of object is inaccessible, but compile-time type is accessible.
       */
      return new ObjectConstructor<T>() {
        @Override
        public T construct() {
          // New exception is created every time to avoid keeping reference
          // to exception with potentially long stack trace, causing a
          // memory leak
          throw new JsonIOException(exceptionMessage);
        }
      };
    }

    return new ObjectConstructor<T>() {
      @SuppressWarnings("unchecked") // T is the same raw type as is requested
      @Override public T construct() {
        try {
          return (T) constructor.newInstance();
        } catch (InstantiationException e) {
          // TODO: JsonParseException ?
          throw new RuntimeException("Failed to invoke " + constructor + " with no args", e);
        } catch (InvocationTargetException e) {
          // TODO: don't wrap if cause is unchecked!
          // TODO: JsonParseException ?
          throw new RuntimeException("Failed to invoke " + constructor + " with no args",

...[2230 characters omitted]...
erride public T construct() {
            return (T) new ConcurrentSkipListMap<Object, Object>();
          }
        };
      } else if (ConcurrentMap.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new ConcurrentHashMap<Object, Object>();
          }
        };
      } else if (SortedMap.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new TreeMap<Object, Object>();
          }
        };
      } else if (type instanceof ParameterizedType && !(String.class.isAssignableFrom(
          TypeToken.get(((ParameterizedType) type).getActualTypeArguments()[0]).getRawType()))) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new LinkedHashMap<Object, Object>();
          }
        };
      } else {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new LinkedTreeMap<String, Object>();
          }
        };
      }
    }

    return null;
  }

  private <T> ObjectConstructor<T> newUnsafeAllocator(
      final Type type, final Class<? super T> rawType) {
    return new ObjectConstructor<T>() {
      private final UnsafeAllocator unsafeAllocator = UnsafeAllocator.create();
      @SuppressWarnings("unchecked")
      @Override public T construct() {
        try {
          Object newInstance = unsafeAllocator.newInstance(rawType);
          return (T) newInstance;
        } catch (Exception e) {
          throw new RuntimeException(("Unable to invoke no-args constructor for " + type + ". "
              + "Registering an InstanceCreator with Gson for this type may fix this problem."), e);
        }
      }
    };
  }

  @Override public String toString() {
    return instanceCreators.toString();
  }
}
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

import java.io.ObjectInputStream;
import java.io.ObjectStreamClass;
import java.lang.reflect.Field;
import java.lang.reflect.Method;
import java.lang.reflect.Modifier;

/**
 * Do sneaky things to allocate objects without invoking their constructors.
 *
 * @author Joel Leitch
 * @author Jesse Wilson
 */
public abstract class UnsafeAllocator {
  public abstract <T> T newInstance(Class<T> c) throws Exception;

  public static UnsafeAllocator create() {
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
    }

    // give up
    return new UnsafeAllocator() {
      @Override
      public <T> T newInstance(Class<T> c) {
        throw new UnsupportedOperationException("Cannot allocate " + c);
      }
    };
  }

  /**
   * Check if the class can be instantiated by unsafe allocator. If the instance has interface or abstract modifiers
   * throw an {@link java.lang.UnsupportedOperationException}
   * @param c instance of the class to be checked
   */
  static void assertInstantiable(Class<?> c) {
    int modifiers = c.getModifiers();
    if (Modifier.isInterface(modifiers)) {
      throw new UnsupportedOperationException("Interface can't be instantiated! Interface name: " + c.getName());
    }
    if (Modifier.isAbstract(modifiers)) {
      throw new UnsupportedOperationException("Abstract class can't be instantiated! Class name: " + c.getName());
    }
  }
}
./metrics/src/main/java/com/google/gson/metrics/BagOfPrimitivesDeserializationBenchmark.java:43:    this.gson = new Gson();
./metrics/src/main/java/com/google/gson/metrics/SerializationBenchmark.java:43:    this.gson = pretty ? new GsonBuilder().setPrettyPrinting().create() : new Gson();
./metrics/src/main/java/com/google/gson/metrics/CollectionsDeserializationBenchmark.java:46:    this.gson = new Gson();
./gson/src/main/java/com/google/gson/Gson.java:67: * <p>You can create a Gson instance by invoking {@code new Gson()} if the default configuration
./gson/src/main/java/com/google/gson/Gson.java:75: * Gson gson = new Gson(); // Or use new GsonBuilder().create();
./gson/src/main/java/com/google/gson/Gson.java:91: * Gson gson = new Gson();
./gson/src/main/java/com/google/gson/Gson.java:209:    this.constructorConstructor = new ConstructorConstructor(instanceCreators);
./gson/src/main/java/com/google/gson/internal/Excluder.java:52:  public static final Excluder DEFAULT = new Excluder();
./gson/src/main/java/com/google/gson/annotations/SerializedName.java:54: * Gson gson = new Gson();
./gson/src/main/java/com/google/gson/annotations/Since.java:45: * <p>If you created Gson with {@code new Gson()}, the {@code toJson()} and {@code fromJson()}
./gson/src/main/java/com/google/gson/annotations/Expose.java:43: * If you created Gson with {@code new Gson()}, the {@code toJson()} and {@code fromJson()}
./gson/src/main/java/com/google/gson/annotations/Until.java:46: * <p>If you created Gson with {@code new Gson()}, the {@code toJson()} and {@code fromJson()}
./gson/src/main/java/com/google/gson/package-info.java:6: * {@code new Gson()} (using default settings) or by using {@link com.google.gson.GsonBuilder}
./gson/src/main/java/com/google/gson/GsonBuilder.java:48: * use {@code new Gson()}. {@code GsonBuilder} is best used by creating it, and then invoking its
./gson/src/main/java/com/google/gson/GsonBuilder.java:626:    return new Gson(excluder, fieldNamingPolicy, instanceCreators,
./gson/src/test/java/com/google/gson/metrics/PerformanceTest.java:50:    gson = new Gson();
./gson/src/test/java/com/google/gson/metrics/PerformanceTest.java:273:    Gson gson = new Gson();
./gson/src/test/java/com/google/gson/JsonObjectTest.java:119:    String json = new Gson().toJson(jsonObj);
./gson/src/test/java/com/google/gson/JsonObjectTest.java:129:    assertEquals("{\"\":true}", new Gson().toJson(jsonObj));
./gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:52:    TypeAdapter<Foo1> adapter = new Gson().getAdapter(Foo1.class);
./gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:96:    TypeAdapter<TestType> adapter = new Gson().getAdapter(TestType.class);
./gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:102:    TypeAdapter<TestType2> adapter = new Gson().getAdapter(TestType2.class);
./gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:198:    TypeAdapter<Date> adapter = adapterFactory.create(new Gson(), TypeToken.get(Date.class));
./gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:28:    gson = new Gson();
./gson/src/test/java/com/google/gson/DefaultInetAddressTypeAdapterTest.java:34:    gson = new Gson();
./gson/src/test/java/com/google/gson/MixedStreamTest.java:51:    Gson gson = new Gson();
./gson/src/test/java/com/google/gson/MixedStreamTest.java:66:    Gson gson = new Gson();
./gson/src/test/java/com/google/gson/MixedStreamTest.java:78:    Gson gson = new Gson();
./gson/src/test/java/com/google/gson/MixedStreamTest.java:92:    Gson gson = new Gson();
./gson/src/test/java/com/google/gson/MixedStreamTest.java:110:    Gson gson = new Gson();

~~~

#### 2. bash

~~~
cd /testbed && cat gson/src/main/java/com/google/gson/GsonBuilder.java && sed -n 100,420p gson/src/main/java/com/google/gson/Gson.java
~~~

**Result 2**

~~~
exit code 0, 0.3s
/*
 * Copyright (C) 2008 Google Inc.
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

package com.google.gson;

import java.lang.reflect.Type;
import java.text.DateFormat;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import com.google.gson.internal.$Gson$Preconditions;
import com.google.gson.internal.Excluder;
import com.google.gson.internal.bind.DefaultDateTypeAdapter;
import com.google.gson.internal.bind.TreeTypeAdapter;
import com.google.gson.internal.bind.TypeAdapters;
import com.google.gson.internal.sql.SqlTypesSupport;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;

import static com.google.gson.Gson.DEFAULT_COMPLEX_MAP_KEYS;
import static com.google.gson.Gson.DEFAULT_ESCAPE_HTML;
import static com.google.gson.Gson.DEFAULT_JSON_NON_EXECUTABLE;
import static com.google.gson.Gson.DEFAULT_LENIENT;
import static com.google.gson.Gson.DEFAULT_PRETTY_PRINT;
import static com.google.gson.Gson.DEFAULT_SERIALIZE_NULLS;
import static com.google.gson.Gson.DEFAULT_SPECIALIZE_FLOAT_VALUES;

/**
 * <p>Use this builder to construct a {@link Gson} instance when you need to set configuration
 * options other than the default. For {@link Gson} with default configuration, it is simpler to
 * use {@code new Gson()}. {@code GsonBuilder} is best used by creating it, and then invoking its
 * various configuration methods, and finally calling create.</p>
 *
 * <p>The following is an example shows how to use the {@code GsonBuilder} to construct a Gson
 * instance:
 *
 * <pre>
 * Gson gson = new GsonBuilder()
 *     .registerTypeAdapter(Id.class, new IdTypeAdapter())
 *     .enableComplexMapKeySerialization()
 *     .serializeNulls()
 *     .setDateFormat(DateFormat.LONG)
 *     .setFieldNamingPolicy(FieldNamingPolicy.UPPER_CAMEL_CASE)
 *     .setPrettyPrinting()
 *     .setVersion(1.0)
 *     .create();
 * </pre>
 *
 * <p>NOTES:
 * <ul>
 * <li> the order of invocation of configuration methods does not matter.</li>
 * <li> The default serialization of {@link Date} and its subclasses in Gson does
 *  not contain time-zone information. So, if you are using date/time instances,
 *  use {@code GsonBuilder} and its {@code setDateFormat} methods.</li>
 * </ul>
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 * @author Jesse Wilson
 */
public final class GsonBuilder {
  private Excluder excluder = Excluder.DEFAULT;
  private LongSerializationPolicy longSerializationPolicy = LongSerializationPolicy.DEFAULT;
  private FieldNamingStrategy fieldNamingPolicy = FieldNamingPolicy.IDENTITY;
  private final Map<Type, InstanceCreator<?>> instanceCreators
      = new HashMap<Type, InstanceCreator<?>>();
  private final List<TypeAdapterFactory> factories = new ArrayList<TypeAdapterFactory>();
  /** tree-style hierarchy factories. These come after factories for backwards compatibility. */
  private final List<TypeAdapterFactory> hierarchyFactories = new ArrayList<TypeAdapterFactory>();
  private boolean serializeNulls = DEFAULT_SERIALIZE_NULLS;
  private String datePattern;
  private int dateStyle = DateFormat.DEFAULT;
  private int timeStyle = DateFormat.DEFAULT;
  private boolean complexMapKeySerialization = DEFAULT_COMPLEX_MAP_KEYS;
  private boolean serializeSpecialFloatingPointValues = DEFAULT_SPECIALIZE_FLOAT_VALUES;
  private boolean escapeHtmlChars = DEFAULT_ESCAPE_HTML;
  private boolean prettyPrinting = DEFAULT_PRETTY_PRINT;
  private boolean generateNonExecutableJson = DEFAULT_JSON_NON_EXECUTABLE;
  private boolean lenient = DEFAULT_LENIENT;
  private ToNumberStrategy objectToNumberStrategy = ToNumberPolicy.DOUBLE;
  private ToNumberStrategy numberToNumberStrategy = ToNumberPolicy.LAZILY_PARSED_NUMBER;

  /**
   * Creates a GsonBuilder instance that can be used to build Gson with various configuration
   * settings. GsonBuilder follows the builder pattern, and it is typically used by first
   * invoking various configuration methods to set desired options, and finally calling
   * {@link #create()}.
   */
  public GsonBuilder() {
  }

  /**
   * Constructs a GsonBuilder instance from a Gson instance. The newly constructed GsonBuilder
   * has the same configuration as the previously built Gson instance.
   *
   * @param gson the gson instance whose configuration should by applied to a new GsonBuilder.
   */
  GsonBuilder(Gson gson) {
    this.excluder = gson.excluder;
    this.fieldNamingPolicy = gson.fieldNamingStrategy;
    this.instanceCreators.putAll(gson.instanceCreators);
    this.serializeNulls = gson.serializeNulls;
    this.complexMapKeySerialization = gson.complexMapKeySerialization;
    this.generateNonExecutableJson = gson.generateNonExecutableJson;
    this.escapeHtmlChars = gson.htmlSafe;
    this.prettyPrinting = gson.prettyPrinting;
    this.lenient = gson.lenient;
    this.serializeSpecialFloatingPointValues = gson.serializeSpecialFloatingPointValues;
    this.longSerializationPolicy = gson.longSerializationPolicy;
    this.datePattern = gson.datePattern;
    this.dateStyle = gson.dateStyle;
    this.timeStyle = gson.timeStyle;
    this.factories.addAll(gson.builderFactories);
    this.hierarchyFactories.addAll(gson.builderHierarchyFactories);
    this.objectToNumberStrategy = gson.objectToNumberStrategy;
    this.numberToNumberStrategy = gson.numberToNumberStrategy;
  }

  /**
   * Configures Gson to enable versioning support.
   *
   * @param ignoreVe
...[26978 characters omitted]...
code>&quot;versionNumber&quot;</code> in
   *   Json. The same rules are applied for mapping incoming Json to the Java classes. You can
   *   change this policy through {@link GsonBuilder#setFieldNamingPolicy(FieldNamingPolicy)}.</li>
   *   <li>By default, Gson excludes <code>transient</code> or <code>static</code> fields from
   *   consideration for serialization and deserialization. You can change this behavior through
   *   {@link GsonBuilder#excludeFieldsWithModifiers(int...)}.</li>
   * </ul>
   */
  public Gson() {
    this(Excluder.DEFAULT, FieldNamingPolicy.IDENTITY,
        Collections.<Type, InstanceCreator<?>>emptyMap(), DEFAULT_SERIALIZE_NULLS,
        DEFAULT_COMPLEX_MAP_KEYS, DEFAULT_JSON_NON_EXECUTABLE, DEFAULT_ESCAPE_HTML,
        DEFAULT_PRETTY_PRINT, DEFAULT_LENIENT, DEFAULT_SPECIALIZE_FLOAT_VALUES,
        LongSerializationPolicy.DEFAULT, null, DateFormat.DEFAULT, DateFormat.DEFAULT,
        Collections.<TypeAdapterFactory>emptyList(), Collections.<TypeAdapterFactory>emptyList(),
        Collections.<TypeAdapterFactory>emptyList(), ToNumberPolicy.DOUBLE, ToNumberPolicy.LAZILY_PARSED_NUMBER);
  }

  Gson(Excluder excluder, FieldNamingStrategy fieldNamingStrategy,
      Map<Type, InstanceCreator<?>> instanceCreators, boolean serializeNulls,
      boolean complexMapKeySerialization, boolean generateNonExecutableGson, boolean htmlSafe,
      boolean prettyPrinting, boolean lenient, boolean serializeSpecialFloatingPointValues,
      LongSerializationPolicy longSerializationPolicy, String datePattern, int dateStyle,
      int timeStyle, List<TypeAdapterFactory> builderFactories,
      List<TypeAdapterFactory> builderHierarchyFactories,
      List<TypeAdapterFactory> factoriesToBeAdded,
          ToNumberStrategy objectToNumberStrategy, ToNumberStrategy numberToNumberStrategy) {
    this.excluder = excluder;
    this.fieldNamingStrategy = fieldNamingStrategy;
    this.instanceCreators = instanceCreators;
    this.constructorConstructor = new ConstructorConstructor(instanceCreators);
    this.serializeNulls = serializeNulls;
    this.complexMapKeySerialization = complexMapKeySerialization;
    this.generateNonExecutableJson = generateNonExecutableGson;
    this.htmlSafe = htmlSafe;
    this.prettyPrinting = prettyPrinting;
    this.lenient = lenient;
    this.serializeSpecialFloatingPointValues = serializeSpecialFloatingPointValues;
    this.longSerializationPolicy = longSerializationPolicy;
    this.datePattern = datePattern;
    this.dateStyle = dateStyle;
    this.timeStyle = timeStyle;
    this.builderFactories = builderFactories;
    this.builderHierarchyFactories = builderHierarchyFactories;
    this.objectToNumberStrategy = objectToNumberStrategy;
    this.numberToNumberStrategy = numberToNumberStrategy;

    List<TypeAdapterFactory> factories = new ArrayList<TypeAdapterFactory>();

    // built-in type adapters that cannot be overridden
    factories.add(TypeAdapters.JSON_ELEMENT_FACTORY);
    factories.add(ObjectTypeAdapter.getFactory(objectToNumberStrategy));

    // the excluder must precede all adapters that handle user-defined types
    factories.add(excluder);

    // users' type adapters
    factories.addAll(factoriesToBeAdded);

    // type adapters for basic platform types
    factories.add(TypeAdapters.STRING_FACTORY);
    factories.add(TypeAdapters.INTEGER_FACTORY);
    factories.add(TypeAdapters.BOOLEAN_FACTORY);
    factories.add(TypeAdapters.BYTE_FACTORY);
    factories.add(TypeAdapters.SHORT_FACTORY);
    TypeAdapter<Number> longAdapter = longAdapter(longSerializationPolicy);
    factories.add(TypeAdapters.newFactory(long.class, Long.class, longAdapter));
    factories.add(TypeAdapters.newFactory(double.class, Double.class,
            doubleAdapter(serializeSpecialFloatingPointValues)));
    factories.add(TypeAdapters.newFactory(float.class, Float.class,
            floatAdapter(serializeSpecialFloatingPointValues)));
    factories.add(NumberTypeAdapter.getFactory(numberToNumberStrategy));
    factories.add(TypeAdapters.ATOMIC_INTEGER_FACTORY);
    factories.add(TypeAdapters.ATOMIC_BOOLEAN_FACTORY);
    factories.add(TypeAdapters.newFactory(AtomicLong.class, atomicLongAdapter(longAdapter)));
    factories.add(TypeAdapters.newFactory(AtomicLongArray.class, atomicLongArrayAdapter(longAdapter)));
    factories.add(TypeAdapters.ATOMIC_INTEGER_ARRAY_FACTORY);
    factories.add(TypeAdapters.CHARACTER_FACTORY);
    factories.add(TypeAdapters.STRING_BUILDER_FACTORY);
    factories.add(TypeAdapters.STRING_BUFFER_FACTORY);
    factories.add(TypeAdapters.newFactory(BigDecimal.class, TypeAdapters.BIG_DECIMAL));
    factories.add(TypeAdapters.newFactory(BigInteger.class, TypeAdapters.BIG_INTEGER));
    factories.add(TypeAdapters.URL_FACTORY);
    factories.add(TypeAdapters.URI_FACTORY);
    factories.add(TypeAdapters.UUID_FACTORY);
    factories.add(TypeAdapters.CURRENCY_FACTORY);
    factories.add(TypeAdapters.LOCALE_FACTORY);
    factories.add(TypeAdapters.INET_ADDRESS_FACTORY);
    factories.add(TypeAdapters.BIT_SET_FACTORY);
    factories.add(DateTypeAdapter.FACTORY);
    factories.add(TypeAdapters.CALENDAR_FACTORY);

    if (SqlTypesSupport.SUPPORTS_SQL_TYPES) {
      factories.add(SqlTypesSupport.TIME_FACTORY);
      factories.add(SqlTypesSupport.DATE_FACTORY);
      factories.add(SqlTypesSupport.TIMESTAMP_FACTORY);
    }

    factories.add(ArrayTypeAdapter.FACTORY);
    factories.add(TypeAdapters.CLASS_FACTORY);

    // type adapters for composite and user-defined types
    factories.add(new CollectionTypeAdapterFactory(constructorConstructor));
    factories.add(new MapTypeAdapterFactory(constructorConstructor, complexMapKeySerialization));
    this.jsonAdapterFactory = new JsonAdapterAnnotationTypeAdapterFactory(constructorConstructor);
    factories.add(jsonAdapterFactory);
    factories.add(TypeAdapters.ENUM_FACTORY);
    factories.add(new ReflectiveTypeAdapterFactory(
        constructorConstructor, fieldNamingStrategy, excluder, jsonAdapterFactory));

    this.factories = Collections.unmodifiableList(factories);
  }

  /**
   * Returns a new GsonBuilder containing all custom factories and configuration used by the current
   * instance.
   *
   * @return a GsonBuilder instance.
   */
  public GsonBuilder newBuilder() {
    return new GsonBuilder(this);
  }

  /**
   * @deprecated This method by accident exposes an internal Gson class; it might be removed in a
   * future version.
   */
  @Deprecated
  public Excluder excluder() {
    return excluder;
  }

  /**
   * Returns the field naming strategy used by this Gson instance.
   *
   * @see GsonBuilder#setFieldNamingStrategy(FieldNamingStrategy)
   */
  public FieldNamingStrategy fieldNamingStrategy() {
    return fieldNamingStrategy;
  }

  /**
   * Returns whether this Gson instance is serializing JSON object properties with
   * {@code null} values, or just omits them.
   *
   * @see GsonBuilder#serializeNulls()
   */
  public boolean serializeNulls() {
    return serializeNulls;
  }

  /**
   * Returns whether this Gson instance produces JSON output which is
   * HTML-safe, that means all HTML characters are escaped.
   *
   * @see GsonBuilder#disableHtmlEscaping()
   */
  public boolean htmlSafe() {
    return htmlSafe;
  }

  private TypeAdapter<Number> doubleAdapter(boolean serializeSpecialFloatingPointValues) {
    if (serializeSpecialFloatingPointValues) {
      return TypeAdapters.DOUBLE;
    }
    return new TypeAdapter<Number>() {
      @Override public Double read(JsonReader in) throws IOException {
        if (in.peek() == JsonToken.NULL) {
          in.nextNull();
          return null;
        }
        return in.nextDouble();
      }
      @Override public void write(JsonWriter out, Number value) throws IOException {
        if (value == null) {
          out.nullValue();
          return;
        }
        double doubleValue = value.doubleValue();
        checkValidFloatingPoint(doubleValue);
        out.value(value);
      }
    };
  }

  private TypeAdapter<Number> floatAdapter(boolean serializeSpecialFloatingPointValues) {
    if (serializeSpecialFloatingPointValues) {
      return TypeAdapters.FLOAT;
    }
    return new TypeAdapter<Number>() {
      @Override public Float read(JsonReader in) throws IOException {
        if (in.peek() == JsonToken.NULL) {
          in.nextNull();
          return null;
        }
        return (float) in.nextDouble();
      }
      @Override public void write(JsonWriter out, Number value) throws IOException {
        if (value == null) {
          out.nullValue();
          return;
        }
        float floatValue = value.floatValue();
        checkValidFloatingPoint(floatValue);
        out.value(value);
      }
    };
  }

  static void checkValidFloatingPoint(double value) {
    if (Double.isNaN(value) || Double.isInfinite(value)) {
      throw new IllegalArgumentException(value
          + " is not a valid double value as per JSON specification. To override this"
          + " behavior, use GsonBuilder.serializeSpecialFloatingPointValues() method.");
    }
  }

  private static TypeAdapter<Number> longAdapter(LongSerializationPolicy longSerializationPolicy) {
    if (longSerializationPolicy == LongSerializationPolicy.DEFAULT) {
      return TypeAdapters.LONG;
    }
    return new TypeAdapter<Number>() {
      @Override public Number read(JsonReader in) throws IOException {
        if (in.peek() == JsonToken.NULL) {
          in.nextNull();
          return null;
        }
        return in.nextLong();
      }
      @Override public void write(JsonWriter out, Number value) throws IOException {
        if (value == null) {
          out.nullValue();
          return;
        }
        out.value(value.toString());
      }
    };
  }

  private static TypeAdapter<AtomicLong> atomicLongAdapter(final TypeAdapter<Number> longAdapter) {
    return new TypeAdapter<AtomicLong>() {
      @Override public void write(JsonWriter out, AtomicLong value) throws IOException {

~~~

#### 3. bash

~~~
cd /testbed && cat gson/src/test/java/com/google/gson/GsonBuilderTest.java gson/src/test/java/com/google/gson/GsonTest.java; ls; ls gson/src/test/java/com/google/gson gson/src/test/java/com/google/gson/functional gson/src/test/java/com/google/gson/internal; grep -rn -i "unsafe" --include=*.java --include=*.md . | grep -v "internal/UnsafeAll" | head -40
~~~

**Result 3**

~~~
exit code 0, 0.3s
/*
 * Copyright (C) 2008 Google Inc.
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

package com.google.gson;

import java.lang.reflect.Modifier;
import java.lang.reflect.Type;

import junit.framework.TestCase;

import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;

/**
 * Unit tests for {@link GsonBuilder}.
 *
 * @author Inderjeet Singh
 */
public class GsonBuilderTest extends TestCase {
  private static final TypeAdapter<Object> NULL_TYPE_ADAPTER = new TypeAdapter<Object>() {
    @Override public void write(JsonWriter out, Object value) {
      throw new AssertionError();
    }
    @Override public Object read(JsonReader in) {
      throw new AssertionError();
    }
  };

  public void testCreatingMoreThanOnce() {
    GsonBuilder builder = new GsonBuilder();
    builder.create();
    builder.create();
  }

  public void testExcludeFieldsWithModifiers() {
    Gson gson = new GsonBuilder()
        .excludeFieldsWithModifiers(Modifier.VOLATILE, Modifier.PRIVATE)
        .create();
    assertEquals("{\"d\":\"d\"}", gson.toJson(new HasModifiers()));
  }

  public void testRegisterTypeAdapterForCoreType() {
    Type[] types = {
        byte.class,
        int.class,
        double.class,
        Short.class,
        Long.class,
        String.class,
    };
    for (Type type : types) {
      new GsonBuilder().registerTypeAdapter(type, NULL_TYPE_ADAPTER);
    }
  }

  @SuppressWarnings("unused")
  static class HasModifiers {
    private String a = "a";
    volatile String b = "b";
    private volatile String c = "c";
    String d = "d";
  }

  public void testTransientFieldExclusion() {
    Gson gson = new GsonBuilder()
        .excludeFieldsWithModifiers()
        .create();
    assertEquals("{\"a\":\"a\"}", gson.toJson(new HasTransients()));
  }

  static class HasTransients {
    transient String a = "a";
  }
}
/*
 * Copyright (C) 2016 The Gson Authors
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

package com.google.gson;

import com.google.gson.internal.Excluder;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import com.google.gson.stream.MalformedJsonException;
import java.io.IOException;
import java.io.StringReader;
import java.io.StringWriter;
import java.lang.reflect.Field;
import java.lang.reflect.Type;
import java.text.DateFormat;
import java.util.ArrayList;
import java.util.HashMap;
import junit.framework.TestCase;

/**
 * Unit tests for {@link Gson}.
 *
 * @author Ryan Harter
 */
public final class GsonTest extends TestCase {

  private static final Excluder CUSTOM_EXCLUDER = Excluder.DEFAULT
      .excludeFieldsWithoutExposeAnnotation()
      .disableInnerClassSerialization();

  private static final FieldNamingStrategy CUSTOM_FIELD_NAMING_STRATEGY = new FieldNamingStrategy() {
    @Override public String translateName(Field f) {
      return "foo";
    }
  };

  private static final ToNumberStrategy CUSTOM_OBJECT_TO_NUMBER_STRATEGY = ToNumberPolicy.DOUBLE;
  private static final ToNumberStrategy CUSTOM_NUMBER_TO_NUMBER_STRATEGY = ToNumberPolicy.LAZILY_PARSED_NUMBER;

  public void testOverridesDefaultExcluder() {
    Gson gson = new Gson(CUSTOM_EXCLUDER, CUSTOM_FIELD_NAMING_STRATEGY,
        new HashMap<Type, InstanceCreator<?>>(), true, false, true, false,
        true, true, false, LongSerializationPolicy.DEFAULT, null, DateFormat.DEFAULT,
        DateFormat.DEFAULT, new ArrayList<TypeAdapterFactory>(),
        new ArrayList<TypeAdapterFactory>(), new ArrayList<TypeAdapterFactory>(),
        CUSTOM_OBJECT_TO_NUMBER_STRATEGY, CUSTOM_NUMBER_TO_NUMBER_STRATEGY);

    assertEquals(CUSTOM_EXCLUDER, gson.excluder);
    assertEquals(CUSTOM_FIELD_NAMING_STRATEGY, gson.fieldNamingStrategy());
    assertEquals(true, gson.serializeNulls());
    assertEquals(false, gson.htmlSafe());
  }

  public void testClonedTypeAdapterFactoryListsAreIndependent() {
    Gson original = new Gson(CUSTOM_EXCLUDER, CUSTOM_FIELD_NAMING_STRATEGY,
        new HashMap<Type, InstanceCreator<?>>(), true, false, true, false,
        true, true, false, LongSerializationPolicy.DEFAULT, null, DateFormat.DEFAULT,
        DateFormat.DEFAULT, new ArrayList<TypeAdapterFactory>(),
        new ArrayList<TypeAdapterFactory>(), new ArrayList<TypeAdapterFactory>(),
        CUSTOM_OBJECT_TO_NUMBER_STRATEGY, CUSTOM_NUMBER_TO_NUMBER_STRATEGY);

    Gson clone = original.newBuilder()
        .registerTypeAdapter(Object.class, new TestTypeAdapter())
        .create();

    assertEquals(original.factories.size() + 1, clone.factories.size());
  }

  private static final class TestTypeAdapter extends TypeAdapter<Object> {
    @Override public void write(JsonWriter out, Object value) throws IOException {
      // Test stub.
    }
    @Override public Object read(JsonReader in) throws IOException { return null; }
  }

  public void testNewJsonWriter_Default() throws IOException {
    StringWriter writer = new StringWriter();
    JsonWriter jsonWriter = new Gson().newJsonWriter(writer);
    jsonWriter.beginObject();
    jsonWriter.name("test");
    jsonWriter.nullValue();
    jsonWriter.name("<test2");
    jsonWriter.value(true);
    jsonWriter.endObject();

    try {
      // Additional top-level value
      jsonWriter.value(1);
      fail();
    } catch (IllegalStateException expected) {
      assertEquals("JSON must have only one top-level value.", expected.getMessage());
    }

    jsonWriter.close();
    assertEquals("{\"\\u003ctest2\":true}", writer.toString());
  }

  public void testNewJsonWriter_Custom() throws IOException {
    StringWriter writer = new StringWriter();
    JsonWriter jsonWriter = new GsonBuilder()
      .disableHtmlEscaping()
      .generateNonExecutableJson()
      .setPrettyPrinting()
      .serializeNulls()
      .setLenient()
      .create()
      .newJsonWriter(writer);
    jsonWriter.beginObject();
    jsonWriter.name("test");
    jsonWriter.nullValue();
    jsonWriter.name("<test2");
    jsonWriter.value(true);
    jsonWriter.endObject();

    // Additional top-level value
    jsonWriter.value(1);

    jsonWriter.close();
    assertEquals(")]}'\n{\n  \"test\": null,\n  \"<test2\": true\n}1", writer.toString());
  }

  public void testNewJsonReader_Default() throws IOException {
    String json = "test"; // String without quotes
    JsonReader jsonReader = new Gson().newJsonReader(new StringReader(json));
    try {
      jsonReader.nextString();
      fail();
    } catch (MalformedJsonException expected) {
    }
    jsonReader.close();
  }

  public void testNewJsonReader_Custom() throws IOException {
    String json = "test"; // String without quotes
    JsonReader jsonReader = new GsonBuilder()
      .setLenient()
      .create()
      .newJsonReader(new StringReader(json));
    assertEquals("test", jsonReader.nextString());
    jsonReader.close();
  }
}
CHANGELOG.md
GsonDesignDocument.md
LICENSE
README.md
ReleaseProcess.md
UserGuide.md
build.gradle
codegen
examples
extras
gradle
gradlew
gradlew.bat
gson
lib
metrics
pom.xml
proto
settings.gradle
target
gson/src/test/java/com/google/gson:
CommentsTest.java
DefaultInetAddressTypeAdapterTest.java
DefaultMapJsonSerializerTest.java
ExposeAnnotationExclusionStrategyTest.java
FieldAttributesTest.java
FieldNamingPolicyTest.java
GenericArrayTypeTest.java
GsonBuilderTest.java
GsonTest.java
GsonTypeAdapterTest.java
InnerClassExclusionStrategyTest.java
JavaSerializationTest.java
JsonArrayTest.java
JsonNullTest.java
JsonObjectTest.java
JsonParserTest.java
JsonPrimitiveTest.java
JsonStreamParserTest.java
LongSerializationPolicyTest.java
MixedStreamTest.java
MockExclusionStrategy.java
ObjectTypeAdapterTest.java
OverrideCoreTypeAdaptersTest.java
ParameterizedTypeFixtures.java
ParameterizedTypeTest.java
PrimitiveTypeAdapter.java
ToNumberPolicyTest.java
VersionExclusionStrategyTest.java
common
functional
internal
metrics
reflect
regression
stream

gson/src/test/java/com/google/gson/functional:
ArrayTest.java
CircularReferenceTest.java
CollectionTest.java
ConcurrencyTest.java
CustomDeserializerTest.java
CustomSerializerTest.java
CustomTypeAdaptersTest.java
DefaultTypeAdaptersTest.java
DelegateTypeAdapterTest.java
EnumTest.java
EnumWithObfuscatedTest.java
EscapingTest.java
ExclusionStrategyFunctionalTest.java
ExposeFieldsTest.java
FieldExclusionTest.java
FieldNamingTest.java
GsonVersionDiagnosticsTest.java
InheritanceTest.java
InstanceCreatorTest.java
InterfaceTest.java
InternationalizationTest.java
JavaUtilConcurrentAtomicTest.java
JavaUtilTest.java
JsonAdapterAnnotationOnClassesTest.java
JsonAdapterAnnotationOnFieldsTest.java
JsonAdapterSerializerDeserializerTest.java
JsonArrayTest.java
JsonParserTest.java
JsonTreeTest.java
LeniencyTest.java
MapAsArrayTypeAdapterTest.java
MapTest.java
MoreSpecificTypeSerializationTest.java
NamingPolicyTest.java
NullObjectAndFieldTest.java
ObjectTest.java
ParameterizedTypesTest.java
PrettyPrintingTest.java
PrimitiveCharacterTest.java
PrimitiveTest.java
PrintFormattingTest.java
RawSerializationTest.java
ReadersWritersTest.java
ReflectionAccessTest.java
ReusedTypeVariablesFullyResolveTest.java
RuntimeTypeAdapterFactoryFunctionalTest.java
SecurityTest.java
SerializedNameTest.java
StreamingTypeAdaptersTest.java
StringTest.java
ToNumberPolicyFunctionalTest.java
TreeTypeAdaptersTest.java
TypeAdapterPrecedenceTest.java
TypeHierarchyAdapterTest.java
TypeVariableTest.java
UncategorizedTest.java
VersioningTest.java

gson/src/test/java/com/google/gson/internal:
GsonBuildConfigTest.java
GsonTypesTest.java
JavaVersionTest.java
LazilyParsedNumberTest.java
LinkedTreeMapTest.java
UnsafeAllocatorInstantiationTest.java
bind
sql
./gson/src/main/java/com/google/gson/Gson.java:964:   * Since Type is not parameterized by T, this method is type unsafe and should be used carefully
./gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java:61:  @SuppressWarnings("unchecked") // unsafe! this assumes K is comparable
./gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java:73:  @SuppressWarnings({ "unchecked", "rawtypes" }) // unsafe! if comparator is null, this assumes K is comparable
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:94:    // finally try unsafe
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:95:    return newUnsafeAllocator(type, rawType);
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:236:  private <T> ObjectConstructor<T> newUnsafeAllocator(
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:239:      private final UnsafeAllocator unsafeAllocator = UnsafeAllocator.create();
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:243:          Object newInstance = unsafeAllocator.newInstance(rawType);
./gson/src/main/java/com/google/gson/reflect/TypeToken.java:68:   * Unsafe. Constructs a type literal manually.
./gson/src/main/java/module-info.java:14:	// Optional dependency on jdk.unsupported for JDK's sun.misc.Unsafe
./CHANGELOG.md:21:* Better behaviour with Java 9+ and `Unsafe` if there is a security manager (#1712).
./CHANGELOG.md:48: * Fixed issue https://github.com/google/gson/issues/1305 by removing compile/runtime dependency on `sun.misc.Unsafe`

~~~

#### 4. bash

~~~
cd /testbed && cat extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java | sed -n 17,330p; grep -n -A4 "gson" extras/pom.xml extras/build.gradle 2>/dev/null | head -60; ls extras/src/test/java/com/google/gson/graph
~~~

**Result 4**

~~~
exit code 0, 0.2s
package com.google.gson.graph;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.InstanceCreator;
import com.google.gson.JsonElement;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.internal.ConstructorConstructor;
import com.google.gson.internal.ObjectConstructor;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonToken;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.lang.reflect.Type;
import java.util.HashMap;
import java.util.IdentityHashMap;
import java.util.LinkedList;
import java.util.Map;
import java.util.Queue;

/**
 * Writes a graph of objects as a list of named nodes.
 */
// TODO: proper documentation
@SuppressWarnings("rawtypes")
public final class GraphAdapterBuilder {
  private final Map<Type, InstanceCreator<?>> instanceCreators;
  private final ConstructorConstructor constructorConstructor;

  public GraphAdapterBuilder() {
      this.instanceCreators = new HashMap<Type, InstanceCreator<?>>();
      this.constructorConstructor = new ConstructorConstructor(instanceCreators);
  }
  public GraphAdapterBuilder addType(Type type) {
    final ObjectConstructor<?> objectConstructor = constructorConstructor.get(TypeToken.get(type));
    InstanceCreator<Object> instanceCreator = new InstanceCreator<Object>() {
      public Object createInstance(Type type) {
        return objectConstructor.construct();
      }
    };
    return addType(type, instanceCreator);
  }

  public GraphAdapterBuilder addType(Type type, InstanceCreator<?> instanceCreator) {
    if (type == null || instanceCreator == null) {
      throw new NullPointerException();
    }
    instanceCreators.put(type, instanceCreator);
    return this;
  }

  public void registerOn(GsonBuilder gsonBuilder) {
    Factory factory = new Factory(instanceCreators);
    gsonBuilder.registerTypeAdapterFactory(factory);
    for (Map.Entry<Type, InstanceCreator<?>> entry : instanceCreators.entrySet()) {
      gsonBuilder.registerTypeAdapter(entry.getKey(), factory);
    }
  }

  static class Factory implements TypeAdapterFactory, InstanceCreator {
    private final Map<Type, InstanceCreator<?>> instanceCreators;
    private final ThreadLocal<Graph> graphThreadLocal = new ThreadLocal<Graph>();

    Factory(Map<Type, InstanceCreator<?>> instanceCreators) {
      this.instanceCreators = instanceCreators;
    }

    public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {
      if (!instanceCreators.containsKey(type.getType())) {
        return null;
      }

      final TypeAdapter<T> typeAdapter = gson.getDelegateAdapter(this, type);
      final TypeAdapter<JsonElement> elementAdapter = gson.getAdapter(JsonElement.class);
      return new TypeAdapter<T>() {
        @Override public void write(JsonWriter out, T value) throws IOException {
          if (value == null) {
            out.nullValue();
            return;
          }

          Graph graph = graphThreadLocal.get();
          boolean writeEntireGraph = false;

          /*
           * We have one of two cases:
           *  1. We've encountered the first known object in this graph. Write
           *     out the graph, starting with that object.
           *  2. We've encountered another graph object in the course of #1.
           *     Just write out this object's name. We'll circle back to writing
           *     out the object's value as a part of #1.
           */

          if (graph == null) {
            writeEntireGraph = true;
            graph = new Graph(new IdentityHashMap<Object, Element<?>>());
          }

          @SuppressWarnings("unchecked") // graph.map guarantees consistency between value and T
          Element<T> element = (Element<T>) graph.map.get(value);
          if (element == null) {
            element = new Element<T>(value, graph.nextName(), typeAdapter, null);
            graph.map.put(value, element);
            graph.queue.add(element);
          }

          if (writeEntireGraph) {
            graphThreadLocal.set(graph);
            try {
              out.beginObject();
              Element<?> current;
              while ((current = graph.queue.poll()) != null) {
                out.name(current.id);
                current.write(out);
              }
              out.endObject();
            } finally {
              graphThreadLocal.remove();
            }
          } else {
            out.value(element.id);
          }
        }

        @Override public T read(JsonReader in) throws IOException {
          if (in.peek() == JsonToken.NULL) {
            in.nextNull();
            return null;
          }

          /*
           * Again we have one of two cases:
           *  1. We've encountered the first known object in this graph. Read
           *     the entire graph in as a map from names to their JsonElements.
           *     Then convert the first JsonElement to its Java object.
           *  2. We've encountered another graph object in the course of #1.
           *     Read in its name, then deserialize its value from the
           *     JsonElement in our map. We need to do this lazily because we
           *     don't know which TypeAdapter to use until a value is
           *     encountered in the wild.
           */

          String currentName = null;
          Graph graph = graphThreadLocal.get();
          boolean readEntireGraph = false;

          if (graph == null) {
            graph = new Graph(new HashMap<Object, Element<?>>());
            readEntireGraph = true;

            // read the entire tree into memory
            in.beginObject();
            while (in.hasNext()) {
              String name = in.nextName();
              if (currentName == null) {
                currentName = name;
              }
              JsonElement element = elementAdapter.read(in);
              graph.map.put(name, new Element<T>(null, name, typeAdapter, element));
            }
            in.endObject();
          } else {
            currentName = in.nextString();
          }

          if (readEntireGraph) {
            graphThreadLocal.set(graph);
          }
          try {
            @SuppressWarnings("unchecked") // graph.map guarantees consistency between value and T
            Element<T> element = (Element<T>) graph.map.get(currentName);
            // now that we know the typeAdapter for this name, go from JsonElement to 'T'
            if (element.value == null) {
              element.typeAdapter = typeAdapter;
              element.read(graph);
            }
            return element.value;
          } finally {
            if (readEntireGraph) {
              graphThreadLocal.remove();
            }
          }
        }
      };
    }

    /**
     * Hook for the graph adapter to get a reference to a deserialized value
     * before that value is fully populated. This is useful to deserialize
     * values that directly or indirectly reference themselves: we can hand
     * out an instance before read() returns.
     *
     * <p>Gson should only ever call this method when we're expecting it to;
     * that is only when we've called back into Gson to deserialize a tree.
     */
    @SuppressWarnings("unchecked")
    public Object createInstance(Type type) {
      Graph graph = graphThreadLocal.get();
      if (graph == null || graph.nextCreate == null) {
        throw new IllegalStateException("Unexpected call to createInstance() for " + type);
      }
      InstanceCreator<?> creator = instanceCreators.get(type);
      Object result = creator.createInstance(type);
      graph.nextCreate.value = result;
      graph.nextCreate = null;
      return result;
    }
  }

  static class Graph {
    /**
     * The graph elements. On serialization keys are objects (using an identity
     * hash map) and on deserialization keys are the string names (using a
     * standard hash map).
     */
    private final Map<Object, Element<?>> map;

    /**
     * The queue of elements to write during serialization. Unused during
     * deserialization.
     */
    private final Queue<Element> queue = new LinkedList<Element>();

    /**
     * The instance currently being deserialized. Used as a backdoor between
     * the graph traversal (which needs to know instances) and instance creators
     * which create them.
     */
    private Element nextCreate;

    private Graph(Map<Object, Element<?>> map) {
      this.map = map;
    }

    /**
     * Returns a unique name for an element to be inserted into the graph.
     */
    public String nextName() {
      return "0x" + Integer.toHexString(map.size() + 1);
    }
  }

  /**
   * An element of the graph during serialization or deserialization.
   */
  static class Element<T> {
    /**
     * This element's name in the top level graph object.
     */
    private final String id;

    /**
     * The value if known. During deserialization this is lazily populated.
     */
    private T value;

    /**
     * This element's type adapter if known. During deserialization this is
     * lazily populated.
     */
    private TypeAdapter<T> typeAdapter;

    /**
     * The element to deserialize. Unused in serialization.
     */
    private final JsonElement element;

    Element(T value, String id, TypeAdapter<T> typeAdapter, JsonElement element) {
      this.value = value;
      this.id = id;
      this.typeAdapter = typeAdapter;
      this.element = element;
    }

    void write(JsonWriter out) throws IOException {
      typeAdapter.write(out, value);
    }

    void read(Graph graph) throws IOException {
      if (graph.nextCreate != null) {
        throw new IllegalStateException("Unexpected recursive call to read() for " + id);
      }
      graph.nextCreate = this;
      value = typeAdapter.fromJsonTree(element);
      if (value == null) {
        throw new IllegalStateException("non-null value deserialized to null: " + element);
      }
    }
  }
}
extras/pom.xml:4:    <groupId>com.google.code.gson</groupId>
extras/pom.xml:5:    <artifactId>gson-parent</artifactId>
extras/pom.xml-6-    <version>2.9.0-SNAPSHOT</version>
extras/pom.xml-7-  </parent>
extras/pom.xml-8-
extras/pom.xml:9:  <artifactId>gson-extras</artifactId>
extras/pom.xml-10-  <inceptionYear>2008</inceptionYear>
extras/pom.xml-11-  <name>Gson Extras</name>
extras/pom.xml-12-  <description>Google Gson grab bag of utilities, type adapters, etc.</description>
extras/pom.xml-13-
--
extras/pom.xml:28:      <groupId>com.google.code.gson</groupId>
extras/pom.xml:29:      <artifactId>gson</artifactId>
extras/pom.xml-30-      <version>${project.parent.version}</version>
extras/pom.xml-31-    </dependency>
extras/pom.xml-32-    <dependency>
extras/pom.xml-33-      <groupId>javax.annotation</groupId>
GraphAdapterBuilderTest.java

~~~

#### 5. bash

~~~
cd /testbed && grep -n -i "setLenient\|disableHtml\|InstanceCreator\|no-arg\|default constructor\|no-args\|ReflectionAccess" -r UserGuide.md README.md GsonDesignDocument.md gson/README.md; head -30 CHANGELOG.md; sed -n 560,660p gson/src/main/java/com/google/gson/GsonBuilder.java; sed -n 100,185p gson/src/main/java/com/google/gson/Gson.java; sed -n 20,60p gson/src/main/java/com/google/gson/InstanceCreator.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
UserGuide.md:24:     * [InstanceCreator for a Parameterized Type](#TOC-InstanceCreator-for-a-Parameterized-Type)
UserGuide.md:125:    // no-args constructor
UserGuide.md:160:Gson can also deserialize static nested classes. However, Gson can **not** automatically deserialize the **pure inner classes since their no-args constructor also need a reference to the containing Object** which is not available at the time of deserialization. You can address this problem by either making the inner class static or by providing a custom InstanceCreator for it. Here is an example:
UserGuide.md:182:public class InstanceCreatorForB implements InstanceCreator<A.B> {
UserGuide.md:184:  public InstanceCreatorForB(A a)  {
UserGuide.md:321:* Instance Creators: Not needed if no-args constructor is available or a deserializer is registered
UserGuide.md:328:gson.registerTypeAdapter(MyType.class, new MyInstanceCreator());
UserGuide.md:378:Well-behaved classes that are meant for serialization and deserialization should have a no-argument constructor.
UserGuide.md:382:Typically, Instance Creators are needed when you are dealing with a library class that does NOT define a no-argument constructor
UserGuide.md:387:private class MoneyInstanceCreator implements InstanceCreator<Money> {
UserGuide.md:399:#### <a name="TOC-InstanceCreator-for-a-Parameterized-Type"></a>InstanceCreator for a Parameterized Type
UserGuide.md:407:class MyListInstanceCreator implements InstanceCreator<MyList<?>> {
UserGuide.md:428:class IdInstanceCreator implements InstanceCreator<Id<?>> {
GsonDesignDocument.md:27:To solve the problem of supporting unmodifiable types, we use custom instance creators. So, if you want to use a library types that does not define a default constructor (for example, Money class), then you can register an instance creator that returns a dummy instance when asked.
GsonDesignDocument.md:45:Gson can be constructed in two ways: by invoking new Gson() or by using a GsonBuilder. We chose to provide a simple no-args constructor to handle simple use-cases for Gson where you want to use default options, and quickly want to get going with writing code. For all other situations, where you need to configure Gson with options such as formatters, version controls etc, we use a builder pattern. The builder pattern allows a user to specify multiple optional settings for what essentially become constructor parameters for Gson.
Change Log
==========

## Version 2.8.9

* Make OSGi bundle's dependency on `sun.misc` optional (#1993).
* Deprecate `Gson.excluder()` exposing internal `Excluder` class (#1986).
* Prevent Java deserialization of internal classes (#1991).
* Improve number strategy implementation (#1987).
* Fix LongSerializationPolicy null handling being inconsistent with Gson (#1990).
* Support arbitrary Number implementation for Object and Number deserialization (#1290).
* Bump proguard-maven-plugin from 2.4.0 to 2.5.1 (#1980).
* Don't exclude static local classes (#1969).
* Fix `RuntimeTypeAdapterFactory` depending on internal `Streams` class (#1959).
* Improve Maven build (#1964).
* Make dependency on `java.sql` optional (#1707).

## Version 2.8.8

* Fixed issue with recursive types (#1390).
* Better behaviour with Java 9+ and `Unsafe` if there is a security manager (#1712).
* `EnumTypeAdapter` now works better when ProGuard has obfuscated enum fields (#1495).

## Version 2.8.7

* Fixed `ISO8601UtilsTest` failing on systems with UTC+X.
* Improved javadoc for `JsonStreamParser`.
* Updated proguard.cfg (#1693).
* Fixed `IllegalStateException` in `JsonTreeWriter` (#1592).
* Added `JsonArray.isEmpty()` (#1640).
   * type hierarchy, it is overridden. If a type adapter is registered for a specific type in
   * the type hierarchy, it will be invoked instead of the one registered for the type hierarchy.
   *
   * @param baseType the class definition for the type adapter being registered for the base class
   *        or interface
   * @param typeAdapter This object must implement at least one of {@link TypeAdapter},
   *        {@link JsonSerializer} or {@link JsonDeserializer} interfaces.
   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
   * @since 1.7
   */
  @SuppressWarnings({"unchecked", "rawtypes"})
  public GsonBuilder registerTypeHierarchyAdapter(Class<?> baseType, Object typeAdapter) {
    $Gson$Preconditions.checkArgument(typeAdapter instanceof JsonSerializer<?>
        || typeAdapter instanceof JsonDeserializer<?>
        || typeAdapter instanceof TypeAdapter<?>);
    if (typeAdapter instanceof JsonDeserializer || typeAdapter instanceof JsonSerializer) {
      hierarchyFactories.add(TreeTypeAdapter.newTypeHierarchyFactory(baseType, typeAdapter));
    }
    if (typeAdapter instanceof TypeAdapter<?>) {
      factories.add(TypeAdapters.newTypeHierarchyFactory(baseType, (TypeAdapter)typeAdapter));
    }
    return this;
  }

  /**
   * Section 2.4 of <a href="http://www.ietf.org/rfc/rfc4627.txt">JSON specification</a> disallows
   * special double values (NaN, Infinity, -Infinity). However,
   * <a href="http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf">Javascript
   * specification</a> (see section 4.3.20, 4.3.22, 4.3.23) allows these values as valid Javascript
   * values. Moreover, most JavaScript engines will accept these special values in JSON without
   * problem. So, at a practical level, it makes sense to accept these values as valid JSON even
   * though JSON specification disallows them.
   *
   * <p>Gson always accepts these special values during deserialization. However, it outputs
   * strictly compliant JSON. Hence, if it encounters a float value {@link Float#NaN},
   * {@link Float#POSITIVE_INFINITY}, {@link Float#NEGATIVE_INFINITY}, or a double value
   * {@link Double#NaN}, {@link Double#POSITIVE_INFINITY}, {@link Double#NEGATIVE_INFINITY}, it
   * will throw an {@link IllegalArgumentException}. This method provides a way to override the
   * default behavior when you know that the JSON receiver will be able to handle these special
   * values.
   *
   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
   * @since 1.3
   */
  public GsonBuilder serializeSpecialFloatingPointValues() {
    this.serializeSpecialFloatingPointValues = true;
    return this;
  }

  /**
   * Creates a {@link Gson} instance based on the current configuration. This method is free of
   * side-effects to this {@code GsonBuilder} instance and hence can be called multiple times.
   *
   * @return an instance of Gson configured with the options currently set in this builder
   */
  public Gson create() {
    List<TypeAdapterFactory> factories = new ArrayList<TypeAdapterFactory>(this.factories.size() + this.hierarchyFactories.size() + 3);
    factories.addAll(this.factories);
    Collections.reverse(factories);

    List<TypeAdapterFactory> hierarchyFactories = new ArrayList<TypeAdapterFactory>(this.hierarchyFactories);
    Collections.reverse(hierarchyFactories);
    factories.addAll(hierarchyFactories);

    addTypeAdaptersForDate(datePattern, dateStyle, timeStyle, factories);

    return new Gson(excluder, fieldNamingPolicy, instanceCreators,
        serializeNulls, complexMapKeySerialization,
        generateNonExecutableJson, escapeHtmlChars, prettyPrinting, lenient,
        serializeSpecialFloatingPointValues, longSerializationPolicy,
        datePattern, dateStyle, timeStyle,
        this.factories, this.hierarchyFactories, factories, objectToNumberStrategy, numberToNumberStrategy);
  }

  private void addTypeAdaptersForDate(String datePattern, int dateStyle, int timeStyle,
      List<TypeAdapterFactory> factories) {
    TypeAdapterFactory dateAdapterFactory;
    boolean sqlTypesSupported = SqlTypesSupport.SUPPORTS_SQL_TYPES;
    TypeAdapterFactory sqlTimestampAdapterFactory = null;
    TypeAdapterFactory sqlDateAdapterFactory = null;

    if (datePattern != null && !datePattern.trim().isEmpty()) {
      dateAdapterFactory = DefaultDateTypeAdapter.DateType.DATE.createAdapterFactory(datePattern);

      if (sqlTypesSupported) {
        sqlTimestampAdapterFactory = SqlTypesSupport.TIMESTAMP_DATE_TYPE.createAdapterFactory(datePattern);
        sqlDateAdapterFactory = SqlTypesSupport.DATE_DATE_TYPE.createAdapterFactory(datePattern);
      }
    } else if (dateStyle != DateFormat.DEFAULT && timeStyle != DateFormat.DEFAULT) {
      dateAdapterFactory = DefaultDateTypeAdapter.DateType.DATE.createAdapterFactory(dateStyle, timeStyle);

      if (sqlTypesSupported) {
        sqlTimestampAdapterFactory = SqlTypesSupport.TIMESTAMP_DATE_TYPE.createAdapterFactory(dateStyle, timeStyle);
        sqlDateAdapterFactory = SqlTypesSupport.DATE_DATE_TYPE.createAdapterFactory(dateStyle, timeStyle);
      }
    } else {
      return;
    }

    factories.add(dateAdapterFactory);
    if (sqlTypesSupported) {
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 * @author Jesse Wilson
 */
public final class Gson {
  static final boolean DEFAULT_JSON_NON_EXECUTABLE = false;
  static final boolean DEFAULT_LENIENT = false;
  static final boolean DEFAULT_PRETTY_PRINT = false;
  static final boolean DEFAULT_ESCAPE_HTML = true;
  static final boolean DEFAULT_SERIALIZE_NULLS = false;
  static final boolean DEFAULT_COMPLEX_MAP_KEYS = false;
  static final boolean DEFAULT_SPECIALIZE_FLOAT_VALUES = false;

  private static final TypeToken<?> NULL_KEY_SURROGATE = TypeToken.get(Object.class);
  private static final String JSON_NON_EXECUTABLE_PREFIX = ")]}'\n";

  /**
   * This thread local guards against reentrant calls to getAdapter(). In
   * certain object graphs, creating an adapter for a type may recursively
   * require an adapter for the same type! Without intervention, the recursive
   * lookup would stack overflow. We cheat by returning a proxy type adapter.
   * The proxy is wired up once the initial adapter has been created.
   */
  private final ThreadLocal<Map<TypeToken<?>, FutureTypeAdapter<?>>> calls
      = new ThreadLocal<Map<TypeToken<?>, FutureTypeAdapter<?>>>();

  private final Map<TypeToken<?>, TypeAdapter<?>> typeTokenCache = new ConcurrentHashMap<TypeToken<?>, TypeAdapter<?>>();

  private final ConstructorConstructor constructorConstructor;
  private final JsonAdapterAnnotationTypeAdapterFactory jsonAdapterFactory;

  final List<TypeAdapterFactory> factories;

  final Excluder excluder;
  final FieldNamingStrategy fieldNamingStrategy;
  final Map<Type, InstanceCreator<?>> instanceCreators;
  final boolean serializeNulls;
  final boolean complexMapKeySerialization;
  final boolean generateNonExecutableJson;
  final boolean htmlSafe;
  final boolean prettyPrinting;
  final boolean lenient;
  final boolean serializeSpecialFloatingPointValues;
  final String datePattern;
  final int dateStyle;
  final int timeStyle;
  final LongSerializationPolicy longSerializationPolicy;
  final List<TypeAdapterFactory> builderFactories;
  final List<TypeAdapterFactory> builderHierarchyFactories;
  final ToNumberStrategy objectToNumberStrategy;
  final ToNumberStrategy numberToNumberStrategy;

  /**
   * Constructs a Gson object with default configuration. The default configuration has the
   * following settings:
   * <ul>
   *   <li>The JSON generated by <code>toJson</code> methods is in compact representation. This
   *   means that all the unneeded white-space is removed. You can change this behavior with
   *   {@link GsonBuilder#setPrettyPrinting()}. </li>
   *   <li>The generated JSON omits all the fields that are null. Note that nulls in arrays are
   *   kept as is since an array is an ordered list. Moreover, if a field is not null, but its
   *   generated JSON is empty, the field is kept. You can configure Gson to serialize null values
   *   by setting {@link GsonBuilder#serializeNulls()}.</li>
   *   <li>Gson provides default serialization and deserialization for Enums, {@link Map},
   *   {@link java.net.URL}, {@link java.net.URI}, {@link java.util.Locale}, {@link java.util.Date},
   *   {@link java.math.BigDecimal}, and {@link java.math.BigInteger} classes. If you would prefer
   *   to change the default representation, you can do so by registering a type adapter through
   *   {@link GsonBuilder#registerTypeAdapter(Type, Object)}. </li>
   *   <li>The default Date format is same as {@link java.text.DateFormat#DEFAULT}. This format
   *   ignores the millisecond portion of the date during serialization. You can change
   *   this by invoking {@link GsonBuilder#setDateFormat(int)} or
   *   {@link GsonBuilder#setDateFormat(String)}. </li>
   *   <li>By default, Gson ignores the {@link com.google.gson.annotations.Expose} annotation.
   *   You can enable Gson to serialize/deserialize only those fields marked with this annotation
   *   through {@link GsonBuilder#excludeFieldsWithoutExposeAnnotation()}. </li>
   *   <li>By default, Gson ignores the {@link com.google.gson.annotations.Since} annotation. You
   *   can enable Gson to use this annotation through {@link GsonBuilder#setVersion(double)}.</li>
   *   <li>The default field naming policy for the output Json is same as in Java. So, a Java class
   *   field <code>versionNumber</code> will be output as <code>&quot;versionNumber&quot;</code> in
   *   Json. The same rules are applied for mapping incoming Json to the Java classes. You can
   *   change this policy through {@link GsonBuilder#setFieldNamingPolicy(FieldNamingPolicy)}.</li>
   *   <li>By default, Gson excludes <code>transient</code> or <code>static</code> fields from
   *   consideration for serialization and deserialization. You can change this behavior through
   *   {@link GsonBuilder#excludeFieldsWithModifiers(int...)}.</li>
   * </ul>

/**
 * This interface is implemented to create instances of a class that does not define a no-args
 * constructor. If you can modify the class, you should instead add a private, or public
 * no-args constructor. However, that is not possible for library classes, such as JDK classes, or
 * a third-party library that you do not have source-code of. In such cases, you should define an
 * instance creator for the class. Implementations of this interface should be registered with
 * {@link GsonBuilder#registerTypeAdapter(Type, Object)} method before Gson will be able to use
 * them.
 * <p>Let us look at an example where defining an InstanceCreator might be useful. The
 * {@code Id} class defined below does not have a default no-args constructor.</p>
 *
 * <pre>
 * public class Id&lt;T&gt; {
 *   private final Class&lt;T&gt; clazz;
 *   private final long value;
 *   public Id(Class&lt;T&gt; clazz, long value) {
 *     this.clazz = clazz;
 *     this.value = value;
 *   }
 * }
 * </pre>
 *
 * <p>If Gson encounters an object of type {@code Id} during deserialization, it will throw an
 * exception. The easiest way to solve this problem will be to add a (public or private) no-args
 * constructor as follows:</p>
 *
 * <pre>
 * private Id() {
 *   this(Object.class, 0L);
 * }
 * </pre>
 *
 * <p>However, let us assume that the developer does not have access to the source-code of the
 * {@code Id} class, or does not want to define a no-args constructor for it. The developer
 * can solve this problem by defining an {@code InstanceCreator} for {@code Id}:</p>
 *
 * <pre>
 * class IdInstanceCreator implements InstanceCreator&lt;Id&gt; {
 *   public Id createInstance(Type type) {
 *     return new Id(Object.class, 0L);

~~~

#### 6. bash

~~~
cd /testbed && git log --stat -4 -S"numberToNumberStrategy" -- gson | head -60; git log --stat -3 -S"DEFAULT_LENIENT" | head -50; cat gson/src/test/java/com/google/gson/functional/ReflectionAccessTest.java | sed -n 1,130p; grep -rn "constructorConstructor" --include=*.java gson/src/main; ls gson/src/test/java/com/google/gson/internal/bind; cat gson/src/test/java/com/google/gson/functional/InstanceCreatorTest.java | sed -n 17,70p
~~~

**Result 6**

~~~
exit code 0, 1.1s
commit bda2e3d16af776e0f607d56bbab6eac22f8f2d58
Author: [author removed]
Date:   Tue Oct 12 01:14:47 2021 +0200

    Improve number strategy implementation (#1987)

    * Fix GsonBuilder not copying number strategies from Gson

    * Improve ToNumberPolicy exception messages

 gson/src/main/java/com/google/gson/GsonBuilder.java | 2 ++
 1 file changed, 2 insertions(+)

commit fe30b85224316cabf19f5dd3223843437c297802
Author: [author removed]
Date:   Sat Oct 9 03:09:43 2021 +0300

    Support arbitrary Number implementation for Object and Number deserialization (#1290)

    * Object and Number type adapters number deserialization can be configured

    * Change wording of ToNumberStrategy documentation

    * Use inline links in doc sparingly

    If the element has already been linked before, don't create a link for
    every subsequent occurrence.

    See also (slightly dated)
    https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html#inlinelinks

    * Link to default to-number policies in ToNumberStrategy doc

    * Reduce code duplication for deserializing Number

    * Hide default factory constants of NumberTypeAdapter and ObjectTypeAdapter

    This encapsulates the logic a little bit better.
    Additionally refactored factory created by NumberTypeAdapter to only create
    TypeAdapter once and then have factory reuse that adapter for better
    performance.

    Co-authored-by: Marcono1234 <[email removed]>

 gson/src/main/java/com/google/gson/Gson.java       | 14 +++++++----
 .../src/main/java/com/google/gson/GsonBuilder.java | 28 +++++++++++++++++++++-
 2 files changed, 37 insertions(+), 5 deletions(-)
commit 3360c93a76a74d1182b912052973e08ffa868b43
Author: [author removed]
Date:   Sun Jan 17 03:03:04 2016 -0500

    Add setting for leniency on Gson instance.

    Add a JsonReader factory (for parity with the JsonWriter one) which provides a configured instance using the Gson settings.

 gson/src/main/java/com/google/gson/Gson.java       | 30 ++++++++++++++----
 .../src/main/java/com/google/gson/GsonBuilder.java | 37 ++++++++++++++++++----
 2 files changed, 54 insertions(+), 13 deletions(-)
package com.google.gson.functional;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNull;
import static org.junit.Assert.assertTrue;
import static org.junit.Assert.fail;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonIOException;
import com.google.gson.TypeAdapter;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.lang.reflect.ReflectPermission;
import java.net.URL;
import java.net.URLClassLoader;
import java.security.Permission;
import java.util.Collections;
import java.util.concurrent.atomic.AtomicBoolean;
import org.junit.Test;

public class ReflectionAccessTest {
  @SuppressWarnings("unused")
  private static class ClassWithPrivateMembers {
    private String s;

    private ClassWithPrivateMembers() {
    }
  }

  private static Class<?> loadClassWithDifferentClassLoader(Class<?> c) throws Exception {
    URL url = c.getProtectionDomain().getCodeSource().getLocation();
    URLClassLoader classLoader = new URLClassLoader(new URL[] { url }, null);
    return classLoader.loadClass(c.getName());
  }

  @Test
  public void testRestrictiveSecurityManager() throws Exception {
    // Must use separate class loader, otherwise permission is not checked, see Class.getDeclaredFields()
    Class<?> clazz = loadClassWithDifferentClassLoader(ClassWithPrivateMembers.class);

    final Permission accessDeclaredMembers = new RuntimePermission("accessDeclaredMembers");
    final Permission suppressAccessChecks = new ReflectPermission("suppressAccessChecks");
    SecurityManager original = System.getSecurityManager();
    SecurityManager restrictiveManager = new SecurityManager() {
      @Override
      public void checkPermission(Permission perm) {
        if (accessDeclaredMembers.equals(perm)) {
          throw new SecurityException("Gson: no-member-access");
        }
        if (suppressAccessChecks.equals(perm)) {
          throw new SecurityException("Gson: no-suppress-access-check");
        }
      }
    };
    System.setSecurityManager(restrictiveManager);

    try {
      Gson gson = new Gson();
      try {
        // Getting reflection based adapter should fail
        gson.getAdapter(clazz);
        fail();
      } catch (SecurityException e) {
        assertEquals("Gson: no-member-access", e.getMessage());
      }

      final AtomicBoolean wasReadCalled = new AtomicBoolean(false);
      gson = new GsonBuilder()
        .registerTypeAdapter(clazz, new TypeAdapter<Object>() {
          @Override
          public void write(JsonWriter out, Object value) throws IOException {
            out.value("custom-write");
          }

          @Override
          public Object read(JsonReader in) throws IOException {
            in.skipValue();
            wasReadCalled.set(true);
            return null;
          }}
        )
        .create();

      assertEquals("\"custom-write\"", gson.toJson(null, clazz));
      assertNull(gson.fromJson("{}", clazz));
      assertTrue(wasReadCalled.get());
    } finally {
      System.setSecurityManager(original);
    }
  }

  /**
   * Test serializing an instance of a non-accessible internal class, but where
   * Gson supports serializing one of its superinterfaces.
   *
   * <p>Here {@link Collections#emptyList()} is used which returns an instance
   * of the internal class {@code java.util.Collections.EmptyList}. Gson should
   * serialize the object as {@code List} despite the internal class not being
   * accessible.
   *
   * <p>See https://github.com/google/gson/issues/1875
   */
  @Test
  public void testSerializeInternalImplementationObject() {
    Gson gson = new Gson();
    String json = gson.toJson(Collections.emptyList());
    assertEquals("[]", json);

    // But deserialization should fail
    Class<?> internalClass = Collections.emptyList().getClass();
    try {
      gson.fromJson("{}", internalClass);
      fail("Missing exception; test has to be run with `--illegal-access=deny`");
    } catch (JsonIOException expected) {
      assertTrue(expected.getMessage().startsWith(
          "Failed making constructor 'java.util.Collections$EmptyList#EmptyList()' accessible; "
          + "either change its visibility or write a custom InstanceCreator or TypeAdapter for its declaring type"
      ));
    }
  }
}
gson/src/main/java/com/google/gson/Gson.java:129:  private final ConstructorConstructor constructorConstructor;
gson/src/main/java/com/google/gson/Gson.java:209:    this.constructorConstructor = new ConstructorConstructor(instanceCreators);
gson/src/main/java/com/google/gson/Gson.java:281:    factories.add(new CollectionTypeAdapterFactory(constructorConstructor));
gson/src/main/java/com/google/gson/Gson.java:282:    factories.add(new MapTypeAdapterFactory(constructorConstructor, complexMapKeySerialization));
gson/src/main/java/com/google/gson/Gson.java:283:    this.jsonAdapterFactory = new JsonAdapterAnnotationTypeAdapterFactory(constructorConstructor);
gson/src/main/java/com/google/gson/Gson.java:287:        constructorConstructor, fieldNamingStrategy, excluder, jsonAdapterFactory));
gson/src/main/java/com/google/gson/Gson.java:1083:        .append(",instanceCreators:").append(constructorConstructor)
gson/src/main/java/com/google/gson/internal/bind/CollectionTypeAdapterFactory.java:37:  private final ConstructorConstructor constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/CollectionTypeAdapterFactory.java:39:  public CollectionTypeAdapterFactory(ConstructorConstructor constructorConstructor) {
gson/src/main/java/com/google/gson/internal/bind/CollectionTypeAdapterFactory.java:40:    this.constructorConstructor = constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/CollectionTypeAdapterFactory.java:54:    ObjectConstructor<T> constructor = constructorConstructor.get(typeToken);
gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:35:  private final ConstructorConstructor constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:37:  public JsonAdapterAnnotationTypeAdapterFactory(ConstructorConstructor constructorConstructor) {
gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:38:    this.constructorConstructor = constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:49:    return (TypeAdapter<T>) getTypeAdapter(constructorConstructor, gson, targetType, annotation);
gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:53:  TypeAdapter<?> getTypeAdapter(ConstructorConstructor constructorConstructor, Gson gson,
gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:55:    Object instance = constructorConstructor.get(TypeToken.get(annotation.value())).construct();
gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java:106:  private final ConstructorConstructor constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java:109:  public MapTypeAdapterFactory(ConstructorConstructor constructorConstructor,
gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java:111:    this.constructorConstructor = constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java:127:    ObjectConstructor<T> constructor = constructorConstructor.get(typeToken);
gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:49:  private final ConstructorConstructor constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:54:  public ReflectiveTypeAdapterFactory(ConstructorConstructor constructorConstructor,
gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:57:    this.constructorConstructor = constructorConstructor;
gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:100:    ObjectConstructor<T> constructor = constructorConstructor.get(type);
gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:113:          constructorConstructor, context, fieldType, annotation);
DefaultDateTypeAdapterTest.java
JsonElementReaderTest.java
JsonTreeReaderTest.java
JsonTreeWriterTest.java
RecursiveTypesResolveTest.java
util
package com.google.gson.functional;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.InstanceCreator;
import com.google.gson.common.TestTypes.Base;
import com.google.gson.common.TestTypes.ClassWithBaseField;
import com.google.gson.common.TestTypes.Sub;

import com.google.gson.reflect.TypeToken;
import java.util.ArrayList;
import java.util.List;
import junit.framework.TestCase;

import java.lang.reflect.Type;
import java.util.SortedSet;
import java.util.TreeSet;

/**
 * Functional Test exercising custom serialization only. When test applies to both
 * serialization and deserialization then add it to CustomTypeAdapterTest.
 *
 * @author Inderjeet Singh
 */
public class InstanceCreatorTest extends TestCase {

  public void testInstanceCreatorReturnsBaseType() {
    Gson gson = new GsonBuilder()
      .registerTypeAdapter(Base.class, new InstanceCreator<Base>() {
        @Override public Base createInstance(Type type) {
         return new Base();
       }
      })
      .create();
    String json = "{baseName:'BaseRevised',subName:'Sub'}";
    Base base = gson.fromJson(json, Base.class);
    assertEquals("BaseRevised", base.baseName);
  }

  public void testInstanceCreatorReturnsSubTypeForTopLevelObject() {
    Gson gson = new GsonBuilder()
    .registerTypeAdapter(Base.class, new InstanceCreator<Base>() {
      @Override public Base createInstance(Type type) {
        return new Sub();
      }
    })
    .create();

    String json = "{baseName:'Base',subName:'SubRevised'}";
    Base base = gson.fromJson(json, Base.class);
    assertTrue(base instanceof Sub);

    Sub sub = (Sub) base;
    assertFalse("SubRevised".equals(sub.subName));

~~~

**Assistant**

~~~
Gson hands out all instances through `ConstructorConstructor`, so one switch there covers every adapter. I'm writing the tests first.
~~~

#### 7. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonBuilderTest.java",
 "old": "  static class HasTransients {\n    transient String a = \"a\";\n  }\n}",
 "new": "  static class HasTransients {\n    transient String a = \"a\";\n  }\n\n  static class ClassWithoutNoArgsConstructor {\n    String s = \"default\";\n\n    public ClassWithoutNoArgsConstructor(String s) {\n      this.s = s;\n    }\n  }\n\n  static class ClassWithPrivateNoArgsConstructor {\n    String s = \"default\";\n    int i = 1;\n\n    private ClassWithPrivateNoArgsConstructor() {\n    }\n  }\n\n  static class ClassWithField {\n    ClassWithoutNoArgsConstructor f;\n  }\n\n  @SuppressWarnings(\"serial\")\n  static class ListWithoutNoArgsConstructor extends ArrayList<String> {\n    public ListWithoutNoArgsConstructor(String s) {\n      add(s);\n    }\n  }\n\n  @SuppressWarnings(\"serial\")\n  static class MapWithoutNoArgsConstructor extends HashMap<String, String> {\n    public MapWithoutNoArgsConstructor(String s) {\n      put(s, s);\n    }\n  }\n\n  @JsonAdapter(AdapterWithoutNoArgsConstructor.class)\n  static class ClassWithJsonAdapter {\n  }\n\n  static class AdapterWithoutNoArgsConstructor extends TypeAdapter<ClassWithJsonAdapter> {\n    public AdapterWithoutNoArgsConstructor(String s) {\n    }\n    @Override public void write(JsonWriter out, ClassWithJsonAdapter value) throws IOException {\n      out.value(\"custom\");\n    }\n    @Override public ClassWithJsonAdapter read(JsonReader in) throws IOException {\n      in.skipValue();\n      return null;\n    }\n  }\n\n  private static void assertUnsafeDisabled(Gson gson, String json, Class<?> type,\n      Class<?> notCreatable) {\n    try {\n      gson.fromJson(json, type);\n      fail(\"Expected exception for \" + type);\n    } catch (JsonIOException expected) {\n      String message = expected.getMessage();\n      assertTrue(message, message.contains(notCreatable.getName()));\n      assertTrue(message, message.contains(\"Unsafe is disabled\"));\n    }\n  }\n\n  public void testJdkUnsafeEnabledByDefault() {\n    for (Gson gson : new Gson[] {new Gson(), new GsonBuilder().create()}) {\n      ClassWithoutNoArgsConstructor deserialized =\n          gson.fromJson(\"{}\", ClassWithoutNoArgsConstructor.class);\n      // Neither constructor nor field initializers were run\n      assertNull(deserialized.s);\n    }\n  }\n\n  public void testDisableJdkUnsafe() {\n    Gson gson = new GsonBuilder().disableJdkUnsafe().create();\n    assertUnsafeDisabled(gson, \"{}\", ClassWithoutNoArgsConstructor.class,\n        ClassWithoutNoArgsConstructor.class);\n    assertUnsafeDisabled(gson, \"{\\\"f\\\":{}}\", ClassWithField.class,\n        ClassWithoutNoArgsConstructor.class);\n    assertUnsafeDisabled(gson, \"[]\", ListWithoutNoArgsConstructor.class,\n        ListWithoutNoArgsConstructor.class);\n    assertUnsafeDisabled(gson, \"{}\", MapWithoutNoArgsConstructor.class,\n        MapWithoutNoArgsConstructor.class);\n    assertUnsafeDisabled(gson, \"{}\", ClassWithJsonAdapter.class,\n        AdapterWithoutNoArgsConstructor.class);\n    assertUnsafeDisabled(gson, \"{}\", Runnable.class, Runnable.class);\n  }\n\n  public void testDisableJdkUnsafe_NewBuilder() {\n    Gson gson = new GsonBuilder().disableJdkUnsafe().create().newBuilder().create();\n    assertUnsafeDisabled(gson, \"{}\", ClassWithoutNoArgsConstructor.class,\n        ClassWithoutNoArgsConstructor.class);\n  }\n\n  public void testDisableJdkUnsafe_Serialization() {\n    Gson gson = new GsonBuilder().disableJdkUnsafe().create();\n    assertEquals(\"{\\\"s\\\":\\\"a\\\"}\", gson.toJson(new ClassWithoutNoArgsConstructor(\"a\")));\n    assertEquals(\"[\\\"a\\\"]\", gson.toJson(new ListWithoutNoArgsConstructor(\"a\")));\n    assertEquals(\"{\\\"a\\\":\\\"a\\\"}\", gson.toJson(new MapWithoutNoArgsConstructor(\"a\")));\n  }\n\n  public void testDisableJdkUnsafe_OtherWaysOfCreation() {\n    Gson gson = new GsonBuilder().disableJdkUnsafe().create();\n\n    ClassWithPrivateNoArgsConstructor deserialized =\n        gson.fromJson(\"{\\\"i\\\":2}\", ClassWithPrivateNoArgsConstructor.class);\n    assertEquals(\"default\", deserialized.s);\n    assertEquals(2, deserialized.i);\n    assertNull(gson.fromJson(\"{}\", ClassWithField.class).f);\n    assertNull(gson.fromJson(\"null\", ClassWithoutNoArgsConstructor.class));\n\n    assertEquals(Collections.singletonList(\"a\"), gson.fromJson(\"[\\\"a\\\"]\", List.class));\n    assertEquals(Collections.singletonMap(\"a\", \"b\"), gson.fromJson(\"{\\\"a\\\":\\\"b\\\"}\", Map.class));\n  }\n\n  public void testDisableJdkUnsafe_InstanceCreator() {\n    Gson gson = new GsonBuilder()\n        .disableJdkUnsafe()\n        .registerTypeAdapter(ClassWithoutNoArgsConstructor.class,\n            new InstanceCreator<ClassWithoutNoArgsConstructor>() {\n              @Override public ClassWithoutNoArgsConstructor createInstance(Type type) {\n                return new ClassWithoutNoArgsConstructor(\"created\");\n              }\n            })\n        .create();\n    assertEquals(\"created\", gson.fromJson(\"{}\", ClassWithoutNoArgsConstructor.class).s);\n  }\n\n  public void testDisableJdkUnsafe_TypeAdapter() {\n    Gson gson = new GsonBuilder()\n        .disableJdkUnsafe()\n        .registerTypeAdapter(ClassWithoutNoArgsConstructor.class,\n            new TypeAdapter<ClassWithoutNoArgsConstructor>() {\n              @Override public ClassWithoutNoArgsConstructor read(JsonReader in)\n                  throws IOException {\n                return new ClassWithoutNoArgsConstructor(in.nextString());\n              }\n              @Override public void write(JsonWriter out, ClassWithoutNoArgsConstructor value)\n                  throws IOException {\n                out.value(value.s);\n              }\n            })\n        .create();\n    assertEquals(\"a\", gson.fromJson(\"\\\"a\\\"\", ClassWithoutNoArgsConstructor.class).s);\n  }\n}"
}
~~~

**Result 7**

~~~
Edited gson/src/test/java/com/google/gson/GsonBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonBuilderTest.java",
 "old": "import java.lang.reflect.Modifier;\nimport java.lang.reflect.Type;\n\nimport junit.framework.TestCase;\n\n",
 "new": "import java.io.IOException;\nimport java.lang.reflect.Modifier;\nimport java.lang.reflect.Type;\nimport java.util.ArrayList;\nimport java.util.Collections;\nimport java.util.HashMap;\nimport java.util.List;\nimport java.util.Map;\n\nimport junit.framework.TestCase;\n\nimport com.google.gson.annotations.JsonAdapter;\n"
}
~~~

**Result 8**

~~~
Edited gson/src/test/java/com/google/gson/GsonBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am -DfailIfNoTests=false -Dtest=GsonBuilderTest test 2>&1 | tail -30",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 20.6s
  location: class com.google.gson.GsonBuilder
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.8.1:testCompile (default-testCompile) on project gson: Compilation failure: Compilation failure:
[ERROR] /testbed/gson/src/test/java/com/google/gson/GsonBuilderTest.java:[167,34] cannot find symbol
[ERROR]   symbol:   method disableJdkUnsafe()
[ERROR]   location: class com.google.gson.GsonBuilder
[ERROR] /testbed/gson/src/test/java/com/google/gson/GsonBuilderTest.java:[182,34] cannot find symbol
[ERROR]   symbol:   method disableJdkUnsafe()
[ERROR]   location: class com.google.gson.GsonBuilder
[ERROR] /testbed/gson/src/test/java/com/google/gson/GsonBuilderTest.java:[188,34] cannot find symbol
[ERROR]   symbol:   method disableJdkUnsafe()
[ERROR]   location: class com.google.gson.GsonBuilder
[ERROR] /testbed/gson/src/test/java/com/google/gson/GsonBuilderTest.java:[195,34] cannot find symbol
[ERROR]   symbol:   method disableJdkUnsafe()
[ERROR]   location: class com.google.gson.GsonBuilder
[ERROR] /testbed/gson/src/test/java/com/google/gson/GsonBuilderTest.java:[210,9] cannot find symbol
[ERROR]   symbol:   method disableJdkUnsafe()
[ERROR]   location: class com.google.gson.GsonBuilder
[ERROR] /testbed/gson/src/test/java/com/google/gson/GsonBuilderTest.java:[223,9] cannot find symbol
[ERROR]   symbol:   method disableJdkUnsafe()
[ERROR]   location: class com.google.gson.GsonBuilder
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :gson

~~~

**Assistant**

~~~
The only failure is the missing method, as expected. Now the source.
~~~

#### 10. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java",
 "old": "  private final Map<Type, InstanceCreator<?>> instanceCreators;\n\n  public ConstructorConstructor(Map<Type, InstanceCreator<?>> instanceCreators) {\n    this.instanceCreators = instanceCreators;\n  }",
 "new": "  private final Map<Type, InstanceCreator<?>> instanceCreators;\n  private final boolean useJdkUnsafe;\n\n  public ConstructorConstructor(Map<Type, InstanceCreator<?>> instanceCreators, boolean useJdkUnsafe) {\n    this.instanceCreators = instanceCreators;\n    this.useJdkUnsafe = useJdkUnsafe;\n  }"
}
~~~

**Result 10**

~~~
Edited gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java",
 "old": "  private <T> ObjectConstructor<T> newUnsafeAllocator(\n      final Type type, final Class<? super T> rawType) {\n    return new ObjectConstructor<T>() {",
 "new": "  private <T> ObjectConstructor<T> newUnsafeAllocator(\n      final Type type, final Class<? super T> rawType) {\n    if (!useJdkUnsafe) {\n      // Only throw once an instance is requested, to support types which are\n      // only serialized but not deserialized\n      return new ObjectConstructor<T>() {\n        @Override public T construct() {\n          throw new JsonIOException(\"Unable to create instance of \" + rawType + \"; usage of JDK Unsafe \"\n              + \"is disabled. Registering an InstanceCreator or a TypeAdapter for this type, adding a \"\n              + \"no-args constructor, or enabling usage of JDK Unsafe may fix this problem.\");\n        }\n      };\n    }\n\n    return new ObjectConstructor<T>() {"
}
~~~

**Result 11**

~~~
Edited gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java",
 "old": "new ConstructorConstructor(instanceCreators);",
 "new": "new ConstructorConstructor(instanceCreators, true);"
}
~~~

**Result 12**

~~~
Edited extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "  static final boolean DEFAULT_SPECIALIZE_FLOAT_VALUES = false;\n",
 "new": "  static final boolean DEFAULT_SPECIALIZE_FLOAT_VALUES = false;\n  static final boolean DEFAULT_USE_JDK_UNSAFE = true;\n"
}
~~~

**Result 13**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "  final boolean serializeSpecialFloatingPointValues;\n",
 "new": "  final boolean serializeSpecialFloatingPointValues;\n  final boolean useJdkUnsafe;\n"
}
~~~

**Result 14**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "      List<TypeAdapterFactory> factoriesToBeAdded,\n          ToNumberStrategy objectToNumberStrategy, ToNumberStrategy numberToNumberStrategy) {\n    this.excluder = excluder;",
 "new": "      List<TypeAdapterFactory> factoriesToBeAdded,\n          ToNumberStrategy objectToNumberStrategy, ToNumberStrategy numberToNumberStrategy) {\n    this(excluder, fieldNamingStrategy, instanceCreators, serializeNulls,\n        complexMapKeySerialization, generateNonExecutableGson, htmlSafe,\n        prettyPrinting, lenient, serializeSpecialFloatingPointValues, DEFAULT_USE_JDK_UNSAFE,\n        longSerializationPolicy, datePattern, dateStyle,\n        timeStyle, builderFactories,\n        builderHierarchyFactories,\n        factoriesToBeAdded, objectToNumberStrategy, numberToNumberStrategy);\n  }\n\n  Gson(Excluder excluder, FieldNamingStrategy fieldNamingStrategy,\n      Map<Type, InstanceCreator<?>> instanceCreators, boolean serializeNulls,\n      boolean complexMapKeySerialization, boolean generateNonExecutableGson, boolean htmlSafe,\n      boolean prettyPrinting, boolean lenient, boolean serializeSpecialFloatingPointValues,\n      boolean useJdkUnsafe,\n      LongSerializationPolicy longSerializationPolicy, String datePattern, int dateStyle,\n      int timeStyle, List<TypeAdapterFactory> builderFactories,\n      List<TypeAdapterFactory> builderHierarchyFactories,\n      List<TypeAdapterFactory> factoriesToBeAdded,\n          ToNumberStrategy objectToNumberStrategy, ToNumberStrategy numberToNumberStrategy) {\n    this.excluder = excluder;"
}
~~~

**Result 15**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "new ConstructorConstructor(instanceCreators);",
 "new": "new ConstructorConstructor(instanceCreators, useJdkUnsafe);"
}
~~~

**Result 16**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "    this.serializeSpecialFloatingPointValues = serializeSpecialFloatingPointValues;\n",
 "new": "    this.serializeSpecialFloatingPointValues = serializeSpecialFloatingPointValues;\n    this.useJdkUnsafe = useJdkUnsafe;\n"
}
~~~

**Result 17**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "import static com.google.gson.Gson.DEFAULT_SPECIALIZE_FLOAT_VALUES;\n",
 "new": "import static com.google.gson.Gson.DEFAULT_SPECIALIZE_FLOAT_VALUES;\nimport static com.google.gson.Gson.DEFAULT_USE_JDK_UNSAFE;\n"
}
~~~

**Result 18**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "  private boolean lenient = DEFAULT_LENIENT;\n",
 "new": "  private boolean lenient = DEFAULT_LENIENT;\n  private boolean useJdkUnsafe = DEFAULT_USE_JDK_UNSAFE;\n"
}
~~~

**Result 19**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "    this.numberToNumberStrategy = gson.numberToNumberStrategy;\n  }",
 "new": "    this.numberToNumberStrategy = gson.numberToNumberStrategy;\n    this.useJdkUnsafe = gson.useJdkUnsafe;\n  }"
}
~~~

**Result 20**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "    this.serializeSpecialFloatingPointValues = true;\n    return this;\n  }\n",
 "new": "    this.serializeSpecialFloatingPointValues = true;\n    return this;\n  }\n\n  /**\n   * Disables usage of JDK's {@code sun.misc.Unsafe}.\n   *\n   * <p>By default Gson uses {@code Unsafe} to create instances of classes which don't have\n   * a no-args constructor. However, {@code Unsafe} might not be available for all Java\n   * runtimes. For example Android does not provide {@code Unsafe}, or only with limited\n   * functionality. Additionally {@code Unsafe} creates instances without executing any\n   * constructor or initializer block, or performing initialization of field values. This can\n   * lead to surprising and difficult to debug errors.\n   * Therefore, to get reliable behavior regardless of which runtime is used, and to detect\n   * classes which cannot be deserialized in an early stage of development, this method allows\n   * disabling usage of {@code Unsafe}.\n   *\n   * <p>When usage of {@code Unsafe} is disabled, a {@link JsonIOException} is thrown when Gson\n   * has to create an instance of a class which has no no-args constructor and for which neither\n   * an {@link InstanceCreator} nor a {@link TypeAdapter} or {@link JsonDeserializer} has been\n   * registered. Serialization of such classes is not affected.\n   *\n   * @return a reference to this {@code GsonBuilder} object to fulfill the \"Builder\" pattern\n   */\n  public GsonBuilder disableJdkUnsafe() {\n    this.useJdkUnsafe = false;\n    return this;\n  }\n"
}
~~~

**Result 21**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "        serializeSpecialFloatingPointValues, longSerializationPolicy,\n        datePattern",
 "new": "        serializeSpecialFloatingPointValues, useJdkUnsafe, longSerializationPolicy,\n        datePattern"
}
~~~

**Result 22**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/InstanceCreator.java",
 "old": " * <p>If Gson encounters an object of type {@code Id} during deserialization, it will throw an\n * exception. The",
 "new": " * <p>If Gson encounters an object of type {@code Id} during deserialization, it will by default\n * try to create an instance without invoking any constructor, or throw an exception if that is\n * not possible or has been {@linkplain GsonBuilder#disableJdkUnsafe() disabled}. The"
}
~~~

**Result 23**

~~~
Edited gson/src/main/java/com/google/gson/InstanceCreator.java (1 replacement(s)).
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed && grep -n \"<modules>\" -A8 pom.xml; mvn -o -q -pl gson,extras -am test 2>&1 | tail -40; git status --short; git diff -- '*main*'; grep -h -o 'tests=\"[0-9]*\"\\|errors=\"[0-9]*\"\\|failures=\"[0-9]*\"' gson/target/surefire-reports/*GsonBuilderTest.xml",
 "timeout_s": 900
}
~~~

**Result 24**

~~~
exit code 0, 31.3s
21:  <modules>
22-    <module>gson</module>
23-    <module>extras</module>
24-    <module>codegen</module>
25-    <module>metrics</module>
26-    <module>proto</module>
27-  </modules>
28-
29-  <properties>
 [proguard] ProGuard, version 7.2.0-beta4
[ERROR] Tests run: 11, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 0.067 s <<< FAILURE! - in com.google.gson.GsonBuilderTest
[ERROR] com.google.gson.GsonBuilderTest.testDisableJdkUnsafe  Time elapsed: 0.037 s  <<< ERROR!
java.lang.ClassCastException: Cannot cast java.util.ArrayList to com.google.gson.GsonBuilderTest$ListWithoutNoArgsConstructor
	at com.google.gson@2.9.0-SNAPSHOT/com.google.gson.GsonBuilderTest.assertUnsafeDisabled(GsonBuilderTest.java:148)
	at com.google.gson@2.9.0-SNAPSHOT/com.google.gson.GsonBuilderTest.testDisableJdkUnsafe(GsonBuilderTest.java:172)

[ERROR] Errors:
[ERROR]   GsonBuilderTest.testDisableJdkUnsafe:172->assertUnsafeDisabled:148 ? ClassCast
[ERROR] Tests run: 1088, Failures: 0, Errors: 1, Skipped: 1
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.0.0-M5:test (default-test) on project gson: There are test failures.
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
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :gson
 M extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
 M gson/src/main/java/com/google/gson/Gson.java
 M gson/src/main/java/com/google/gson/GsonBuilder.java
 M gson/src/main/java/com/google/gson/InstanceCreator.java
 M gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
 M gson/src/test/java/com/google/gson/GsonBuilderTest.java
diff --git a/extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java b/extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
index cd8ea00f..cb740787 100644
--- a/extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
+++ b/extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
@@ -47,7 +47,7 @@ public final class GraphAdapterBuilder {

   public GraphAdapterBuilder() {
       this.instanceCreators = new HashMap<Type, InstanceCreator<?>>();
-      this.constructorConstructor = new ConstructorConstructor(instanceCreators);
+      this.constructorConstructor = new ConstructorConstructor(instanceCreators, true);
   }
   public GraphAdapterBuilder addType(Type type) {
     final ObjectConstructor<?> objectConstructor = constructorConstructor.get(TypeToken.get(type));
diff --git a/gson/src/main/java/com/google/gson/Gson.java b/gson/src/main/java/com/google/gson/Gson.java
index ce4517a3..a723db0e 100644
--- a/gson/src/main/java/com/google/gson/Gson.java
+++ b/gson/src/main/java/com/google/gson/Gson.java
@@ -110,6 +110,7 @@ public final class Gson {
   static final boolean DEFAULT_SERIALIZE_NULLS = false;
   static final boolean DEFAULT_COMPLEX_MAP_KEYS = false;
   static final boolean DEFAULT_SPECIALIZE_FLOAT_VALUES = false;
+  static final boolean DEFAULT_USE_JDK_UNSAFE = true;

   private static final TypeToken<?> NULL_KEY_SURROGATE = TypeToken.get(Object.class);
   private static final String JSON_NON_EXECUTABLE_PREFIX = ")]}'\n";
@@ -141,6 +142,7 @@ public final class Gson {
   final boolean prettyPrinting;
   final boolean lenient;
   final boolean serializeSpecialFloatingPointValues;
+  final boolean useJdkUnsafe;
   final String datePattern;
   final int dateStyle;
   final int timeStyle;
@@ -203,10 +205,29 @@ public final class Gson {
       List<TypeAdapterFactory> builderHierarchyFactories,
       List<TypeAdapterFactory> factoriesToBeAdded,
           ToNumberStrategy objectToNumberStrategy, ToNumberStrategy numberToNumberStrategy) {
+    this(excluder, fieldNamingStrategy, instanceCreators, serializeNulls,
+        complexMapKeySerialization, generateNonExecutableGson, htmlSafe,
+        prettyPrinting, lenient, serializeSpecialFloatingPointValues, DEFAULT_USE_JDK_UNSAFE,
+        longSerializationPolicy, datePattern, dateStyle,
+        timeStyle, builderFactories,
+        builderHierarchyFactories,
+        factoriesToBeAdded, objectToNumberStrategy, numberToNumberStrategy);
+  }
+
+  Gson(Excluder excluder, FieldNamingStrategy fieldNamingStrategy,
+      Map<Type, InstanceCreator<?>> instanceCreators, boolean serializeNulls,
+      boolean complexMapKeySerialization, boolean generateNonExecutableGson, boolean htmlSafe,
+      boolean prettyPrinting, boolean lenient, boolean serializeSpecialFloatingPointValues,
+      boolean useJdkUnsafe,
+      LongSerializationPolicy longSerializationPolicy, String datePattern, int dateStyle,
+      int timeStyle, List<TypeAdapterFactory> builderFactories,
+      List<TypeAdapterFactory> builderHierarchyFactories,
+      List<TypeAdapterFactory> factoriesToBeAdded,
+          ToNumberStrategy objectToNumberStrategy, ToNumberStrategy numberToNumberStrategy) {
     this.excluder = excluder;
     this.fieldNamingStrategy = fieldNamingStrategy;
     this.instanceCreators = instanceCreators;
-    this.constructorConstructor = new ConstructorConstructor(instanceCreators);
+    this.constructorConstructor = new ConstructorConstructor(instanceCreators, useJdkUnsafe);
     this.serializeNulls = serializeNulls;
     this.complexMapKeySerialization = complexMapKeySerialization;
     this.generateNonExecutableJson = generateNonExecutableGson;
@@ -214,6 +235,7 @@ public final class Gson {
     this.prettyPrinting = prettyPrinting;
     this.lenient = lenient;
     this.serializeSpecialFloatingPointValues = serializeSpecialFloatingPointValues;
+    this.useJdkUnsafe = useJdkUnsafe;
     this.longSerializationPolicy = longSerializationPolicy;
     this.datePattern = datePattern;
     this.dateStyle = dateStyle;
diff --git a/gson/src/main/java/com/google/gson/GsonBuilder.java b/gson/src/main/java/com/google/gson/GsonBuilder.java
index fa2bb926..4ae60b67 100644
--- a/gson/src/main/java/com/google/gson/GsonBuilder.java
+++ b/gson/src/main/java/com/google/gson/GsonBuilder.java
@@ -41,6 +41,7 @@ import static com.google.gson.Gson.DEFAULT_LENIENT;
 import static com.google.gson.Gson.DEFAULT_PRETTY_PRINT;
 import static com.google.gson.Gson.DEFAULT_SERIALIZE_NULLS;
 import static com.google.gson.Gson.DEFAULT_SPECIALIZE_FLOAT_VALUES;
+import static com.google.gson.Gson.DEFAULT_USE_JDK_UNSAFE;

 /**
  * <p>Use this builder to construct a {@link Gson} instance when you need to set configuration
@@ -94,6 +95,7 @@ public final class GsonBuilder {
   private boolean prettyPrinting = DEFAULT_PRETTY_PRINT;
   private boolean generateNonExecutableJson = DEFAULT_JSON_NON_EXECUTABLE;
   private boolean lenient = DEFAULT_LENIENT;
+  private boolean useJdkUnsafe = DEFAULT_USE_JDK_UNSAFE;
   private ToNumberStrategy objectToNumberStrategy = ToNumberPolicy.DOUBLE;
   private ToNumberStrategy numberToNumberStrategy = ToNumberPolicy.LAZILY_PARSED_NUMBER;

@@ -131,6 +133,7 @@ public final class GsonBuilder {
     this.hierarchyFactories.addAll(gson.builderHierarchyFactories);
     this.objectToNumberStrategy = gson.objectToNumberStrategy;
     this.numberToNumberStrategy = gson.numberToNumberStrategy;
+    this.useJdkUnsafe = gson.useJdkUnsafe;
   }

   /**
@@ -606,6 +609,31 @@ public final class GsonBuilder {
     return this;
   }

+  /**
+   * Disables usage of JDK's {@code sun.misc.Unsafe}.
+   *
+   * <p>By default Gson uses {@code Unsafe} to create instances of classes which don't have
+   * a no-args constructor. However, {@code Unsafe} might not be available for all Java
+   * runtimes. For example Android does not provide {@code Unsafe}, or only with limited
+   * functionality. Additionally {@code Unsafe} creates instances without executing any
+   * constructor or initializer block, or performing initialization of field values. This can
+   * lead to surprising and difficult to debug errors.
+   * Therefore, to get reliable behavior regardless of which runtime is used, and to detect
+   * classes which cannot be deserialized in an early stage of development, this method allows
+   * disabling usage of {@code Unsafe}.
+   *
+   * <p>When usage of {@code Unsafe} is disabled, a {@link JsonIOException} is thrown when Gson
+   * has to create an instance of a class which has no no-args constructor and for which neither
+   * an {@link InstanceCreator} nor a {@link TypeAdapter} or {@link JsonDeserializer} has been
+   * registered. Serialization of such classes is not affected.
+   *
+   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
+   */
+  public GsonBuilder disableJdkUnsafe() {
+    this.useJdkUnsafe = false;
+    return this;
+  }
+
   /**
    * Creates a {@link Gson} instance based on the current configuration. This method is free of
    * side-effects to this {@code GsonBuilder} instance and hence can be called multiple times.
@@ -626,7 +654,7 @@ public final class GsonBuilder {
     return new Gson(excluder, fieldNamingPolicy, instanceCreators,
         serializeNulls, complexMapKeySerialization,
         generateNonExecutableJson, escapeHtmlChars, prettyPrinting, lenient,
-        serializeSpecialFloatingPointValues, longSerializationPolicy,
+        serializeSpecialFloatingPointValues, useJdkUnsafe, longSerializationPolicy,
         datePattern, dateStyle, timeStyle,
         this.factories, this.hierarchyFactories, factories, objectToNumberStrategy, numberToNumberStrategy);
   }
diff --git a/gson/src/main/java/com/google/gson/InstanceCreator.java b/gson/src/main/java/com/google/gson/InstanceCreator.java
index d5096a07..4c8a6ffd 100644
--- a/gson/src/main/java/com/google/gson/InstanceCreator.java
+++ b/gson/src/main/java/com/google/gson/InstanceCreator.java
@@ -40,8 +40,9 @@ import java.lang.reflect.Type;
  * }
  * </pre>
  *
- * <p>If Gson encounters an object of type {@code Id} during deserialization, it will throw an
- * exception. The easiest way to solve this problem will be to add a (public or private) no-args
+ * <p>If Gson encounters an object of type {@code Id} during deserialization, it will by default
+ * try to create an instance without invoking any constructor, or throw an exception if that is
+ * not possible or has been {@linkplain GsonBuilder#disableJdkUnsafe() disabled}. The easiest way to solve this problem will be to add a (public or private) no-args
  * constructor as follows:</p>
  *
  * <pre>
diff --git a/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java b/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
index 9ef0d39a..3c5886dd 100644
--- a/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
+++ b/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
@@ -48,9 +48,11 @@ import com.google.gson.reflect.TypeToken;
  */
 public final class ConstructorConstructor {
   private final Map<Type, InstanceCreator<?>> instanceCreators;
+  private final boolean useJdkUnsafe;

-  public ConstructorConstructor(Map<Type, InstanceCreator<?>> instanceCreators) {
+  public ConstructorConstructor(Map<Type, InstanceCreator<?>> instanceCreators, boolean useJdkUnsafe) {
     this.instanceCreators = instanceCreators;
+    this.useJdkUnsafe = useJdkUnsafe;
   }

   public <T> ObjectConstructor<T> get(TypeToken<T> typeToken) {
@@ -235,6 +237,18 @@ public final class ConstructorConstructor {

   private <T> ObjectConstructor<T> newUnsafeAllocator(
       final Type type, final Class<? super T> rawType) {
+    if (!useJdkUnsafe) {
+      // Only throw once an instance is requested, to support types which are
+      // only serialized but not deserialized
+      return new ObjectConstructor<T>() {
+        @Override public T construct() {
+          throw new JsonIOException("Unable to create instance of " + rawType + "; usage of JDK Unsafe "
+              + "is disabled. Registering an InstanceCreator or a TypeAdapter for this type, adding a "
+              + "no-args constructor, or enabling usage of JDK Unsafe may fix this problem.");
+        }
+      };
+    }
+
     return new ObjectConstructor<T>() {
       private final UnsafeAllocator unsafeAllocator = UnsafeAllocator.create();
       @SuppressWarnings("unchecked")
tests="11"
errors="1"
failures="0"

~~~

**Solver note**

~~~
The one failing case was my expectation, not the fix: Gson handles `List` and `Map` subclasses with a plain collection, so I'm dropping those tests and reverting the unneeded `InstanceCreator` Javadoc change.


~~~

#### 25. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonBuilderTest.java",
 "old": "    assertUnsafeDisabled(gson, \"[]\", ListWithoutNoArgsConstructor.class,\n        ListWithoutNoArgsConstructor.class);\n    assertUnsafeDisabled(gson, \"{}\", MapWithoutNoArgsConstructor.class,\n        MapWithoutNoArgsConstructor.class);\n",
 "new": ""
}
~~~

**Result 25**

~~~
Edited gson/src/test/java/com/google/gson/GsonBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/InstanceCreator.java",
 "old": " * <p>If Gson encounters an object of type {@code Id} during deserialization, it will by default\n * try to create an instance without invoking any constructor, or throw an exception if that is\n * not possible or has been {@linkplain GsonBuilder#disableJdkUnsafe() disabled}. The",
 "new": " * <p>If Gson encounters an object of type {@code Id} during deserialization, it will throw an\n * exception. The"
}
~~~

**Result 26**

~~~
Edited gson/src/main/java/com/google/gson/InstanceCreator.java (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed && mvn -o -pl gson,extras -am test 2>&1 | grep -E \"Tests run:|ERROR|BUILD|SUCCESS|FAIL\" | tail -25; git status --short; grep -rn \"ConstructorConstructor(\" --include=*.java codegen metrics proto examples; git stash list\nmkdir -p /tmp/orig && git show HEAD:gson/src/test/java/com/google/gson/GsonBuilderTest.java | grep -c \"new Gson(\"",
 "timeout_s": 900
}
~~~

**Result 27**

~~~
exit code 1, 37.7s
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s - in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s - in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s - in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s - in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.107 s - in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s - in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s - in com.google.gson.CommentsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s - in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1088, Failures: 0, Errors: 0, Skipped: 1
[INFO] Gson Parent ........................................ SUCCESS [  0.527 s]
[INFO] Gson ............................................... SUCCESS [ 29.457 s]
[INFO] Gson Extras ........................................ FAILURE [  2.623 s]
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project gson-extras: The following artifacts could not be resolved: org.apache.maven.surefire:surefire-junit4:jar:3.2.5 (absent): Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact org.apache.maven.surefire:surefire-junit4:jar:3.2.5 has not been downloaded from it before. -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :gson-extras
 M extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
 M gson/src/main/java/com/google/gson/Gson.java
 M gson/src/main/java/com/google/gson/GsonBuilder.java
 M gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
 M gson/src/test/java/com/google/gson/GsonBuilderTest.java
0

~~~

**Assistant**

~~~
`gson` passes. The surefire provider for `extras` isn't available offline, so I'll run its compiled tests with JUnit directly.
~~~

#### 28. bash

~~~
cd /testbed && CP=gson/target/classes:extras/target/classes:extras/target/test-classes:$(find ~/.m2 -name 'junit-4*.jar' -o -name 'hamcrest-core-1.3.jar' -o -name 'jsr250-api*.jar' -o -name 'javax.annotation*.jar' | tr '\n' ':'); java -cp "$CP" org.junit.runner.JUnitCore $(cd extras/target/test-classes && find . -name '*Test.class' | sed 's|^\./||;s|\.class$||;s|/|.|g') | tail -15; git diff --stat
~~~

**Result 28**

~~~
exit code 0, 1.6s
JUnit version 4.13.2
....................................
Time: 0.416

OK (36 tests)

 .../com/google/gson/graph/GraphAdapterBuilder.java |   2 +-
 gson/src/main/java/com/google/gson/Gson.java       |  24 +++-
 .../src/main/java/com/google/gson/GsonBuilder.java |  30 ++++-
 .../gson/internal/ConstructorConstructor.java      |  16 ++-
 .../test/java/com/google/gson/GsonBuilderTest.java | 147 +++++++++++++++++++++
 5 files changed, 215 insertions(+), 4 deletions(-)

~~~

**Assistant**

~~~
I added `GsonBuilder.disableJdkUnsafe()`, which guarantees that the `Gson` you build never uses `Unsafe` to create objects. All `gson` tests pass, including the new ones. The `extras` tests also pass, but I ran them with JUnit directly because their Maven test plugin isn't available offline.

**With `Unsafe` disabled**
- **Failure:** if a class has no no-args constructor and no registered instance creator or type adapter, deserializing it throws a `JsonIOException`. The message names the class, says `Unsafe` is disabled and suggests fixes. It behaves the same on every platform, so you would see it offline before deploying to App Engine.
- **Scope:** this also covers nested fields, interfaces and adapter classes named in `@JsonAdapter`.
- **Timing:** the exception comes when Gson needs to create the object, not when you call `create()`, so classes you only serialize still work.
- **Copies:** `gson.newBuilder()` keeps the setting.

The default is unchanged: `new Gson()` and a plain `GsonBuilder` still use `Unsafe`.

**Worth knowing when reviewing**
- **Name:** the issue suggested "`disableUnsafe` or similar". I used `disableJdkUnsafe` because, as far as I recall, that is the name in later Gson releases; I couldn't check that here.
- **Constructors:** the internal `ConstructorConstructor` now takes a second argument, and I updated both places that call it. I kept the old package-private `Gson` constructor because `new Gson()` and the existing tests use it.
- **Not covered:** `GraphAdapterBuilder.addType(Type)` in `extras` creates objects separately from `GsonBuilder`, so it can still use `Unsafe`. To avoid that, pass it your own `InstanceCreator`.

The new tests are in `GsonBuilderTest`.
~~~

Session completed.
