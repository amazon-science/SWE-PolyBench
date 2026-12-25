# google__gson-2071

Local evaluation result: resolved.

Submitted patch SHA-256: `25c028ddfa47148f739898b32a58ee9625db2ed735e29d88d66ba46edc7f743c`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short && cat gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java && grep -rln "EnumSet\|EnumMap\|ConstructorConstructor" --include=*.java . && git log --oneline -S'EnumSet' | cat
~~~

**Result 1**

~~~
exit code 0, 0.9s
e2e851c9 Add LazilyParsedNumber default adapter (#2060)
710a76c8 Fix JsonReader.hasNext() returning true at end of document (#2061)
be0a1f4f Remove Gradle build support (#2063)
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
  private final boolean useJdkUnsafe;

  public ConstructorConstructor(Map<Type, InstanceCreator<?>> instanceCreators, boolean useJdkUnsafe) {
    this.instanceCreators = instanceCreators;
    this.useJdkUnsafe = useJdkUnsafe;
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
    return newUnsafeAllocator(rawType);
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
      @Override public T construct() {
        try {
          @SuppressWarnings("unchecked") // T is the same raw type as is requested
          T newInstance = (T) constructor.newInstance();
          return newInstance;
        } catch (InstantiationException e) {
          // TODO: JsonParseException ?
          throw new RuntimeException("Failed to invoke " + constructor + " with no args", e);
        } catch (InvocationTargetException e) {
          // TODO: don't wrap if cause is unchecked!
          // TODO: JsonParseException ?
          throw new RuntimeException("Failed to invoke " + constructor + " with no args",
              e.getTargetException());
        } catch (IllegalAccessException e) {
          throw new AssertionError(e);
        }
      }
    };
  }

  /**
   * Constructors for common interface types like Map and List and their
   * subtypes.
   */
  @SuppressWarnings("unchecked") // use runtime checks to guarantee that 'T' is what it is
  private <T> ObjectConstructor<T> newDefaultImplementationConstructor(
      final Type type, Class<? super T> rawType) {
    if (Collection.class.isAssignableFrom(rawType)) {
      if (SortedSet.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new TreeSet<Object>();
          }
        };
      } else if (EnumSet.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @SuppressWarnings("rawtypes")
          @Override public T construct() {
            if (type instanceof ParameterizedType) {
              Type elementType = ((ParameterizedType) type).getActualTypeArguments()[0];
              if (elementType instanceof Class) {
                return (T) EnumSet.noneOf((Class)elementType);
              } else {
                throw new JsonIOException("Invalid EnumSet type: " + type.toString());
              }
            } else {
              throw new JsonIOException("Invalid EnumSet type: " + type.toString());
            }
          }
        };
      } else if (Set.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new LinkedHashSet<Object>();
          }
        };
      } else if (Queue.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new ArrayDeque<Object>();
          }
        };
      } else {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
            return (T) new ArrayList<Object>();
          }
        };
      }
    }

    if (Map.class.isAssignableFrom(rawType)) {
      if (ConcurrentNavigableMap.class.isAssignableFrom(rawType)) {
        return new ObjectConstructor<T>() {
          @Override public T construct() {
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

  private <T> ObjectConstructor<T> newUnsafeAllocator(final Class<? super T> rawType) {
    if (useJdkUnsafe) {
      return new ObjectConstructor<T>() {
        private final UnsafeAllocator unsafeAllocator = UnsafeAllocator.create();
        @Override public T construct() {
          try {
            @SuppressWarnings("unchecked")
            T newInstance = (T) unsafeAllocator.newInstance(rawType);
            return newInstance;
          } catch (Exception e) {
            throw new RuntimeException(("Unable to create instance of " + rawType + ". "
                + "Registering an InstanceCreator or a TypeAdapter for this type, or adding a no-args "
                + "constructor may fix this problem."), e);
          }
        }
      };
    } else {
      final String exceptionMessage = "Unable to create instance of " + rawType + "; usage of JDK Unsafe "
          + "is disabled. Registering an InstanceCreator or a TypeAdapter for this type, adding a no-args "
          + "constructor, or enabling usage of JDK Unsafe may fix this problem.";
      return new ObjectConstructor<T>() {
        @Override public T construct() {
          throw new JsonIOException(exceptionMessage);
        }
      };
    }
  }

  @Override public String toString() {
    return instanceCreators.toString();
  }
}
./gson/src/main/java/com/google/gson/Gson.java
./gson/src/main/java/com/google/gson/internal/bind/CollectionTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
./gson/src/test/java/com/google/gson/functional/EnumTest.java
./gson/src/test/java/com/google/gson/functional/ReusedTypeVariablesFullyResolveTest.java
./extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
e2296f42 Fix issue with recursive type variable protections to fix #1390
7d53113e fixed https://code.google.com/p/google-gson/issues/detail?id=509 by adding construction for EnumSet
2b9f81e8 Registering default type hierarchy adapters first and allow users to override them. This allows the default EnumTypeAdapter to be overridden for a specific hierachy adapter for Enum with anonymized sub-classes.
d5741b32 Don't exclude enum constants, even if they are anonymous. See issue 226.

~~~

#### 2. bash

~~~
cd /testbed && cat gson/src/test/java/com/google/gson/functional/EnumTest.java; cat gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java | sed -n 100,270p; grep -n "getMapKeyAndValueTypes" -A25 gson/src/main/java/com/google/gson/internal/\$Gson\$Types.java
~~~

**Result 2**

~~~
exit code 0, 0.2s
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

package com.google.gson.functional;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonDeserializationContext;
import com.google.gson.JsonDeserializer;
import com.google.gson.JsonElement;
import com.google.gson.JsonParseException;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.gson.annotations.SerializedName;
import com.google.gson.common.MoreAsserts;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.Collection;
import java.util.EnumSet;
import java.util.Set;
import junit.framework.TestCase;
/**
 * Functional tests for Java 5.0 enums.
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public class EnumTest extends TestCase {

  private Gson gson;

  @Override
  protected void setUp() throws Exception {
    super.setUp();
    gson = new Gson();
  }

  public void testTopLevelEnumSerialization() throws Exception {
    String result = gson.toJson(MyEnum.VALUE1);
    assertEquals('"' + MyEnum.VALUE1.toString() + '"', result);
  }

  public void testTopLevelEnumDeserialization() throws Exception {
    MyEnum result = gson.fromJson('"' + MyEnum.VALUE1.toString() + '"', MyEnum.class);
    assertEquals(MyEnum.VALUE1, result);
  }

  public void testCollectionOfEnumsSerialization() {
    Type type = new TypeToken<Collection<MyEnum>>() {}.getType();
    Collection<MyEnum> target = new ArrayList<MyEnum>();
    target.add(MyEnum.VALUE1);
    target.add(MyEnum.VALUE2);
    String expectedJson = "[\"VALUE1\",\"VALUE2\"]";
    String actualJson = gson.toJson(target);
    assertEquals(expectedJson, actualJson);
    actualJson = gson.toJson(target, type);
    assertEquals(expectedJson, actualJson);
  }

  public void testCollectionOfEnumsDeserialization() {
    Type type = new TypeToken<Collection<MyEnum>>() {}.getType();
    String json = "[\"VALUE1\",\"VALUE2\"]";
    Collection<MyEnum> target = gson.fromJson(json, type);
    MoreAsserts.assertContains(target, MyEnum.VALUE1);
    MoreAsserts.assertContains(target, MyEnum.VALUE2);
  }

  public void testClassWithEnumFieldSerialization() throws Exception {
    ClassWithEnumFields target = new ClassWithEnumFields();
    assertEquals(target.getExpectedJson(), gson.toJson(target));
  }

  public void testClassWithEnumFieldDeserialization() throws Exception {
    String json = "{value1:'VALUE1',value2:'VALUE2'}";
    ClassWithEnumFields target = gson.fromJson(json, ClassWithEnumFields.class);
    assertEquals(MyEnum.VALUE1,target.value1);
    assertEquals(MyEnum.VALUE2,target.value2);
  }

  private static enum MyEnum {
    VALUE1, VALUE2
  }

  private static class ClassWithEnumFields {
    private final MyEnum value1 = MyEnum.VALUE1;
    private final MyEnum value2 = MyEnum.VALUE2;
    public String getExpectedJson() {
      return "{\"value1\":\"" + value1 + "\",\"value2\":\"" + value2 + "\"}";
    }
  }

  /**
   * Test for issue 226.
   */
  public void testEnumSubclass() {
    assertFalse(Roshambo.class == Roshambo.ROCK.getClass());
    assertEquals("\"ROCK\"", gson.toJson(Roshambo.ROCK));
    assertEquals("[\"ROCK\",\"PAPER\",\"SCISSORS\"]", gson.toJson(EnumSet.allOf(Roshambo.class)));
    assertEquals(Roshambo.ROCK, gson.fromJson("\"ROCK\"", Roshambo.class));
    assertEquals(EnumSet.allOf(Roshambo.class),
        gson.fromJson("[\"ROCK\",\"PAPER\",\"SCISSORS\"]", new TypeToken<Set<Roshambo>>() {}.getType()));
  }

  public void testEnumSubclassWithRegisteredTypeAdapter() {
    gson = new GsonBuilder()
        .registerTypeHierarchyAdapter(Roshambo.class, new MyEnumTypeAdapter())
        .create();
    assertFalse(Roshambo.class == Roshambo.ROCK.getClass());
    assertEquals("\"123ROCK\"", gson.toJson(Roshambo.ROCK));
    assertEquals("[\"123ROCK\",\"123PAPER\",\"123SCISSORS\"]", gson.toJson(EnumSet.allOf(Roshambo.class)));
    assertEquals(Roshambo.ROCK, gson.fromJson("\"123ROCK\"", Roshambo.class));
    assertEquals(EnumSet.allOf(Roshambo.class),
        gson.fromJson("[\"123ROCK\",\"123PAPER\",\"123SCISSORS\"]", new TypeToken<Set<Roshambo>>() {}.getType()));
  }

  public void testEnumSubclassAsParameterizedType() {
    Collection<Roshambo> list = new ArrayList<Roshambo>();
    list.add(Roshambo.ROCK);
    list.add(Roshambo.PAPER);

    String json = gson.toJson(list);
    assertEquals("[\"ROCK\",\"PAPER\"]", json);

    Type collectionType = new TypeToken<Collection<Roshambo>>() {}.getType();
    Collection<Roshambo> actualJsonList = gson.fromJson(json, collectionType);
    MoreAsserts.assertContains(actualJsonList, Roshambo.ROCK);
    MoreAsserts.assertContains(actualJsonList, Roshambo.PAPER);
  }

  public void testEnumCaseMapping() {
    assertEquals(Gender.MALE, gson.fromJson("\"boy\"", Gender.class));
    assertEquals("\"boy\"", gson.toJson(Gender.MALE, Gender.class));
  }

  public void testEnumSet() {
    EnumSet<Roshambo> foo = EnumSet.of(Roshambo.ROCK, Roshambo.PAPER);
    String json = gson.toJson(foo);
    Type type = new TypeToken<EnumSet<Roshambo>>() {}.getType();
    EnumSet<Roshambo> bar = gson.fromJson(json, type);
    assertTrue(bar.contains(Roshambo.ROCK));
    assertTrue(bar.contains(Roshambo.PAPER));
    assertFalse(bar.contains(Roshambo.SCISSORS));
  }

  public enum Roshambo {
    ROCK {
      @Override Roshambo defeats() {
        return SCISSORS;
      }
    },
    PAPER {
      @Override Roshambo defeats() {
        return ROCK;
      }
    },
    SCISSORS {
      @Override Roshambo defeats() {
        return PAPER;
      }
    };

    abstract Roshambo defeats();
  }

  private static class MyEnumTypeAdapter
      implements JsonSerializer<Roshambo>, JsonDeserializer<Roshambo> {
    @Override public JsonElement serialize(Roshambo src, Type typeOfSrc, JsonSerializationContext context) {
      return new JsonPrimitive("123" + src.name());
    }

    @Override public Roshambo deserialize(JsonElement json, Type classOfT, JsonDeserializationContext context)
        throws JsonParseException {
      return Roshambo.valueOf(json.getAsString().substring(3));
    }
  }

  public enum Gender {
    @SerializedName("boy")
    MALE,

    @SerializedName("girl")
    FEMALE
  }

  public void testEnumClassWithFields() {
    assertEquals("\"RED\"", gson.toJson(Color.RED));
    assertEquals("red", gson.fromJson("RED", Color.class).value);
  }

  public enum Color {
    RED("red", 1), BLUE("blue", 2), GREEN("green", 3);
    String value;
    int index;
    private Color(String value, int index) {
      this.value = value;
      this.index = index;
    }
  }
}
 *   ]
 * }</pre>
 * This format will serialize and deserialize just fine as long as this adapter
 * is registered.
 */
public final class MapTypeAdapterFactory implements TypeAdapterFactory {
  private final ConstructorConstructor constructorConstructor;
  final boolean complexMapKeySerialization;

  public MapTypeAdapterFactory(ConstructorConstructor constructorConstructor,
      boolean complexMapKeySerialization) {
    this.constructorConstructor = constructorConstructor;
    this.complexMapKeySerialization = complexMapKeySerialization;
  }

  @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
    Type type = typeToken.getType();

    Class<? super T> rawType = typeToken.getRawType();
    if (!Map.class.isAssignableFrom(rawType)) {
      return null;
    }

    Class<?> rawTypeOfSrc = $Gson$Types.getRawType(type);
    Type[] keyAndValueTypes = $Gson$Types.getMapKeyAndValueTypes(type, rawTypeOfSrc);
    TypeAdapter<?> keyAdapter = getKeyAdapter(gson, keyAndValueTypes[0]);
    TypeAdapter<?> valueAdapter = gson.getAdapter(TypeToken.get(keyAndValueTypes[1]));
    ObjectConstructor<T> constructor = constructorConstructor.get(typeToken);

    @SuppressWarnings({"unchecked", "rawtypes"})
    // we don't define a type parameter for the key or value types
    TypeAdapter<T> result = new Adapter(gson, keyAndValueTypes[0], keyAdapter,
        keyAndValueTypes[1], valueAdapter, constructor);
    return result;
  }

  /**
   * Returns a type adapter that writes the value as a string.
   */
  private TypeAdapter<?> getKeyAdapter(Gson context, Type keyType) {
    return (keyType == boolean.class || keyType == Boolean.class)
        ? TypeAdapters.BOOLEAN_AS_STRING
        : context.getAdapter(TypeToken.get(keyType));
  }

  private final class Adapter<K, V> extends TypeAdapter<Map<K, V>> {
    private final TypeAdapter<K> keyTypeAdapter;
    private final TypeAdapter<V> valueTypeAdapter;
    private final ObjectConstructor<? extends Map<K, V>> constructor;

    public Adapter(Gson context, Type keyType, TypeAdapter<K> keyTypeAdapter,
        Type valueType, TypeAdapter<V> valueTypeAdapter,
        ObjectConstructor<? extends Map<K, V>> constructor) {
      this.keyTypeAdapter =
        new TypeAdapterRuntimeTypeWrapper<K>(context, keyTypeAdapter, keyType);
      this.valueTypeAdapter =
        new TypeAdapterRuntimeTypeWrapper<V>(context, valueTypeAdapter, valueType);
      this.constructor = constructor;
    }

    @Override public Map<K, V> read(JsonReader in) throws IOException {
      JsonToken peek = in.peek();
      if (peek == JsonToken.NULL) {
        in.nextNull();
        return null;
      }

      Map<K, V> map = constructor.construct();

      if (peek == JsonToken.BEGIN_ARRAY) {
        in.beginArray();
        while (in.hasNext()) {
          in.beginArray(); // entry array
          K key = keyTypeAdapter.read(in);
          V value = valueTypeAdapter.read(in);
          V replaced = map.put(key, value);
          if (replaced != null) {
            throw new JsonSyntaxException("duplicate key: " + key);
          }
          in.endArray();
        }
        in.endArray();
      } else {
        in.beginObject();
        while (in.hasNext()) {
          JsonReaderInternalAccess.INSTANCE.promoteNameToValue(in);
          K key = keyTypeAdapter.read(in);
          V value = valueTypeAdapter.read(in);
          V replaced = map.put(key, value);
          if (replaced != null) {
            throw new JsonSyntaxException("duplicate key: " + key);
          }
        }
        in.endObject();
      }
      return map;
    }

    @Override public void write(JsonWriter out, Map<K, V> map) throws IOException {
      if (map == null) {
        out.nullValue();
        return;
      }

      if (!complexMapKeySerialization) {
        out.beginObject();
        for (Map.Entry<K, V> entry : map.entrySet()) {
          out.name(String.valueOf(entry.getKey()));
          valueTypeAdapter.write(out, entry.getValue());
        }
        out.endObject();
        return;
      }

      boolean hasComplexKeys = false;
      List<JsonElement> keys = new ArrayList<JsonElement>(map.size());

      List<V> values = new ArrayList<V>(map.size());
      for (Map.Entry<K, V> entry : map.entrySet()) {
        JsonElement keyElement = keyTypeAdapter.toJsonTree(entry.getKey());
        keys.add(keyElement);
        values.add(entry.getValue());
        hasComplexKeys |= keyElement.isJsonArray() || keyElement.isJsonObject();
      }

      if (hasComplexKeys) {
        out.beginArray();
        for (int i = 0, size = keys.size(); i < size; i++) {
          out.beginArray(); // entry array
          Streams.write(keys.get(i), out);
          valueTypeAdapter.write(out, values.get(i));
          out.endArray();
        }
        out.endArray();
      } else {
        out.beginObject();
        for (int i = 0, size = keys.size(); i < size; i++) {
          JsonElement keyElement = keys.get(i);
          out.name(keyToString(keyElement));
          valueTypeAdapter.write(out, values.get(i));
        }
        out.endObject();
      }
    }

    private String keyToString(JsonElement keyElement) {
      if (keyElement.isJsonPrimitive()) {
        JsonPrimitive primitive = keyElement.getAsJsonPrimitive();
        if (primitive.isNumber()) {
          return String.valueOf(primitive.getAsNumber());
        } else if (primitive.isBoolean()) {
          return Boolean.toString(primitive.getAsBoolean());
        } else if (primitive.isString()) {
          return primitive.getAsString();
        } else {
          throw new AssertionError();
        }
      } else if (keyElement.isJsonNull()) {
        return "null";
      } else {
        throw new AssertionError();
      }
    }
  }
}
322:  public static Type[] getMapKeyAndValueTypes(Type context, Class<?> contextRawType) {
323-    /*
324-     * Work around a problem with the declaration of java.util.Properties. That
325-     * class should extend Hashtable<String, String>, but it's declared to
326-     * extend Hashtable<Object, Object>.
327-     */
328-    if (context == Properties.class) {
329-      return new Type[] { String.class, String.class }; // TODO: test subclasses of Properties!
330-    }
331-
332-    Type mapType = getSupertype(context, contextRawType, Map.class);
333-    // TODO: strip wildcards?
334-    if (mapType instanceof ParameterizedType) {
335-      ParameterizedType mapParameterizedType = (ParameterizedType) mapType;
336-      return mapParameterizedType.getActualTypeArguments();
337-    }
338-    return new Type[] { Object.class, Object.class };
339-  }
340-
341-  public static Type resolve(Type context, Class<?> contextRawType, Type toResolve) {
342-
343-    return resolve(context, contextRawType, toResolve, new HashMap<TypeVariable<?>, Type>());
344-  }
345-
346-  private static Type resolve(Type context, Class<?> contextRawType, Type toResolve,
347-                              Map<TypeVariable<?>, Type> visitedTypeVariables) {

~~~

**Assistant**

~~~
The gap is in `newDefaultImplementationConstructor`: it special-cases `EnumSet` but not `EnumMap`. I'll write the tests first.
~~~

#### 3. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/EnumTest.java",
 "old": "    assertFalse(bar.contains(Roshambo.SCISSORS));\n  }\n",
 "new": "    assertFalse(bar.contains(Roshambo.SCISSORS));\n  }\n\n  public void testEnumMap() throws Exception {\n    EnumMap<MyEnum, String> map = new EnumMap<MyEnum, String>(MyEnum.class);\n    map.put(MyEnum.VALUE1, \"test\");\n    String json = gson.toJson(map);\n    assertEquals(\"{\\\"VALUE1\\\":\\\"test\\\"}\", json);\n\n    Type type = new TypeToken<EnumMap<MyEnum, String>>() {}.getType();\n    EnumMap<?, ?> actualMap = gson.fromJson(\"{\\\"VALUE1\\\":\\\"test\\\"}\", type);\n    Map<?, ?> expectedMap = Collections.singletonMap(MyEnum.VALUE1, \"test\");\n    assertEquals(expectedMap, actualMap);\n  }\n\n  public void testEnumMapEmptyAndNull() {\n    Type type = new TypeToken<EnumMap<MyEnum, String>>() {}.getType();\n    EnumMap<MyEnum, String> map = gson.fromJson(\"{}\", type);\n    assertTrue(map.isEmpty());\n    // Must be usable with the correct key type\n    map.put(MyEnum.VALUE2, \"a\");\n    assertEquals(\"a\", map.get(MyEnum.VALUE2));\n\n    assertNull(gson.fromJson(\"null\", type));\n  }\n\n  public void testEnumMapWithEnumSubclassKeys() {\n    Type type = new TypeToken<EnumMap<Roshambo, Integer>>() {}.getType();\n    EnumMap<Roshambo, Integer> map = gson.fromJson(\"{\\\"PAPER\\\":2,\\\"ROCK\\\":1}\", type);\n    assertEquals(2, map.size());\n    assertEquals((Integer) 1, map.get(Roshambo.ROCK));\n    assertEquals((Integer) 2, map.get(Roshambo.PAPER));\n  }\n\n  public void testEnumMapAsArrayOfEntries() {\n    Type type = new TypeToken<EnumMap<MyEnum, String>>() {}.getType();\n    EnumMap<MyEnum, String> map = gson.fromJson(\"[[\\\"VALUE1\\\",\\\"a\\\"],[\\\"VALUE2\\\",\\\"b\\\"]]\", type);\n    assertEquals(2, map.size());\n    assertEquals(\"a\", map.get(MyEnum.VALUE1));\n    assertEquals(\"b\", map.get(MyEnum.VALUE2));\n  }\n\n  public void testEnumMapField() {\n    ClassWithEnumMapField target =\n        gson.fromJson(\"{\\\"map\\\":{\\\"VALUE2\\\":[\\\"a\\\"]}}\", ClassWithEnumMapField.class);\n    assertEquals(Collections.singletonMap(MyEnum.VALUE2, Collections.singletonList(\"a\")), target.map);\n  }\n\n  private static class ClassWithEnumMapField {\n    EnumMap<MyEnum, List<String>> map;\n  }\n\n  /** Key type is unknown, should fail the same way as for {@code EnumSet} */\n  public void testEnumMapAndEnumSetInvalidType() {\n    Type[] types = {\n        EnumMap.class,\n        new TypeToken<EnumMap<? extends MyEnum, String>>() {}.getType(),\n    };\n    for (Type type : types) {\n      try {\n        gson.fromJson(\"{}\", type);\n        fail();\n      } catch (JsonIOException expected) {\n        assertEquals(\"Invalid EnumMap type: \" + $Gson$Types.canonicalize(type), expected.getMessage());\n      }\n    }\n\n    try {\n      gson.fromJson(\"[]\", EnumSet.class);\n      fail();\n    } catch (JsonIOException expected) {\n      assertEquals(\"Invalid EnumSet type: \" + EnumSet.class, expected.getMessage());\n    }\n  }\n\n  /** Custom subclass with no-args constructor should not be treated as {@code EnumMap} */\n  public void testCustomEnumMapSubclass() {\n    CustomEnumMap map = gson.fromJson(\"{\\\"VALUE1\\\":\\\"test\\\"}\", CustomEnumMap.class);\n    assertEquals(Collections.singletonMap(MyEnum.VALUE1, \"test\"), map);\n  }\n\n  @SuppressWarnings(\"serial\")\n  private static class CustomEnumMap extends EnumMap<MyEnum, String> {\n    @SuppressWarnings(\"unused\") // called by Gson\n    CustomEnumMap() {\n      super(MyEnum.class);\n    }\n  }\n\n  public void testEnumMapInstanceCreator() {\n    Type type = new TypeToken<EnumMap<MyEnum, String>>() {}.getType();\n    gson = new GsonBuilder()\n        .registerTypeAdapter(type, new InstanceCreator<EnumMap<MyEnum, String>>() {\n          @Override public EnumMap<MyEnum, String> createInstance(Type type) {\n            return new CustomEnumMap();\n          }\n        })\n        .create();\n    EnumMap<MyEnum, String> map = gson.fromJson(\"{\\\"VALUE1\\\":\\\"test\\\"}\", type);\n    assertTrue(map instanceof CustomEnumMap);\n    assertEquals(\"test\", map.get(MyEnum.VALUE1));\n  }\n"
}
~~~

**Result 3**

~~~
Edited gson/src/test/java/com/google/gson/functional/EnumTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/EnumTest.java",
 "old": "import java.util.EnumSet;\nimport java.util.Set;",
 "new": "import java.util.Collections;\nimport java.util.EnumMap;\nimport java.util.EnumSet;\nimport java.util.List;\nimport java.util.Map;\nimport java.util.Set;"
}
~~~

**Result 4**

~~~
Edited gson/src/test/java/com/google/gson/functional/EnumTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/EnumTest.java",
 "old": "import com.google.gson.JsonParseException;",
 "new": "import com.google.gson.InstanceCreator;\nimport com.google.gson.JsonIOException;\nimport com.google.gson.JsonParseException;"
}
~~~

**Result 5**

~~~
Edited gson/src/test/java/com/google/gson/functional/EnumTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/EnumTest.java",
 "old": "import com.google.gson.common.MoreAsserts;",
 "new": "import com.google.gson.common.MoreAsserts;\nimport com.google.gson.internal.$Gson$Types;"
}
~~~

**Result 6**

~~~
Edited gson/src/test/java/com/google/gson/functional/EnumTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am test -DfailIfNoTests=false -Dtest=EnumTest 2>&1 | grep -v \"^\\sat \" | head -60",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 30.6s
 [proguard] ProGuard, version 7.2.0-beta4
[ERROR] Tests run: 20, Failures: 1, Errors: 5, Skipped: 0, Time elapsed: 0.147 s <<< FAILURE! - in com.google.gson.functional.EnumTest
[ERROR] com.google.gson.functional.EnumTest.testEnumMap  Time elapsed: 0.013 s  <<< ERROR!
java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class java.util.EnumMap (java.util.LinkedHashMap and java.util.EnumMap are in module java.base of loader 'bootstrap')

[ERROR] com.google.gson.functional.EnumTest.testEnumMapAsArrayOfEntries  Time elapsed: 0.002 s  <<< ERROR!
java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class java.util.EnumMap (java.util.LinkedHashMap and java.util.EnumMap are in module java.base of loader 'bootstrap')

[ERROR] com.google.gson.functional.EnumTest.testEnumMapEmptyAndNull  Time elapsed: 0.005 s  <<< ERROR!
java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class java.util.EnumMap (java.util.LinkedHashMap and java.util.EnumMap are in module java.base of loader 'bootstrap')

[ERROR] com.google.gson.functional.EnumTest.testEnumMapField  Time elapsed: 0 s  <<< ERROR!
java.lang.IllegalArgumentException: Can not set java.util.EnumMap field com.google.gson.functional.EnumTest$ClassWithEnumMapField.map to java.util.LinkedHashMap

[ERROR] com.google.gson.functional.EnumTest.testEnumMapWithEnumSubclassKeys  Time elapsed: 0 s  <<< ERROR!
java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class java.util.EnumMap (java.util.LinkedHashMap and java.util.EnumMap are in module java.base of loader 'bootstrap')

[ERROR] com.google.gson.functional.EnumTest.testEnumMapAndEnumSetInvalidType  Time elapsed: 0 s  <<< FAILURE!
junit.framework.AssertionFailedError

[ERROR] Failures:
[ERROR]   EnumTest.testEnumMapAndEnumSetInvalidType:225
[ERROR] Errors:
[ERROR]   EnumTest.testEnumMap:174 ClassCast class java.util.LinkedHashMap cannot be cas...
[ERROR]   EnumTest.testEnumMapAsArrayOfEntries:200 ClassCast class java.util.LinkedHashM...
[ERROR]   EnumTest.testEnumMapEmptyAndNull:181 ClassCast class java.util.LinkedHashMap c...
[ERROR]   EnumTest.testEnumMapField:208 ? IllegalArgument Can not set java.util.EnumMap ...
[ERROR]   EnumTest.testEnumMapWithEnumSubclassKeys:192 ClassCast class java.util.LinkedH...
[ERROR] Tests run: 20, Failures: 1, Errors: 5, Skipped: 0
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

~~~

**Solver note**

~~~
The new tests fail for the reason in the issue, while the existing behaviours still pass. Next I'll apply the fix, matching `EnumMap` exactly.


~~~

#### 8. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java",
 "old": "    if (Map.class.isAssignableFrom(rawType)) {\n      if (ConcurrentNavigableMap",
 "new": "    if (Map.class.isAssignableFrom(rawType)) {\n      // Only support EnumMap itself, but not custom subclasses; their type parameters might\n      // have a completely different meaning\n      if (rawType == EnumMap.class) {\n        return new ObjectConstructor<T>() {\n          @SuppressWarnings(\"rawtypes\")\n          @Override public T construct() {\n            if (type instanceof ParameterizedType) {\n              Type keyType = ((ParameterizedType) type).getActualTypeArguments()[0];\n              if (keyType instanceof Class) {\n                return (T) new EnumMap((Class) keyType);\n              } else {\n                throw new JsonIOException(\"Invalid EnumMap type: \" + type.toString());\n              }\n            } else {\n              throw new JsonIOException(\"Invalid EnumMap type: \" + type.toString());\n            }\n          }\n        };\n      } else if (ConcurrentNavigableMap"
}
~~~

**Result 8**

~~~
Edited gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java",
 "old": "import java.util.EnumSet;",
 "new": "import java.util.EnumMap;\nimport java.util.EnumSet;"
}
~~~

**Result 9**

~~~
Edited gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java (1 replacement(s)).
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed && mvn -o -pl gson -am test 2>&1 | grep -E \"ERROR|WARN.*ConstructorC|Tests run:|BUILD\" | tail -20; git status --short; git diff gson/src/main",
 "timeout_s": 900
}
~~~

**Result 10**

~~~
exit code 0, 24.8s
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s - in com.google.gson.functional.MoreSpecificTypeSerializationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s - in com.google.gson.functional.TreeTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.CustomSerializerTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.functional.JavaUtilConcurrentAtomicTest
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s - in com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s - in com.google.gson.functional.UncategorizedTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.functional.EnumWithObfuscatedTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s - in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s - in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.062 s - in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s - in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.CommentsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1096, Failures: 0, Errors: 0, Skipped: 1
[INFO] BUILD SUCCESS
 M gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
 M gson/src/test/java/com/google/gson/functional/EnumTest.java
diff --git a/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java b/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
index aa1e3ff6..bd2a0ff6 100644
--- a/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
+++ b/gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java
@@ -23,6 +23,7 @@ import java.lang.reflect.Type;
 import java.util.ArrayDeque;
 import java.util.ArrayList;
 import java.util.Collection;
+import java.util.EnumMap;
 import java.util.EnumSet;
 import java.util.LinkedHashMap;
 import java.util.LinkedHashSet;
@@ -199,7 +200,25 @@ public final class ConstructorConstructor {
     }

     if (Map.class.isAssignableFrom(rawType)) {
-      if (ConcurrentNavigableMap.class.isAssignableFrom(rawType)) {
+      // Only support EnumMap itself, but not custom subclasses; their type parameters might
+      // have a completely different meaning
+      if (rawType == EnumMap.class) {
+        return new ObjectConstructor<T>() {
+          @SuppressWarnings("rawtypes")
+          @Override public T construct() {
+            if (type instanceof ParameterizedType) {
+              Type keyType = ((ParameterizedType) type).getActualTypeArguments()[0];
+              if (keyType instanceof Class) {
+                return (T) new EnumMap((Class) keyType);
+              } else {
+                throw new JsonIOException("Invalid EnumMap type: " + type.toString());
+              }
+            } else {
+              throw new JsonIOException("Invalid EnumMap type: " + type.toString());
+            }
+          }
+        };
+      } else if (ConcurrentNavigableMap.class.isAssignableFrom(rawType)) {
         return new ObjectConstructor<T>() {
           @Override public T construct() {
             return (T) new ConcurrentSkipListMap<Object, Object>();

~~~

**Assistant**

~~~
Gson now deserializes `EnumMap<K, V>` into a real `EnumMap`, so the issue's example passes instead of throwing `ClassCastException`. The full `gson` module test suite passes.

**Cause:** `ConstructorConstructor` had special handling for `EnumSet` but none for `EnumMap`. `EnumMap` has no no-args constructor, so Gson fell back to a `LinkedHashMap`.

**Fix (`ConstructorConstructor.java`):** when the requested type is `EnumMap`, Gson now creates one using the key type from the type parameters, the same way `EnumSet` works.
- **Unknown key type:** a raw `EnumMap` or `EnumMap<? extends MyEnum, …>` now throws `JsonIOException("Invalid EnumMap type: …")`, matching `EnumSet`.
- **Unchanged:** registered `InstanceCreator`s and custom subclasses with a no-args constructor still take priority. Custom subclasses without one are still unsupported.

**Tests (`EnumTest`):** I added the issue's example and these cases:
- empty and `null` JSON
- enum constants with bodies
- the array-of-entries form
- an `EnumMap` field
- invalid key types
- a custom subclass
- an `InstanceCreator`

**Unknown constants:** if the JSON contains a key that isn't a constant of the enum, Gson's enum adapter returns `null` for it. `EnumMap` rejects null keys, so that will throw a `NullPointerException`. `EnumSet` rejects nulls in the same way, so I left this as it is.
~~~

Session completed.
