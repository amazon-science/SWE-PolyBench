# google__gson-2498

Local evaluation result: resolved.

Submitted patch SHA-256: `12b51b78b5d10efe8a615e5c95db1726e2f616ac689f3a9f7653ffd7226c6af2`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short && grep -rniE "anonymous|isLocalClass|excludeClass|Excluder" --include=*.java --include=*.md . | grep -v "^./gson/src/main/java/com/google/gson/internal/Excluder.java" | head -80
~~~

**Result 1**

~~~
exit code 0, 0.2s
2032818e Bump com.diffplug.spotless:spotless-maven-plugin from 2.41.1 to 2.43.0 (#2603)
ce86ecdf Bump com.google.truth:truth from 1.2.0 to 1.3.0 (#2602)
51cce39e Bump com.google.protobuf:protobuf-java from 3.25.1 to 3.25.2 (#2596)
45664917 Bump org.apache.maven.plugins:maven-failsafe-plugin from 3.2.3 to 3.2.5 (#2594)
97b663b0 Bump org.apache.maven.plugins:maven-surefire-plugin from 3.2.3 to 3.2.5 (#2595)
./gson/src/main/java/com/google/gson/Gson.java:21:import com.google.gson.internal.Excluder;
./gson/src/main/java/com/google/gson/Gson.java:193:  final Excluder excluder;
./gson/src/main/java/com/google/gson/Gson.java:255:        Excluder.DEFAULT,
./gson/src/main/java/com/google/gson/Gson.java:279:      Excluder excluder,
./gson/src/main/java/com/google/gson/Gson.java:300:    this.excluder = excluder;
./gson/src/main/java/com/google/gson/Gson.java:329:    // the excluder must precede all adapters that handle user-defined types
./gson/src/main/java/com/google/gson/Gson.java:330:    factories.add(excluder);
./gson/src/main/java/com/google/gson/Gson.java:394:            excluder,
./gson/src/main/java/com/google/gson/Gson.java:417:  public Excluder excluder() {
./gson/src/main/java/com/google/gson/Gson.java:418:    return excluder;
./gson/src/main/java/com/google/gson/Gson.java:1149:   * @param typeOfT The specific genericized type of src. You should create an anonymous subclass of
./gson/src/main/java/com/google/gson/Gson.java:1242:   * @param typeOfT The specific genericized type of src. You should create an anonymous subclass of
./gson/src/main/java/com/google/gson/Gson.java:1327:   * @param typeOfT The specific genericized type of src. You should create an anonymous subclass of
./gson/src/main/java/com/google/gson/Gson.java:1442:   * @param typeOfT The specific genericized type of src. You should create an anonymous subclass of
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:1034:            rawType = rawType.getSuperclass(); // handle anonymous subclasses
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:32:import com.google.gson.internal.Excluder;
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:63:  private final Excluder excluder;
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:70:      Excluder excluder,
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:75:    this.excluder = excluder;
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:81:    return !excluder.excludeClass(f.getType(), serialize) && !excluder.excludeField(f, serialize);
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:447:      // Explicit final variable to allow usage in the anonymous class below
./gson/src/main/java/com/google/gson/reflect/TypeToken.java:36: * anonymous class:
./gson/src/main/java/com/google/gson/reflect/TypeToken.java:40: * <p>Capturing a type variable as type argument of an anonymous {@code TypeToken} subclass is not
./gson/src/main/java/com/google/gson/reflect/TypeToken.java:62:   * <p>Clients create an empty anonymous subclass. Doing so embeds the type parameter in the
./gson/src/main/java/com/google/gson/reflect/TypeToken.java:63:   * anonymous class's type hierarchy so we can reconstitute it at runtime despite erasure, for
./gson/src/main/java/com/google/gson/reflect/TypeToken.java:68:   * @throws IllegalArgumentException If the anonymous {@code TypeToken} subclass captures a type
./gson/src/main/java/com/google/gson/GsonBuilder.java:36:import com.google.gson.internal.Excluder;
./gson/src/main/java/com/google/gson/GsonBuilder.java:94:  private Excluder excluder = Excluder.DEFAULT;
./gson/src/main/java/com/google/gson/GsonBuilder.java:132:    this.excluder = gson.excluder;
./gson/src/main/java/com/google/gson/GsonBuilder.java:174:    excluder = excluder.withVersion(version);
./gson/src/main/java/com/google/gson/GsonBuilder.java:195:    excluder = excluder.withModifiers(modifiers);
./gson/src/main/java/com/google/gson/GsonBuilder.java:225:    excluder = excluder.excludeFieldsWithoutExposeAnnotation();
./gson/src/main/java/com/google/gson/GsonBuilder.java:353:    excluder = excluder.disableInnerClassSerialization();
./gson/src/main/java/com/google/gson/GsonBuilder.java:457:      excluder = excluder.withExclusionStrategy(strategy, true, true);
./gson/src/main/java/com/google/gson/GsonBuilder.java:479:    excluder = excluder.withExclusionStrategy(strategy, true, false);
./gson/src/main/java/com/google/gson/GsonBuilder.java:500:    excluder = excluder.withExclusionStrategy(strategy, false, true);
./gson/src/main/java/com/google/gson/GsonBuilder.java:881:        excluder,
./gson/src/test/java/com/google/gson/GsonTest.java:23:import com.google.gson.internal.Excluder;
./gson/src/test/java/com/google/gson/GsonTest.java:49:  private static final Excluder CUSTOM_EXCLUDER =
./gson/src/test/java/com/google/gson/GsonTest.java:50:      Excluder.DEFAULT.excludeFieldsWithoutExposeAnnotation().disableInnerClassSerialization();
./gson/src/test/java/com/google/gson/GsonTest.java:70:  public void testOverridesDefaultExcluder() {
./gson/src/test/java/com/google/gson/GsonTest.java:73:            CUSTOM_EXCLUDER,
./gson/src/test/java/com/google/gson/GsonTest.java:95:    assertThat(gson.excluder).isEqualTo(CUSTOM_EXCLUDER);
./gson/src/test/java/com/google/gson/GsonTest.java:105:            CUSTOM_EXCLUDER,
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:22:import com.google.gson.internal.Excluder;
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:32:  private Excluder excluder = Excluder.DEFAULT.excludeFieldsWithoutExposeAnnotation();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:36:    assertThat(excluder.excludeClass(MockObject.class, true)).isFalse();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:37:    assertThat(excluder.excludeClass(MockObject.class, false)).isFalse();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:43:    assertThat(excluder.excludeField(f, true)).isTrue();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:44:    assertThat(excluder.excludeField(f, false)).isTrue();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:50:    assertThat(excluder.excludeField(f, true)).isTrue();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:51:    assertThat(excluder.excludeField(f, false)).isTrue();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:57:    assertThat(excluder.excludeField(f, true)).isFalse();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:58:    assertThat(excluder.excludeField(f, false)).isFalse();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:64:    assertThat(excluder.excludeField(f, true)).isFalse();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:65:    assertThat(excluder.excludeField(f, false)).isFalse();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:71:    assertThat(excluder.excludeField(f, true)).isFalse();
./gson/src/test/java/com/google/gson/ExposeAnnotationExclusionStrategyTest.java:72:    assertThat(excluder.excludeField(f, false)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:24:import com.google.gson.internal.Excluder;
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:28: * Unit tests for the {@link Excluder} class.
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:37:    Excluder excluder = Excluder.DEFAULT.withVersion(VERSION);
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:38:    assertThat(excluder.excludeClass(MockClassSince.class, true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:39:    assertThat(excluder.excludeField(MockClassSince.class.getField("someField"), true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:42:    assertThat(excluder.excludeClass(MockClassUntil.class, true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:43:    assertThat(excluder.excludeField(MockClassUntil.class.getField("someField"), true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:45:    assertThat(excluder.excludeClass(MockClassBoth.class, true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:46:    assertThat(excluder.excludeField(MockClassBoth.class.getField("someField"), true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:51:    Excluder excluder = Excluder.DEFAULT.withVersion(VERSION + 5);
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:52:    assertThat(excluder.excludeClass(MockClassSince.class, true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:53:    assertThat(excluder.excludeField(MockClassSince.class.getField("someField"), true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:55:    assertThat(excluder.excludeClass(MockClassUntil.class, true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:56:    assertThat(excluder.excludeField(MockClassUntil.class.getField("someField"), true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:58:    assertThat(excluder.excludeClass(MockClassBoth.class, true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:59:    assertThat(excluder.excludeField(MockClassBoth.class.getField("someField"), true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:64:    Excluder excluder = Excluder.DEFAULT.withVersion(VERSION - 5);
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:65:    assertThat(excluder.excludeClass(MockClassSince.class, true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:66:    assertThat(excluder.excludeField(MockClassSince.class.getField("someField"), true)).isTrue();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:68:    assertThat(excluder.excludeClass(MockClassUntil.class, true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:69:    assertThat(excluder.excludeField(MockClassUntil.class.getField("someField"), true)).isFalse();
./gson/src/test/java/com/google/gson/VersionExclusionStrategyTest.java:71:    assertThat(excluder.excludeClass(MockClassBoth.class, true)).isTrue();

~~~

#### 2. bash

~~~
cd /testbed && cat gson/src/main/java/com/google/gson/internal/Excluder.java gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
~~~

**Result 2**

~~~
exit code 0, 0.1s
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

package com.google.gson.internal;

import com.google.gson.ExclusionStrategy;
import com.google.gson.FieldAttributes;
import com.google.gson.Gson;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.annotations.Expose;
import com.google.gson.annotations.Since;
import com.google.gson.annotations.Until;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.lang.reflect.Field;
import java.lang.reflect.Modifier;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/**
 * This class selects which fields and types to omit. It is configurable, supporting version
 * attributes {@link Since} and {@link Until}, modifiers, synthetic fields, anonymous and local
 * classes, inner classes, and fields with the {@link Expose} annotation.
 *
 * <p>This class is a type adapter factory; types that are excluded will be adapted to null. It may
 * delegate to another type adapter if only one direction is excluded.
 *
 * @author Joel Leitch
 * @author Jesse Wilson
 */
public final class Excluder implements TypeAdapterFactory, Cloneable {
  private static final double IGNORE_VERSIONS = -1.0d;
  public static final Excluder DEFAULT = new Excluder();

  private double version = IGNORE_VERSIONS;
  private int modifiers = Modifier.TRANSIENT | Modifier.STATIC;
  private boolean serializeInnerClasses = true;
  private boolean requireExpose;
  private List<ExclusionStrategy> serializationStrategies = Collections.emptyList();
  private List<ExclusionStrategy> deserializationStrategies = Collections.emptyList();

  @Override
  protected Excluder clone() {
    try {
      return (Excluder) super.clone();
    } catch (CloneNotSupportedException e) {
      throw new AssertionError(e);
    }
  }

  public Excluder withVersion(double ignoreVersionsAfter) {
    Excluder result = clone();
    result.version = ignoreVersionsAfter;
    return result;
  }

  public Excluder withModifiers(int... modifiers) {
    Excluder result = clone();
    result.modifiers = 0;
    for (int modifier : modifiers) {
      result.modifiers |= modifier;
    }
    return result;
  }

  public Excluder disableInnerClassSerialization() {
    Excluder result = clone();
    result.serializeInnerClasses = false;
    return result;
  }

  public Excluder excludeFieldsWithoutExposeAnnotation() {
    Excluder result = clone();
    result.requireExpose = true;
    return result;
  }

  public Excluder withExclusionStrategy(
      ExclusionStrategy exclusionStrategy, boolean serialization, boolean deserialization) {
    Excluder result = clone();
    if (serialization) {
      result.serializationStrategies = new ArrayList<>(serializationStrategies);
      result.serializationStrategies.add(exclusionStrategy);
    }
    if (deserialization) {
      result.deserializationStrategies = new ArrayList<>(deserializationStrategies);
      result.deserializationStrategies.add(exclusionStrategy);
    }
    return result;
  }

  @Override
  public <T> TypeAdapter<T> create(final Gson gson, final TypeToken<T> type) {
    Class<?> rawType = type.getRawType();
    boolean excludeClass = excludeClassChecks(rawType);

    final boolean skipSerialize = excludeClass || excludeClassInStrategy(rawType, true);
    final boolean skipDeserialize = excludeClass || excludeClassInStrategy(rawType, false);

    if (!skipSerialize && !skipDeserialize) {
      return null;
    }

    return new TypeAdapter<T>() {
      /** The delegate is lazily created because it may not be needed, and creating it may fail. */
      private TypeAdapter<T> delegate;

      @Override
      public T read(JsonReader in) throws IOException {
        if (skipDeserialize) {
          in.skipValue();
          return null;
        }
        return delegate().read(in);
      }

      @Override
      public void write(JsonWriter out, T value) throws IOException {
        if (skipSerialize) {
          out.nullValue();
          return;
        }
        delegate().write(out, value);
      }

      private TypeAdapter<T> delegate() {
        TypeAdapter<T> d = delegate;
        return d != null ? d : (delegate = gson.getDelegateAdapter(Excluder.this, type));
      }
    };
  }

  public boolean excludeField(Field field, boolean serialize) {
    if ((modifiers & field.getModifiers()) != 0) {
      return true;
    }

    if (version != Excluder.IGNORE_VERSIONS
        && !isValidVersion(field.getAnnotation(Since.class), field.getAnnotation(Until.class))) {
      return true;
    }

    if (field.isSynthetic()) {
      return true;
    }

    if (requireExpose) {
      Expose annotation = field.getAnnotation(Expose.class);
      if (annotation == null || (serialize ? !annotation.serialize() : !annotation.deserialize())) {
        return true;
      }
    }

    if (!serializeInnerClasses && isInnerClass(field.getType())) {
      return true;
    }

    if (isAnonymousOrNonStaticLocal(field.getType())) {
      return true;
    }

    List<ExclusionStrategy> list = serialize ? serializationStrategies : deserializationStrategies;
    if (!list.isEmpty()) {
      FieldAttributes fieldAttributes = new FieldAttributes(field);
      for (ExclusionStrategy exclusionStrategy : list) {
        if (exclusionStrategy.shouldSkipField(fieldAttributes)) {

...[17209 characters omitted]...
 accessor,
                serializedName,
                TypeToken.get(fieldType),
                serialize,
                blockInaccessible);

        if (deserialize) {
          for (String name : fieldNames) {
            BoundField replaced = deserializedFields.put(name, boundField);

            if (replaced != null) {
              throw createDuplicateFieldException(originalRaw, name, replaced.field, field);
            }
          }
        }

        if (serialize) {
          BoundField replaced = serializedFields.put(serializedName, boundField);
          if (replaced != null) {
            throw createDuplicateFieldException(originalRaw, serializedName, replaced.field, field);
          }
        }
      }
      type = TypeToken.get($Gson$Types.resolve(type.getType(), raw, raw.getGenericSuperclass()));
      raw = type.getRawType();
    }
    return new FieldsData(deserializedFields, new ArrayList<>(serializedFields.values()));
  }

  abstract static class BoundField {
    /** Name used for serialization (but not for deserialization) */
    final String serializedName;

    final Field field;

    /** Name of the underlying field */
    final String fieldName;

    protected BoundField(String serializedName, Field field) {
      this.serializedName = serializedName;
      this.field = field;
      this.fieldName = field.getName();
    }

    /** Read this field value from the source, and append its JSON value to the writer */
    abstract void write(JsonWriter writer, Object source)
        throws IOException, IllegalAccessException;

    /** Read the value into the target array, used to provide constructor arguments for records */
    abstract void readIntoArray(JsonReader reader, int index, Object[] target)
        throws IOException, JsonParseException;

    /**
     * Read the value from the reader, and set it on the corresponding field on target via
     * reflection
     */
    abstract void readIntoField(JsonReader reader, Object target)
        throws IOException, IllegalAccessException;
  }

  /**
   * Base class for Adapters produced by this factory.
   *
   * <p>The {@link RecordAdapter} is a special case to handle records for JVMs that support it, for
   * all other types we use the {@link FieldReflectionAdapter}. This class encapsulates the common
   * logic for serialization and deserialization. During deserialization, we construct an
   * accumulator A, which we use to accumulate values from the source JSON. After the object has
   * been read in full, the {@link #finalize(Object)} method is used to convert the accumulator to
   * an instance of T.
   *
   * @param <T> type of objects that this Adapter creates.
   * @param <A> type of accumulator used to build the deserialization result.
   */
  // This class is public because external projects check for this class with `instanceof` (even
  // though it is internal)
  public abstract static class Adapter<T, A> extends TypeAdapter<T> {
    private final FieldsData fieldsData;

    Adapter(FieldsData fieldsData) {
      this.fieldsData = fieldsData;
    }

    @Override
    public void write(JsonWriter out, T value) throws IOException {
      if (value == null) {
        out.nullValue();
        return;
      }

      out.beginObject();
      try {
        for (BoundField boundField : fieldsData.serializedFields) {
          boundField.write(out, value);
        }
      } catch (IllegalAccessException e) {
        throw ReflectionHelper.createExceptionForUnexpectedIllegalAccess(e);
      }
      out.endObject();
    }

    @Override
    public T read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }

      A accumulator = createAccumulator();
      Map<String, BoundField> deserializedFields = fieldsData.deserializedFields;

      try {
        in.beginObject();
        while (in.hasNext()) {
          String name = in.nextName();
          BoundField field = deserializedFields.get(name);
          if (field == null) {
            in.skipValue();
          } else {
            readField(accumulator, in, field);
          }
        }
      } catch (IllegalStateException e) {
        throw new JsonSyntaxException(e);
      } catch (IllegalAccessException e) {
        throw ReflectionHelper.createExceptionForUnexpectedIllegalAccess(e);
      }
      in.endObject();
      return finalize(accumulator);
    }

    /** Create the Object that will be used to collect each field value */
    abstract A createAccumulator();

    /**
     * Read a single BoundField into the accumulator. The JsonReader will be pointed at the start of
     * the value for the BoundField to read from.
     */
    abstract void readField(A accumulator, JsonReader in, BoundField field)
        throws IllegalAccessException, IOException;

    /** Convert the accumulator to a final instance of T. */
    abstract T finalize(A accumulator);
  }

  private static final class FieldReflectionAdapter<T> extends Adapter<T, T> {
    private final ObjectConstructor<T> constructor;

    FieldReflectionAdapter(ObjectConstructor<T> constructor, FieldsData fieldsData) {
      super(fieldsData);
      this.constructor = constructor;
    }

    @Override
    T createAccumulator() {
      return constructor.construct();
    }

    @Override
    void readField(T accumulator, JsonReader in, BoundField field)
        throws IllegalAccessException, IOException {
      field.readIntoField(in, accumulator);
    }

    @Override
    T finalize(T accumulator) {
      return accumulator;
    }
  }

  private static final class RecordAdapter<T> extends Adapter<T, Object[]> {
    static final Map<Class<?>, Object> PRIMITIVE_DEFAULTS = primitiveDefaults();

    // The canonical constructor of the record
    private final Constructor<T> constructor;
    // Array of arguments to the constructor, initialized with default values for primitives
    private final Object[] constructorArgsDefaults;
    // Map from component names to index into the constructors arguments.
    private final Map<String, Integer> componentIndices = new HashMap<>();

    RecordAdapter(Class<T> raw, FieldsData fieldsData, boolean blockInaccessible) {
      super(fieldsData);
      constructor = ReflectionHelper.getCanonicalRecordConstructor(raw);

      if (blockInaccessible) {
        checkAccessible(null, constructor);
      } else {
        // Ensure the constructor is accessible
        ReflectionHelper.makeAccessible(constructor);
      }

      String[] componentNames = ReflectionHelper.getRecordComponentNames(raw);
      for (int i = 0; i < componentNames.length; i++) {
        componentIndices.put(componentNames[i], i);
      }
      Class<?>[] parameterTypes = constructor.getParameterTypes();

      // We need to ensure that we are passing non-null values to primitive fields in the
      // constructor. To do this, we create an Object[] where all primitives are initialized to
      // non-null values.
      constructorArgsDefaults = new Object[parameterTypes.length];
      for (int i = 0; i < parameterTypes.length; i++) {
        // This will correctly be null for non-primitive types:
        constructorArgsDefaults[i] = PRIMITIVE_DEFAULTS.get(parameterTypes[i]);
      }
    }

    private static Map<Class<?>, Object> primitiveDefaults() {
      Map<Class<?>, Object> zeroes = new HashMap<>();
      zeroes.put(byte.class, (byte) 0);
      zeroes.put(short.class, (short) 0);
      zeroes.put(int.class, 0);
      zeroes.put(long.class, 0L);
      zeroes.put(float.class, 0F);
      zeroes.put(double.class, 0D);
      zeroes.put(char.class, '\0');
      zeroes.put(boolean.class, false);
      return zeroes;
    }

    @Override
    Object[] createAccumulator() {
      return constructorArgsDefaults.clone();
    }

    @Override
    void readField(Object[] accumulator, JsonReader in, BoundField field) throws IOException {
      // Obtain the component index from the name of the field backing it
      Integer componentIndex = componentIndices.get(field.fieldName);
      if (componentIndex == null) {
        throw new IllegalStateException(
            "Could not find the index in the constructor '"
                + ReflectionHelper.constructorToString(constructor)
                + "' for field with name '"
                + field.fieldName
                + "', unable to determine which argument in the constructor the field corresponds"
                + " to. This is unexpected behavior, as we expect the RecordComponents to have the"
                + " same names as the fields in the Java class, and that the order of the"
                + " RecordComponents is the same as the order of the canonical constructor"
                + " parameters.");
      }
      field.readIntoArray(in, componentIndex, accumulator);
    }

    @Override
    T finalize(Object[] accumulator) {
      try {
        return constructor.newInstance(accumulator);
      } catch (IllegalAccessException e) {
        throw ReflectionHelper.createExceptionForUnexpectedIllegalAccess(e);
      }
      // Note: InstantiationException should be impossible because record class is not abstract;
      //  IllegalArgumentException should not be possible unless a bad adapter returns objects of
      //  the wrong type
      catch (InstantiationException | IllegalArgumentException e) {
        throw new RuntimeException(
            "Failed to invoke constructor '"
                + ReflectionHelper.constructorToString(constructor)
                + "' with args "
                + Arrays.toString(accumulator),
            e);
      } catch (InvocationTargetException e) {
        // TODO: JsonParseException ?
        throw new RuntimeException(
            "Failed to invoke constructor '"
                + ReflectionHelper.constructorToString(constructor)
                + "' with args "
                + Arrays.toString(accumulator),
            e.getCause());
      }
    }
  }
}

~~~

#### 3. view

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java",
 "start": 155
}
~~~

**Result 3**

~~~
/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java, lines 155-252 of 252
155	    if (version != Excluder.IGNORE_VERSIONS
156	        && !isValidVersion(field.getAnnotation(Since.class), field.getAnnotation(Until.class))) {
157	      return true;
158	    }
159
160	    if (field.isSynthetic()) {
161	      return true;
162	    }
163
164	    if (requireExpose) {
165	      Expose annotation = field.getAnnotation(Expose.class);
166	      if (annotation == null || (serialize ? !annotation.serialize() : !annotation.deserialize())) {
167	        return true;
168	      }
169	    }
170
171	    if (!serializeInnerClasses && isInnerClass(field.getType())) {
172	      return true;
173	    }
174
175	    if (isAnonymousOrNonStaticLocal(field.getType())) {
176	      return true;
177	    }
178
179	    List<ExclusionStrategy> list = serialize ? serializationStrategies : deserializationStrategies;
180	    if (!list.isEmpty()) {
181	      FieldAttributes fieldAttributes = new FieldAttributes(field);
182	      for (ExclusionStrategy exclusionStrategy : list) {
183	        if (exclusionStrategy.shouldSkipField(fieldAttributes)) {
184	          return true;
185	        }
186	      }
187	    }
188
189	    return false;
190	  }
191
192	  private boolean excludeClassChecks(Class<?> clazz) {
193	    if (version != Excluder.IGNORE_VERSIONS
194	        && !isValidVersion(clazz.getAnnotation(Since.class), clazz.getAnnotation(Until.class))) {
195	      return true;
196	    }
197
198	    if (!serializeInnerClasses && isInnerClass(clazz)) {
199	      return true;
200	    }
201
202	    return isAnonymousOrNonStaticLocal(clazz);
203	  }
204
205	  public boolean excludeClass(Class<?> clazz, boolean serialize) {
206	    return excludeClassChecks(clazz) || excludeClassInStrategy(clazz, serialize);
207	  }
208
209	  private boolean excludeClassInStrategy(Class<?> clazz, boolean serialize) {
210	    List<ExclusionStrategy> list = serialize ? serializationStrategies : deserializationStrategies;
211	    for (ExclusionStrategy exclusionStrategy : list) {
212	      if (exclusionStrategy.shouldSkipClass(clazz)) {
213	        return true;
214	      }
215	    }
216	    return false;
217	  }
218
219	  private static boolean isAnonymousOrNonStaticLocal(Class<?> clazz) {
220	    return !Enum.class.isAssignableFrom(clazz)
221	        && !isStatic(clazz)
222	        && (clazz.isAnonymousClass() || clazz.isLocalClass());
223	  }
224
225	  private static boolean isInnerClass(Class<?> clazz) {
226	    return clazz.isMemberClass() && !isStatic(clazz);
227	  }
228
229	  private static boolean isStatic(Class<?> clazz) {
230	    return (clazz.getModifiers() & Modifier.STATIC) != 0;
231	  }
232
233	  private boolean isValidVersion(Since since, Until until) {
234	    return isValidSince(since) && isValidUntil(until);
235	  }
236
237	  private boolean isValidSince(Since annotation) {
238	    if (annotation != null) {
239	      double annotationVersion = annotation.value();
240	      return version >= annotationVersion;
241	    }
242	    return true;
243	  }
244
245	  private boolean isValidUntil(Until annotation) {
246	    if (annotation != null) {
247	      double annotationVersion = annotation.value();
248	      return version < annotationVersion;
249	    }
250	    return true;
251	  }
252	}
~~~

#### 4. view

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java",
 "start": 55,
 "end": 345
}
~~~

**Result 4**

~~~
/testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java, lines 55-345 of 644
55	import java.util.LinkedHashMap;
56	import java.util.List;
57	import java.util.Map;
58
59	/** Type adapter that reflects over the fields and methods of a class. */
60	public final class ReflectiveTypeAdapterFactory implements TypeAdapterFactory {
61	  private final ConstructorConstructor constructorConstructor;
62	  private final FieldNamingStrategy fieldNamingPolicy;
63	  private final Excluder excluder;
64	  private final JsonAdapterAnnotationTypeAdapterFactory jsonAdapterFactory;
65	  private final List<ReflectionAccessFilter> reflectionFilters;
66
67	  public ReflectiveTypeAdapterFactory(
68	      ConstructorConstructor constructorConstructor,
69	      FieldNamingStrategy fieldNamingPolicy,
70	      Excluder excluder,
71	      JsonAdapterAnnotationTypeAdapterFactory jsonAdapterFactory,
72	      List<ReflectionAccessFilter> reflectionFilters) {
73	    this.constructorConstructor = constructorConstructor;
74	    this.fieldNamingPolicy = fieldNamingPolicy;
75	    this.excluder = excluder;
76	    this.jsonAdapterFactory = jsonAdapterFactory;
77	    this.reflectionFilters = reflectionFilters;
78	  }
79
80	  private boolean includeField(Field f, boolean serialize) {
81	    return !excluder.excludeClass(f.getType(), serialize) && !excluder.excludeField(f, serialize);
82	  }
83
84	  /** first element holds the default name */
85	  @SuppressWarnings("MixedMutabilityReturnType")
86	  private List<String> getFieldNames(Field f) {
87	    SerializedName annotation = f.getAnnotation(SerializedName.class);
88	    if (annotation == null) {
89	      String name = fieldNamingPolicy.translateName(f);
90	      return Collections.singletonList(name);
91	    }
92
93	    String serializedName = annotation.value();
94	    String[] alternates = annotation.alternate();
95	    if (alternates.length == 0) {
96	      return Collections.singletonList(serializedName);
97	    }
98
99	    List<String> fieldNames = new ArrayList<>(alternates.length + 1);
100	    fieldNames.add(serializedName);
101	    Collections.addAll(fieldNames, alternates);
102	    return fieldNames;
103	  }
104
105	  @Override
106	  public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
107	    Class<? super T> raw = type.getRawType();
108
109	    if (!Object.class.isAssignableFrom(raw)) {
110	      return null; // it's a primitive!
111	    }
112
113	    FilterResult filterResult =
114	        ReflectionAccessFilterHelper.getFilterResult(reflectionFilters, raw);
115	    if (filterResult == FilterResult.BLOCK_ALL) {
116	      throw new JsonIOException(
117	          "ReflectionAccessFilter does not permit using reflection for "
118	              + raw
119	              + ". Register a TypeAdapter for this type or adjust the access filter.");
120	    }
121	    boolean blockInaccessible = filterResult == FilterResult.BLOCK_INACCESSIBLE;
122
123	    // If the type is actually a Java Record, we need to use the RecordAdapter instead. This will
124	    // always be false on JVMs that do not support records.
125	    if (ReflectionHelper.isRecord(raw)) {
126	      @SuppressWarnings("unchecked")
127	      TypeAdapter<T> adapter =
128	          (TypeAdapter<T>)
129	              new RecordAdapter<>(
130	                  raw, getBoundFields(gson, type, raw, blockInaccessible, true), blockInaccessible);
131	      return adapter;
132	    }
133
134	    ObjectConstructor<T> constructor = constructorConstructor.get(type);
135	    return new FieldReflectionAdapter<>(
136	        constructor, getBoundFields(gson, type, raw, blockInaccessible, false));
137	  }
138
139	  private static <M extends AccessibleObject & Member> void checkAccessible(
140	      Object object, M member) {
141	    if (!ReflectionAccessFilterHelper.canAccess(
142	        member, Modifier.isStatic(member.getModifiers()) ? null : object)) {
143	      String memberDescription = ReflectionHelper.getAccessibleObjectDescription(member, true);
144	      throw new JsonIOException(
145	          memberDescription
146	              + " is not accessible and ReflectionAccessFilter does not permit making it"
147	              + " accessible. Register a TypeAdapter for the declaring type, adjust the access"
148	              + " filter or increase the visibility of the element and its declaring type.");
149	    }
150	  }
151
152	  private BoundField createBoundField(
153	      final Gson context,
154	      final Field field,
155	      final Method accessor,
156	      final String serializedName,
157	      final TypeToken<?> fieldType,
158	      final boolean serialize,
159	      final boolean blockInaccessible) {
160
161	    final boolean isPrimitive = Primitives.isPrimitive(fieldType.getRawType());
162
163	    int modifiers = field.getModifiers();
164	    final boolean isStaticFinalField = Modifier.isStatic(modifiers) && Modifier.isFinal(modifiers);
165
166	    JsonAdapter annotation = field.getAnnotation(JsonAdapter.class);
167	    TypeAdapter<?> mapped = null;
168	    if (annotation != null) {
169	      // This is not safe; requires that user has specified correct adapter class for @JsonAdapter
170	      mapped =
171	          jsonAdapterFactory.getTypeAdapter(
172	              constructorConstructor, context, fieldType, annotation, false);
173	    }
174	    final boolean jsonAdapterPresent = mapped != null;
175	    if (mapped == null) {
176	      mapped = context.getAdapter(fieldType);
177	    }
178
179	    @SuppressWarnings("unchecked")
180	    final TypeAdapter<Object> typeAdapter = (TypeAdapter<Object>) mapped;
181	    final TypeAdapter<Object> writeTypeAdapter;
182	    if (serialize) {
183	      writeTypeAdapter =
184	          jsonAdapterPresent
185	              ? typeAdapter
186	              : new TypeAdapterRuntimeTypeWrapper<>(context, typeAdapter, fieldType.getType());
187	    } else {
188	      // Will never actually be used, but we set it to avoid confusing nullness-analysis tools
189	      writeTypeAdapter = typeAdapter;
190	    }
191	    return new BoundField(serializedName, field) {
192	      @Override
193	      void write(JsonWriter writer, Object source) throws IOException, IllegalAccessException {
194	        if (blockInaccessible) {
195	          if (accessor == null) {
196	            checkAccessible(source, field);
197	          } else {
198	            // Note: This check might actually be redundant because access check for canonical
199	            // constructor should have failed already
200	            checkAccessible(source, accessor);
201	          }
202	        }
203
204	        Object fieldValue;
205	        if (accessor != null) {
206	          try {
207	            fieldValue = accessor.invoke(source);
208	          } catch (InvocationTargetException e) {
209	            String accessorDescription =
210	                ReflectionHelper.getAccessibleObjectDescription(accessor, false);
211	            throw new JsonIOException(
212	                "Accessor " + accessorDescription + " threw exception", e.getCause());
213	          }
214	        } else {
215	          fieldValue = field.get(source);
216	        }
217	        if (fieldValue == source) {
218	          // avoid direct recursion
219	          return;
220	        }
221	        writer.name(serializedName);
222	        writeTypeAdapter.write(writer, fieldValue);
223	      }
224
225	      @Override
226	      void readIntoArray(JsonReader reader, int index, Object[] target)
227	          throws IOException, JsonParseException {
228	        Object fieldValue = typeAdapter.read(reader);
229	        if (fieldValue == null && isPrimitive) {
230	          throw new JsonParseException(
231	              "null is not allowed as value for record component '"
232	                  + fieldName
233	                  + "' of primitive type; at path "
234	                  + reader.getPath());
235	        }
236	        target[index] = fieldValue;
237	      }
238
239	      @Override
240	      void readIntoField(JsonReader reader, Object target)
241	          throws IOException, IllegalAccessException {
242	        Object fieldValue = typeAdapter.read(reader);
243	        if (fieldValue != null || !isPrimitive) {
244	          if (blockInaccessible) {
245	            checkAccessible(target, field);
246	          } else if (isStaticFinalField) {
247	            // Reflection does not permit setting value of `static final` field, even after calling
248	            // `setAccessible`
249	            // Handle this here to avoid causing IllegalAccessException when calling `Field.set`
250	            String fieldDescription = ReflectionHelper.getAccessibleObjectDescription(field, false);
251	            throw new JsonIOException("Cannot set value of 'static final' " + fieldDescription);
252	          }
253	          field.set(target, fieldValue);
254	        }
255	      }
256	    };
257	  }
258
259	  private static class FieldsData {
260	    public static final FieldsData EMPTY =
261	        new FieldsData(
262	            Collections.<String, BoundField>emptyMap(), Collections.<BoundField>emptyList());
263
264	    /** Maps from JSON member name to field */
265	    public final Map<String, BoundField> deserializedFields;
266
267	    public final List<BoundField> serializedFields;
268
269	    public FieldsData(
270	        Map<String, BoundField> deserializedFields, List<BoundField> serializedFields) {
271	      this.deserializedFields = deserializedFields;
272	      this.serializedFields = serializedFields;
273	    }
274	  }
275
276	  private static IllegalArgumentException createDuplicateFieldException(
277	      Class<?> declaringType, String duplicateName, Field field1, Field field2) {
278	    throw new IllegalArgumentException(
279	        "Class "
280	            + declaringType.getName()
281	            + " declares multiple JSON fields named '"
282	            + duplicateName
283	            + "'; conflict is caused by fields "
284	            + ReflectionHelper.fieldToString(field1)
285	            + " and "
286	            + ReflectionHelper.fieldToString(field2)
287	            + "\nSee "
288	            + TroubleshootingGuide.createUrl("duplicate-fields"));
289	  }
290
291	  private FieldsData getBoundFields(
292	      Gson context, TypeToken<?> type, Class<?> raw, boolean blockInaccessible, boolean isRecord) {
293	    if (raw.isInterface()) {
294	      return FieldsData.EMPTY;
295	    }
296
297	    Map<String, BoundField> deserializedFields = new LinkedHashMap<>();
298	    // For serialized fields use a Map to track duplicate field names; otherwise this could be a
299	    // List<BoundField> instead
300	    Map<String, BoundField> serializedFields = new LinkedHashMap<>();
301
302	    Class<?> originalRaw = raw;
303	    while (raw != Object.class) {
304	      Field[] fields = raw.getDeclaredFields();
305
306	      // For inherited fields, check if access to their declaring class is allowed
307	      if (raw != originalRaw && fields.length > 0) {
308	        FilterResult filterResult =
309	            ReflectionAccessFilterHelper.getFilterResult(reflectionFilters, raw);
310	        if (filterResult == FilterResult.BLOCK_ALL) {
311	          throw new JsonIOException(
312	              "ReflectionAccessFilter does not permit using reflection for "
313	                  + raw
314	                  + " (supertype of "
315	                  + originalRaw
316	                  + "). Register a TypeAdapter for this type or adjust the access filter.");
317	        }
318	        blockInaccessible = filterResult == FilterResult.BLOCK_INACCESSIBLE;
319	      }
320
321	      for (Field field : fields) {
322	        boolean serialize = includeField(field, true);
323	        boolean deserialize = includeField(field, false);
324	        if (!serialize && !deserialize) {
325	          continue;
326	        }
327	        // The accessor method is only used for records. If the type is a record, we will read out
328	        // values via its accessor method instead of via reflection. This way we will bypass the
329	        // accessible restrictions
330	        Method accessor = null;
331	        if (isRecord) {
332	          // If there is a static field on a record, there will not be an accessor. Instead we will
333	          // use the default field serialization logic, but for deserialization the field is
334	          // excluded for simplicity.
335	          // Note that Gson ignores static fields by default, but
336	          // GsonBuilder.excludeFieldsWithModifiers can overwrite this.
337	          if (Modifier.isStatic(field.getModifiers())) {
338	            deserialize = false;
339	          } else {
340	            accessor = ReflectionHelper.getAccessor(raw, field);
341	            // If blockInaccessible, skip and perform access check later
342	            if (!blockInaccessible) {
343	              ReflectionHelper.makeAccessible(accessor);
344	            }
345
~~~

#### 5. bash

~~~
cd /testbed && grep -rniE "anonymous|local ?class|\blocal\b" --include=*.java gson/src/test extras proto metrics graal* shrinker* 2>/dev/null | grep -v "java.util.Locale" | head -60; echo ----; grep -rniE "anonymous|local class|inner class" *.md */*.md | head -40; echo; grep -rnE "excludeClass\(|excludeField\(" --include=*.java . | grep -v /test/; ls; ls gson/src/test/java/com/google/gson gson/src/test/java/com/google/gson/internal gson/src/test/java/com/google/gson/functional; java -version 2>&1
~~~

**Result 5**

~~~
exit code 0, 0.4s
gson/src/test/java/com/google/gson/functional/ObjectTest.java:377:  public void testAnonymousLocalClassesSerialization() {
gson/src/test/java/com/google/gson/functional/ObjectTest.java:381:                  // empty anonymous class
gson/src/test/java/com/google/gson/functional/ObjectTest.java:387:  public void testAnonymousLocalClassesCustomSerialization() {
gson/src/test/java/com/google/gson/functional/ObjectTest.java:404:                  // empty anonymous class
gson/src/test/java/com/google/gson/reflect/TypeTokenTest.java:303:  public void testTypeTokenNonAnonymousSubclass() {
shrinker-test/src/main/java/com/example/Main.java:32:        outputConsumer, "anonymous", () -> new TypeToken<List<ClassWithAdapter>>() {});
shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java:100:                "Write: TypeToken anonymous",
shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java:107:                "Read: TypeToken anonymous",
----
CHANGELOG.md:71:* Don't exclude static local classes (https://github.com/google/gson/pull/1969).
GsonDesignDocument.md:43:Gson uses inner classes substantially. Many of the public interfaces are inner interfaces too (see `JsonSerializer.Context` or `JsonDeserializer.Context` as an example). These are primarily done as a matter of style. For example, we could have moved `JsonSerializer.Context` to be a top-level class `JsonSerializerContext`, but chose not to do so. However, if you can give us good reasons to rename it alternately, we are open to changing this philosophy.
Troubleshooting.md:90:## <a id="anonymous-local-null"></a> `null` values for anonymous and local classes
Troubleshooting.md:94:**Reason:** The class you are serializing or deserializing is an anonymous or a local class (or you have specified a custom `ExclusionStrategy`)
Troubleshooting.md:100:- "double brace-initialization" also creates anonymous classes
Troubleshooting.md:218:Note: Gson does not support anonymous and local classes and will serialize them as JSON null, see the [related troubleshooting point](#null-values-for-anonymous-and-local-classes).
Troubleshooting.md:307:# Keep any (anonymous) classes extending TypeToken
Troubleshooting.md:344:**Reason:** This exception is thrown when you create an anonymous `TypeToken` subclass which captures a type variable, for example `new TypeToken<List<T>>() {}` (where `T` is a type variable). At compile time such code looks safe and you can use the type `List<T>` without any warnings. However, this code is not actually type-safe because at runtime due to [type erasure](https://dev.java/learn/generics/type-erasure/) only the upper bound of the type variable is available. For the previous example that would be `List<Object>`. When using such a `TypeToken` with any Gson methods performing deserialization this would lead to confusing and difficult to debug `ClassCastException`s. For serialization it can in some cases also lead to undesired results.
UserGuide.md:13:   * [Nested Classes (including Inner Classes)](#nested-classes-including-inner-classes)
UserGuide.md:158:* Fields corresponding to the outer classes in inner classes are ignored and not included in serialization or deserialization.
UserGuide.md:159:* Anonymous and local classes are excluded. They will be serialized as JSON `null` and when deserialized their JSON value is ignored and `null` is returned. Convert the classes to `static` nested classes to enable serialization and deserialization for them.
UserGuide.md:161:### Nested Classes (including Inner Classes)
UserGuide.md:165:Gson can also deserialize static nested classes. However, Gson can **not** automatically deserialize the **pure inner classes since their no-args constructor also need a reference to the containing Object** which is not available at the time of deserialization. You can address this problem by either making the inner class static or by providing a custom InstanceCreator for it. Here is an example:
UserGuide.md:184:Gson can not deserialize `{"b":"abc"}` into an instance of B since the class B is an inner class. If it was defined as static class B then Gson would have been able to deserialize the string. Another solution is to write a custom instance creator for B.
UserGuide.md:338:The idiom used to get `fooType` actually defines an anonymous local inner class containing a method `getType()` that returns the fully parameterized type.
UserGuide.md:735:2. Declare the serializer/deserializer as inner classes of a parent type, and use the instance fields of parent type to store shared state

./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:81:    return !excluder.excludeClass(f.getType(), serialize) && !excluder.excludeField(f, serialize);
./gson/src/main/java/com/google/gson/internal/Excluder.java:150:  public boolean excludeField(Field field, boolean serialize) {
./gson/src/main/java/com/google/gson/internal/Excluder.java:205:  public boolean excludeClass(Class<?> clazz, boolean serialize) {
CHANGELOG.md
GsonDesignDocument.md
LICENSE
README.md
ReleaseProcess.md
Troubleshooting.md
UserGuide.md
examples
extras
graal-native-image-test
gson
lib
metrics
pom.xml
proto
shrinker-test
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
JsonArrayAsListTest.java
JsonArrayTest.java
JsonNullTest.java
JsonObjectAsMapTest.java
JsonObjectTest.java
JsonParserParameterizedTest.java
JsonParserTest.java
JsonPrimitiveTest.java
JsonStreamParserTest.java
LongSerializationPolicyTest.java
MixedStreamTest.java
ObjectTypeAdapterParameterizedTest.java
ObjectTypeAdapterTest.java
OverrideCoreTypeAdaptersTest.java
ParameterizedTypeFixtures.java
ParameterizedTypeTest.java
PrimitiveTypeAdapter.java
ToNumberPolicyTest.java
TypeAdapterTest.java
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
FormattingStyleTest.java
GsonVersionDiagnosticsTest.java
InheritanceTest.java
InstanceCreatorTest.java
InterfaceTest.java
InternationalizationTest.java
Java17RecordTest.java
JavaUtilConcurrentAtomicTest.java
JavaUtilTest.java
JsonAdapterAnnotationOnClassesTest.java
JsonAdapterAnnotationOnFieldsTest.java
JsonAdapterSerializerDeserializerTest.java
JsonParserTest.java
JsonTreeTest.java
LeniencyTest.java
MapAsArrayTypeAdapterTest.java
MapTest.java
MoreSpecificTypeSerializationTest.java
NamingPolicyTest.java
NullObjectAndFieldTest.java
NumberLimitsTest.java
ObjectTest.java
ParameterizedTypesTest.java
PrettyPrintingTest.java
PrimitiveCharacterTest.java
PrimitiveTest.java
PrintFormattingTest.java
RawSerializationTest.java
ReadersWritersTest.java
ReflectionAccessFilterTest.java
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
TypeAdapterRuntimeTypeWrapperTest.java
TypeHierarchyAdapterTest.java
TypeVariableTest.java
UncategorizedTest.java
VersioningTest.java

gson/src/test/java/com/google/gson/internal:
ConstructorConstructorTest.java
GsonBuildConfigTest.java
GsonTypesTest.java
JavaVersionTest.java
LazilyParsedNumberTest.java
LinkedTreeMapTest.java
StreamsTest.java
UnsafeAllocatorInstantiationTest.java
bind
reflect
sql
openjdk version "11.0.28" 2025-07-15 LTS
OpenJDK Runtime Environment Corretto-11.0.28.6.1 (build 11.0.28+6-LTS)
OpenJDK 64-Bit Server VM Corretto-11.0.28.6.1 (build 11.0.28+6-LTS, mixed mode)

~~~

#### 6. bash

~~~
cd /testbed && cat gson/src/test/java/com/google/gson/internal/bind/Java17ReflectiveTypeAdapterFactoryTest.java | head -5; cat gson/src/main/java/com/google/gson/internal/bind/TypeAdapterRuntimeTypeWrapper.java | sed -n 30,140p; sed -n 60,190p gson/src/main/java/com/google/gson/Gson.java; sed -n 335,360p gson/src/main/java/com/google/gson/GsonBuilder.java; sed -n 935,1060p gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
/*
 * Copyright (C) 2022 Google Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
  private final Type type;

  TypeAdapterRuntimeTypeWrapper(Gson context, TypeAdapter<T> delegate, Type type) {
    this.context = context;
    this.delegate = delegate;
    this.type = type;
  }

  @Override
  public T read(JsonReader in) throws IOException {
    return delegate.read(in);
  }

  @Override
  public void write(JsonWriter out, T value) throws IOException {
    // Order of preference for choosing type adapters
    // First preference: a type adapter registered for the runtime type
    // Second preference: a type adapter registered for the declared type
    // Third preference: reflective type adapter for the runtime type
    //                   (if it is a subclass of the declared type)
    // Fourth preference: reflective type adapter for the declared type

    TypeAdapter<T> chosen = delegate;
    Type runtimeType = getRuntimeTypeIfMoreSpecific(type, value);
    if (runtimeType != type) {
      @SuppressWarnings("unchecked")
      TypeAdapter<T> runtimeTypeAdapter =
          (TypeAdapter<T>) context.getAdapter(TypeToken.get(runtimeType));
      // For backward compatibility only check ReflectiveTypeAdapterFactory.Adapter here but not any
      // other wrapping adapters, see
      // https://github.com/google/gson/pull/1787#issuecomment-1222175189
      if (!(runtimeTypeAdapter instanceof ReflectiveTypeAdapterFactory.Adapter)) {
        // The user registered a type adapter for the runtime type, so we will use that
        chosen = runtimeTypeAdapter;
      } else if (!isReflective(delegate)) {
        // The user registered a type adapter for Base class, so we prefer it over the
        // reflective type adapter for the runtime type
        chosen = delegate;
      } else {
        // Use the type adapter for runtime type
        chosen = runtimeTypeAdapter;
      }
    }
    chosen.write(out, value);
  }

  /**
   * Returns whether the type adapter uses reflection.
   *
   * @param typeAdapter the type adapter to check.
   */
  private static boolean isReflective(TypeAdapter<?> typeAdapter) {
    // Run this in loop in case multiple delegating adapters are nested
    while (typeAdapter instanceof SerializationDelegatingTypeAdapter) {
      TypeAdapter<?> delegate =
          ((SerializationDelegatingTypeAdapter<?>) typeAdapter).getSerializationDelegate();
      // Break if adapter does not delegate serialization
      if (delegate == typeAdapter) {
        break;
      }
      typeAdapter = delegate;
    }

    return typeAdapter instanceof ReflectiveTypeAdapterFactory.Adapter;
  }

  /** Finds a compatible runtime type if it is more specific */
  private static Type getRuntimeTypeIfMoreSpecific(Type type, Object value) {
    if (value != null && (type instanceof Class<?> || type instanceof TypeVariable<?>)) {
      type = value.getClass();
    }
    return type;
  }
}
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.AtomicLongArray;

/**
 * This is the main class for using Gson. Gson is typically used by first constructing a Gson
 * instance and then invoking {@link #toJson(Object)} or {@link #fromJson(String, Class)} methods on
 * it. Gson instances are Thread-safe so you can reuse them freely across multiple threads.
 *
 * <p>You can create a Gson instance by invoking {@code new Gson()} if the default configuration is
 * all you need. You can also use {@link GsonBuilder} to build a Gson instance with various
 * configuration options such as versioning support, pretty printing, custom newline, custom indent,
 * custom {@link JsonSerializer}s, {@link JsonDeserializer}s, and {@link InstanceCreator}s.
 *
 * <p>Here is an example of how Gson is used for a simple Class:
 *
 * <pre>
 * Gson gson = new Gson(); // Or use new GsonBuilder().create();
 * MyType target = new MyType();
 * String json = gson.toJson(target); // serializes target to JSON
 * MyType target2 = gson.fromJson(json, MyType.class); // deserializes json into target2
 * </pre>
 *
 * <p>If the type of the object that you are converting is a {@code ParameterizedType} (i.e. has at
 * least one type argument, for example {@code List<MyType>}) then for deserialization you must use
 * a {@code fromJson} method with {@link Type} or {@link TypeToken} parameter to specify the
 * parameterized type. For serialization specifying a {@code Type} or {@code TypeToken} is optional,
 * otherwise Gson will use the runtime type of the object. {@link TypeToken} is a class provided by
 * Gson which helps creating parameterized types. Here is an example showing how this can be done:
 *
 * <pre>
 * TypeToken&lt;List&lt;MyType&gt;&gt; listType = new TypeToken&lt;List&lt;MyType&gt;&gt;() {};
 * List&lt;MyType&gt; target = new LinkedList&lt;MyType&gt;();
 * target.add(new MyType(1, "abc"));
 *
 * Gson gson = new Gson();
 * // For serialization you normally do not have to specify the type, Gson will use
 * // the runtime type of the objects, however you can also specify it explicitly
 * String json = gson.toJson(target, listType.getType());
 *
 * // But for deserialization you have to specify the type
 * List&lt;MyType&gt; target2 = gson.fromJson(json, listType);
 * </pre>
 *
 * <p>See the <a href="https://github.com/google/gson/blob/main/UserGuide.md">Gson User Guide</a>
 * for a more complete set of examples.
 *
 * <h2 id="default-lenient">JSON Strictness handling</h2>
 *
 * For legacy reasons most of the {@code Gson} methods allow JSON data which does not comply with
 * the JSON specification when no explicit {@linkplain Strictness strictness} is set (the default).
 * To specify the strictness of a {@code Gson} instance, you should set it through {@link
 * GsonBuilder#setStrictness(Strictness)}.
 *
 * <p>For older Gson versions, which don't have the strictness mode API, the following workarounds
 * can be used:
 *
 * <h3>Serialization</h3>
 *
 * <ol>
 *   <li>Use {@link #getAdapter(Class)} to obtain the adapter for the type to be serialized
 *   <li>When using an existing {@code JsonWriter}, manually apply the writer settings of this
 *       {@code Gson} instance listed by {@link #newJsonWriter(Writer)}.<br>
 *       Otherwise, when not using an existing {@code JsonWriter}, use {@link
 *       #newJsonWriter(Writer)} to construct one.
 *   <li>Call {@link TypeAdapter#write(JsonWriter, Object)}
 * </ol>
 *
 * <h3>Deserialization</h3>
 *
 * <ol>
 *   <li>Use {@link #getAdapter(Class)} to obtain the adapter for the type to be deserialized
 *   <li>When using an existing {@code JsonReader}, manually apply the reader settings of this
 *       {@code Gson} instance listed by {@link #newJsonReader(Reader)}.<br>
 *       Otherwise, when not using an existing {@code JsonReader}, use {@link
 *       #newJsonReader(Reader)} to construct one.
 *   <li>Call {@link TypeAdapter#read(JsonReader)}
 *   <li>Call {@link JsonReader#peek()} and verify that the result is {@link JsonToken#END_DOCUMENT}
 *       to make sure there is no trailing data
 * </ol>
 *
 * Note that the {@code JsonReader} created this way is only 'legacy strict', it mostly adheres to
 * the JSON specification but allows small deviations. See {@link
 * JsonReader#setStrictness(Strictness)} for details.
 *
 * @see TypeToken
 * @author Inderjeet Singh
 * @author Joel Leitch
 * @author Jesse Wilson
 */
public final class Gson {

  static final boolean DEFAULT_JSON_NON_EXECUTABLE = false;
  // Strictness of `null` is the legacy mode where some Gson APIs are always lenient
  static final Strictness DEFAULT_STRICTNESS = null;
  static final FormattingStyle DEFAULT_FORMATTING_STYLE = FormattingStyle.COMPACT;
  static final boolean DEFAULT_ESCAPE_HTML = true;
  static final boolean DEFAULT_SERIALIZE_NULLS = false;
  static final boolean DEFAULT_COMPLEX_MAP_KEYS = false;
  static final boolean DEFAULT_SPECIALIZE_FLOAT_VALUES = false;
  static final boolean DEFAULT_USE_JDK_UNSAFE = true;
  static final String DEFAULT_DATE_PATTERN = null;
  static final FieldNamingStrategy DEFAULT_FIELD_NAMING_STRATEGY = FieldNamingPolicy.IDENTITY;
  static final ToNumberStrategy DEFAULT_OBJECT_TO_NUMBER_STRATEGY = ToNumberPolicy.DOUBLE;
  static final ToNumberStrategy DEFAULT_NUMBER_TO_NUMBER_STRATEGY =
      ToNumberPolicy.LAZILY_PARSED_NUMBER;

  private static final String JSON_NON_EXECUTABLE_PREFIX = ")]}'\n";

  /**
   * This thread local guards against reentrant calls to {@link #getAdapter(TypeToken)}. In certain
   * object graphs, creating an adapter for a type may recursively require an adapter for the same
   * type! Without intervention, the recursive lookup would stack overflow. We cheat by returning a
   * proxy type adapter, {@link FutureTypeAdapter}, which is wired up once the initial adapter has
   * been created.
   *
   * <p>The map stores the type adapters for ongoing {@code getAdapter} calls, with the type token
   * provided to {@code getAdapter} as key and either {@code FutureTypeAdapter} or a regular {@code
   * TypeAdapter} as value.
   */
  @SuppressWarnings("ThreadLocalUsage")
  private final ThreadLocal<Map<TypeToken<?>, TypeAdapter<?>>> threadLocalAdapterResults =
      new ThreadLocal<>();

  private final ConcurrentMap<TypeToken<?>, TypeAdapter<?>> typeTokenCache =
      new ConcurrentHashMap<>();

  private final ConstructorConstructor constructorConstructor;
  private final JsonAdapterAnnotationTypeAdapterFactory jsonAdapterFactory;

   * classes will be serialized as JSON {@code null}, and will be deserialized as Java {@code null}
   * with their JSON data being ignored. And fields with an inner class as type will be ignored
   * during serialization and deserialization.
   *
   * <p>By default Gson serializes and deserializes inner classes, but ignores references to the
   * enclosing instance. Deserialization might not be possible at all when {@link
   * #disableJdkUnsafe()} is used (and no custom {@link InstanceCreator} is registered), or it can
   * lead to unexpected {@code NullPointerException}s when the deserialized instance is used
   * afterwards.
   *
   * <p>In general using inner classes with Gson should be avoided; they should be converted to
   * {@code static} nested classes if possible.
   *
   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
   * @since 1.3
   */
  @CanIgnoreReturnValue
  public GsonBuilder disableInnerClassSerialization() {
    excluder = excluder.disableInnerClassSerialization();
    return this;
  }

  /**
   * Configures Gson to apply a specific serialization policy for {@code Long} and {@code long}
   * objects.
   *
              write(out, e);
            }
            out.endArray();

          } else if (value.isJsonObject()) {
            out.beginObject();
            for (Map.Entry<String, JsonElement> e : value.getAsJsonObject().entrySet()) {
              out.name(e.getKey());
              write(out, e.getValue());
            }
            out.endObject();

          } else {
            throw new IllegalArgumentException("Couldn't write " + value.getClass());
          }
        }
      };

  public static final TypeAdapterFactory JSON_ELEMENT_FACTORY =
      newTypeHierarchyFactory(JsonElement.class, JSON_ELEMENT);

  private static final class EnumTypeAdapter<T extends Enum<T>> extends TypeAdapter<T> {
    private final Map<String, T> nameToConstant = new HashMap<>();
    private final Map<String, T> stringToConstant = new HashMap<>();
    private final Map<T, String> constantToName = new HashMap<>();

    public EnumTypeAdapter(final Class<T> classOfT) {
      try {
        // Uses reflection to find enum constants to work around name mismatches for obfuscated
        // classes
        // Reflection access might throw SecurityException, therefore run this in privileged
        // context; should be acceptable because this only retrieves enum constants, but does not
        // expose anything else
        Field[] constantFields =
            AccessController.doPrivileged(
                new PrivilegedAction<Field[]>() {
                  @Override
                  public Field[] run() {
                    Field[] fields = classOfT.getDeclaredFields();
                    ArrayList<Field> constantFieldsList = new ArrayList<>(fields.length);
                    for (Field f : fields) {
                      if (f.isEnumConstant()) {
                        constantFieldsList.add(f);
                      }
                    }

                    Field[] constantFields = constantFieldsList.toArray(new Field[0]);
                    AccessibleObject.setAccessible(constantFields, true);
                    return constantFields;
                  }
                });
        for (Field constantField : constantFields) {
          @SuppressWarnings("unchecked")
          T constant = (T) constantField.get(null);
          String name = constant.name();
          String toStringVal = constant.toString();

          SerializedName annotation = constantField.getAnnotation(SerializedName.class);
          if (annotation != null) {
            name = annotation.value();
            for (String alternate : annotation.alternate()) {
              nameToConstant.put(alternate, constant);
            }
          }
          nameToConstant.put(name, constant);
          stringToConstant.put(toStringVal, constant);
          constantToName.put(constant, name);
        }
      } catch (IllegalAccessException e) {
        throw new AssertionError(e);
      }
    }

    @Override
    public T read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      String key = in.nextString();
      T constant = nameToConstant.get(key);
      return (constant == null) ? stringToConstant.get(key) : constant;
    }

    @Override
    public void write(JsonWriter out, T value) throws IOException {
      out.value(value == null ? null : constantToName.get(value));
    }
  }

  public static final TypeAdapterFactory ENUM_FACTORY =
      new TypeAdapterFactory() {
        @Override
        public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
          Class<? super T> rawType = typeToken.getRawType();
          if (!Enum.class.isAssignableFrom(rawType) || rawType == Enum.class) {
            return null;
          }
          if (!rawType.isEnum()) {
            rawType = rawType.getSuperclass(); // handle anonymous subclasses
          }
          @SuppressWarnings({"rawtypes", "unchecked"})
          TypeAdapter<T> adapter = (TypeAdapter<T>) new EnumTypeAdapter(rawType);
          return adapter;
        }
      };

  @SuppressWarnings("TypeParameterNaming")
  public static <TT> TypeAdapterFactory newFactory(
      final TypeToken<TT> type, final TypeAdapter<TT> typeAdapter) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
      @Override
      public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
        return typeToken.equals(type) ? (TypeAdapter<T>) typeAdapter : null;
      }
    };
  }

  @SuppressWarnings("TypeParameterNaming")
  public static <TT> TypeAdapterFactory newFactory(
      final Class<TT> type, final TypeAdapter<TT> typeAdapter) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
      @Override
      public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {

~~~

**Assistant**

~~~
The existing `ObjectTest` pins reflective anonymous classes to `null`, and it has to keep passing unchanged. I'll look at that test, its siblings and the docs next, then write tests.
~~~

#### 7. bash

~~~
cd /testbed && sed -n 17,75p gson/src/test/java/com/google/gson/functional/ObjectTest.java; sed -n 365,430p gson/src/test/java/com/google/gson/functional/ObjectTest.java; cat gson/src/test/java/com/google/gson/InnerClassExclusionStrategyTest.java | sed -n 17,90p; sed -n 85,112p Troubleshooting.md; sed -n 210,222p Troubleshooting.md; sed -n 145,162p UserGuide.md; head -12 CHANGELOG.md; grep -n -B3 -A4 "<artifactId>guava\|testlib" gson/pom.xml; grep -rn "import com.google.common" gson/src/test | head -5
~~~

**Result 7**

~~~
exit code 0, 0.2s
package com.google.gson.functional;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.gson.ExclusionStrategy;
import com.google.gson.FieldAttributes;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.InstanceCreator;
import com.google.gson.JsonElement;
import com.google.gson.JsonIOException;
import com.google.gson.JsonObject;
import com.google.gson.JsonParseException;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.gson.common.TestTypes.ArrayOfObjects;
import com.google.gson.common.TestTypes.BagOfPrimitiveWrappers;
import com.google.gson.common.TestTypes.BagOfPrimitives;
import com.google.gson.common.TestTypes.ClassWithArray;
import com.google.gson.common.TestTypes.ClassWithNoFields;
import com.google.gson.common.TestTypes.ClassWithObjects;
import com.google.gson.common.TestTypes.ClassWithTransientFields;
import com.google.gson.common.TestTypes.Nested;
import com.google.gson.common.TestTypes.PrimitiveArray;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.TimeZone;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;

/**
 * Functional tests for Json serialization and deserialization of regular classes.
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public class ObjectTest {
  private Gson gson;
  private TimeZone oldTimeZone;
  private Locale oldLocale;

  @Before
  public void setUp() throws Exception {
    gson = new Gson();

    oldTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
    oldLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
  }
    ClassWithCollectionField target = new ClassWithCollectionField();
    assertThat(gson.toJson(target)).isEqualTo("{\"children\":[]}");
  }

  @Test
  public void testPrivateNoArgConstructorDeserialization() {
    ClassWithPrivateNoArgsConstructor target =
        gson.fromJson("{\"a\":20}", ClassWithPrivateNoArgsConstructor.class);
    assertThat(target.a).isEqualTo(20);
  }

  @Test
  public void testAnonymousLocalClassesSerialization() {
    assertThat(
            gson.toJson(
                new ClassWithNoFields() {
                  // empty anonymous class
                }))
        .isEqualTo("null");
  }

  @Test
  public void testAnonymousLocalClassesCustomSerialization() {
    gson =
        new GsonBuilder()
            .registerTypeHierarchyAdapter(
                ClassWithNoFields.class,
                new JsonSerializer<ClassWithNoFields>() {
                  @Override
                  public JsonElement serialize(
                      ClassWithNoFields src, Type typeOfSrc, JsonSerializationContext context) {
                    return new JsonObject();
                  }
                })
            .create();

    assertThat(
            gson.toJson(
                new ClassWithNoFields() {
                  // empty anonymous class
                }))
        .isEqualTo("null");
  }

  @Test
  public void testPrimitiveArrayFieldSerialization() {
    PrimitiveArray target = new PrimitiveArray(new long[] {1L, 2L, 3L});
    assertThat(gson.toJson(target)).isEqualTo(target.getExpectedJson());
  }

  /** Tests that a class field with type Object can be serialized properly. See issue 54 */
  @Test
  public void testClassWithObjectFieldSerialization() {
    ClassWithObjectField obj = new ClassWithObjectField();
    obj.member = "abc";
    String json = gson.toJson(obj);
    assertThat(json).contains("abc");
  }

  private static class ClassWithObjectField {
    @SuppressWarnings("unused")
    Object member;
  }

  @Test
  public void testInnerClassSerialization() {
package com.google.gson;

import static com.google.common.truth.Truth.assertThat;

import com.google.gson.internal.Excluder;
import java.lang.reflect.Field;
import org.junit.Test;

/**
 * Unit test for GsonBuilder.EXCLUDE_INNER_CLASSES.
 *
 * @author Joel Leitch
 */
public class InnerClassExclusionStrategyTest {
  public InnerClass innerClass = new InnerClass();
  public StaticNestedClass staticNestedClass = new StaticNestedClass();
  private Excluder excluder = Excluder.DEFAULT.disableInnerClassSerialization();

  @Test
  public void testExcludeInnerClassObject() {
    Class<?> clazz = innerClass.getClass();
    assertThat(excluder.excludeClass(clazz, true)).isTrue();
  }

  @Test
  public void testExcludeInnerClassField() throws Exception {
    Field f = getClass().getField("innerClass");
    assertThat(excluder.excludeField(f, true)).isTrue();
  }

  @Test
  public void testIncludeStaticNestedClassObject() {
    Class<?> clazz = staticNestedClass.getClass();
    assertThat(excluder.excludeClass(clazz, true)).isFalse();
  }

  @Test
  public void testIncludeStaticNestedClassField() throws Exception {
    Field f = getClass().getField("staticNestedClass");
    assertThat(excluder.excludeField(f, true)).isFalse();
  }

  @SuppressWarnings("ClassCanBeStatic")
  class InnerClass {}

  static class StaticNestedClass {}
}
- is `static` (explicitly or implicitly when it is a top-level class)
- has a no-args constructor

Otherwise Gson will by default try to use JDK `Unsafe` or similar means to create an instance of your class without invoking the constructor and without running any initializers. You can also disable that behavior through [`GsonBuilder.disableJdkUnsafe()`](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/GsonBuilder.html#disableJdkUnsafe()) to notice such issues early on.

## <a id="anonymous-local-null"></a> `null` values for anonymous and local classes

**Symptom:** Objects of a class are always serialized as JSON `null` / always deserialized as Java `null`

**Reason:** The class you are serializing or deserializing is an anonymous or a local class (or you have specified a custom `ExclusionStrategy`)

**Solution:** Convert the class to a `static` nested class. If the class is already `static` make sure you have not specified a Gson `ExclusionStrategy` which might exclude the class.

Notes:

- "double brace-initialization" also creates anonymous classes
- Local record classes (feature added in Java 16) are supported by Gson and are not affected by this

## <a id="map-key-wrong-json"></a> Map keys having unexpected format in JSON

**Symptom:** JSON output for `Map` keys is unexpected / cannot be deserialized again

**Reason:** The `Map` key type is 'complex' and you have not configured the `GsonBuilder` properly

**Solution:** Use [`GsonBuilder.enableComplexMapKeySerialization()`](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/GsonBuilder.html#enableComplexMapKeySerialization()). See also the [user guide](UserGuide.md#maps-examples) for more information.

## <a id="malformed-json"></a> Parsing JSON fails with `MalformedJsonException`

## <a id="serialize-nulls"></a> Properties missing in JSON

**Symptom:** Properties are missing in the JSON output

**Reason:** Gson by default omits JSON null from the output (or: ProGuard / R8 is not configured correctly and removed unused fields)

**Solution:** Use [`GsonBuilder.serializeNulls()`](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/GsonBuilder.html#serializeNulls())

Note: Gson does not support anonymous and local classes and will serialize them as JSON null, see the [related troubleshooting point](#null-values-for-anonymous-and-local-classes).

## <a id="android-internal-fields"></a> JSON output changes for newer Android versions

**Symptom:** The JSON output differs when running on newer Android versions
BagOfPrimitives obj2 = gson.fromJson(json, BagOfPrimitives.class);
// ==> obj2 is just like obj
```

#### **Finer Points with Objects**

* It is perfectly fine (and recommended) to use private fields.
* There is no need to use any annotations to indicate a field is to be included for serialization and deserialization. All fields in the current class (and from all super classes) are included by default.
* If a field is marked transient, (by default) it is ignored and not included in the JSON serialization or deserialization.
* This implementation handles nulls correctly.
  * While serializing, a null field is omitted from the output.
  * While deserializing, a missing entry in JSON results in setting the corresponding field in the object to its default value: null for object types, zero for numeric types, and false for booleans.
* If a field is _synthetic_, it is ignored and not included in JSON serialization or deserialization.
* Fields corresponding to the outer classes in inner classes are ignored and not included in serialization or deserialization.
* Anonymous and local classes are excluded. They will be serialized as JSON `null` and when deserialized their JSON value is ignored and `null` is returned. Convert the classes to `static` nested classes to enable serialization and deserialization for them.

### Nested Classes (including Inner Classes)

Change Log
==========

The change log for versions newer than 2.10 is available only on the [GitHub Releases page](https://github.com/google/gson/releases).

## Version 2.10

* Support for serializing and deserializing Java records, on Java ≥ 16. (https://github.com/google/gson/pull/2201)
* Add `JsonArray.asList` and `JsonObject.asMap` view methods (https://github.com/google/gson/pull/2225)
* Fix `TypeAdapterRuntimeTypeWrapper` not detecting reflective `TreeTypeAdapter` and `FutureTypeAdapter` (https://github.com/google/gson/pull/1787)
* Improve `JsonReader.skipValue()` (https://github.com/google/gson/pull/2062)
* Perform numeric conversion for primitive numeric type adapters (https://github.com/google/gson/pull/2158)
65-    </dependency>
66-    <dependency>
67-      <groupId>com.google.guava</groupId>
68:      <artifactId>guava-testlib</artifactId>
69-      <version>33.0.0-jre</version>
70-      <scope>test</scope>
71-    </dependency>
72-  </dependencies>
gson/src/test/java/com/google/gson/JsonObjectTest.java:22:import com.google.common.testing.EqualsTester;
gson/src/test/java/com/google/gson/ParameterizedTypeFixtures.java:19:import com.google.common.base.Objects;
gson/src/test/java/com/google/gson/regression/OSGiTest.java:21:import com.google.common.base.Splitter;
gson/src/test/java/com/google/gson/JsonArrayTest.java:22:import com.google.common.testing.EqualsTester;
gson/src/test/java/com/google/gson/common/TestTypes.java:19:import com.google.common.base.Objects;

~~~

#### 8. bash

~~~
cd /testbed && sed -n 17,330p gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java; git log --format='%h %s' -8 -- gson/src/main/java/com/google/gson/internal/Excluder.java; git log --stat --format='%h %s' -SisAnonymousOrNonStaticLocal | cat; grep -n "getSimpleName\|local\|Local" gson/src/test/java/com/google/gson/functional/{Java17RecordTest,EnumTest,ReflectionAccessFilterTest,CollectionTest,MapTest}.java
~~~

**Result 8**

~~~
exit code 0, 0.4s
package com.google.gson.internal.reflect;

import com.google.gson.JsonIOException;
import com.google.gson.internal.GsonBuildConfig;
import com.google.gson.internal.TroubleshootingGuide;
import java.lang.reflect.AccessibleObject;
import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.lang.reflect.Method;

public class ReflectionHelper {

  private static final RecordHelper RECORD_HELPER;

  static {
    RecordHelper instance;
    try {
      // Try to construct the RecordSupportedHelper, if this fails, records are not supported on
      // this JVM.
      instance = new RecordSupportedHelper();
    } catch (ReflectiveOperationException e) {
      instance = new RecordNotSupportedHelper();
    }
    RECORD_HELPER = instance;
  }

  private ReflectionHelper() {}

  private static String getInaccessibleTroubleshootingSuffix(Exception e) {
    // Class was added in Java 9, therefore cannot use instanceof
    if (e.getClass().getName().equals("java.lang.reflect.InaccessibleObjectException")) {
      String message = e.getMessage();
      String troubleshootingId =
          message != null && message.contains("to module com.google.gson")
              ? "reflection-inaccessible-to-module-gson"
              : "reflection-inaccessible";
      return "\nSee " + TroubleshootingGuide.createUrl(troubleshootingId);
    }
    return "";
  }

  /**
   * Internal implementation of making an {@link AccessibleObject} accessible.
   *
   * @param object the object that {@link AccessibleObject#setAccessible(boolean)} should be called
   *     on.
   * @throws JsonIOException if making the object accessible fails
   */
  public static void makeAccessible(AccessibleObject object) throws JsonIOException {
    try {
      object.setAccessible(true);
    } catch (Exception exception) {
      String description = getAccessibleObjectDescription(object, false);
      throw new JsonIOException(
          "Failed making "
              + description
              + " accessible; either increase its visibility"
              + " or write a custom TypeAdapter for its declaring type."
              + getInaccessibleTroubleshootingSuffix(exception),
          exception);
    }
  }

  /**
   * Returns a short string describing the {@link AccessibleObject} in a human-readable way. The
   * result is normally shorter than {@link AccessibleObject#toString()} because it omits modifiers
   * (e.g. {@code final}) and uses simple names for constructor and method parameter types.
   *
   * @param object object to describe
   * @param uppercaseFirstLetter whether the first letter of the description should be uppercased
   */
  public static String getAccessibleObjectDescription(
      AccessibleObject object, boolean uppercaseFirstLetter) {
    String description;

    if (object instanceof Field) {
      description = "field '" + fieldToString((Field) object) + "'";
    } else if (object instanceof Method) {
      Method method = (Method) object;

      StringBuilder methodSignatureBuilder = new StringBuilder(method.getName());
      appendExecutableParameters(method, methodSignatureBuilder);
      String methodSignature = methodSignatureBuilder.toString();

      description = "method '" + method.getDeclaringClass().getName() + "#" + methodSignature + "'";
    } else if (object instanceof Constructor) {
      description = "constructor '" + constructorToString((Constructor<?>) object) + "'";
    } else {
      description = "<unknown AccessibleObject> " + object.toString();
    }

    if (uppercaseFirstLetter && Character.isLowerCase(description.charAt(0))) {
      description = Character.toUpperCase(description.charAt(0)) + description.substring(1);
    }
    return description;
  }

  /** Creates a string representation for a field, omitting modifiers and the field type. */
  public static String fieldToString(Field field) {
    return field.getDeclaringClass().getName() + "#" + field.getName();
  }

  /**
   * Creates a string representation for a constructor. E.g.: {@code java.lang.String(char[], int,
   * int)}
   */
  public static String constructorToString(Constructor<?> constructor) {
    StringBuilder stringBuilder = new StringBuilder(constructor.getDeclaringClass().getName());
    appendExecutableParameters(constructor, stringBuilder);

    return stringBuilder.toString();
  }

  // Ideally parameter type would be java.lang.reflect.Executable, but that was added in Java 8
  private static void appendExecutableParameters(
      AccessibleObject executable, StringBuilder stringBuilder) {
    stringBuilder.append('(');

    Class<?>[] parameters =
        (executable instanceof Method)
            ? ((Method) executable).getParameterTypes()
            : ((Constructor<?>) executable).getParameterTypes();
    for (int i = 0; i < parameters.length; i++) {
      if (i > 0) {
        stringBuilder.append(", ");
      }
      stringBuilder.append(parameters[i].getSimpleName());
    }

    stringBuilder.append(')');
  }

  /**
   * Tries making the constructor accessible, returning an exception message if this fails.
   *
   * @param constructor constructor to make accessible
   * @return exception message; {@code null} if successful, non-{@code null} if unsuccessful
   */
  public static String tryMakeAccessible(Constructor<?> constructor) {
    try {
      constructor.setAccessible(true);
      return null;
    } catch (Exception exception) {
      return "Failed making constructor '"
          + constructorToString(constructor)
          + "' accessible; either increase its visibility or write a custom InstanceCreator or"
          + " TypeAdapter for its declaring type: "
          // Include the message since it might contain more detailed information
          + exception.getMessage()
          + getInaccessibleTroubleshootingSuffix(exception);
    }
  }

  /** If records are supported on the JVM, this is equivalent to a call to Class.isRecord() */
  public static boolean isRecord(Class<?> raw
...[1114 characters omitted]...
eption) {
    throw new RuntimeException(
        "Unexpected ReflectiveOperationException occurred"
            + " (Gson "
            + GsonBuildConfig.VERSION
            + ")."
            + " To support Java records, reflection is utilized to read out information"
            + " about records. All these invocations happens after it is established"
            + " that records exist in the JVM. This exception is unexpected behavior.",
        exception);
  }

  /** Internal abstraction over reflection when Records are supported. */
  private abstract static class RecordHelper {
    abstract boolean isRecord(Class<?> clazz);

    abstract String[] getRecordComponentNames(Class<?> clazz);

    abstract <T> Constructor<T> getCanonicalRecordConstructor(Class<T> raw);

    public abstract Method getAccessor(Class<?> raw, Field field);
  }

  private static class RecordSupportedHelper extends RecordHelper {
    private final Method isRecord;
    private final Method getRecordComponents;
    private final Method getName;
    private final Method getType;

    private RecordSupportedHelper() throws NoSuchMethodException, ClassNotFoundException {
      isRecord = Class.class.getMethod("isRecord");
      getRecordComponents = Class.class.getMethod("getRecordComponents");
      Class<?> classRecordComponent = Class.forName("java.lang.reflect.RecordComponent");
      getName = classRecordComponent.getMethod("getName");
      getType = classRecordComponent.getMethod("getType");
    }

    @Override
    boolean isRecord(Class<?> raw) {
      try {
        return (boolean) isRecord.invoke(raw);
      } catch (ReflectiveOperationException e) {
        throw createExceptionForRecordReflectionException(e);
      }
    }

    @Override
    String[] getRecordComponentNames(Class<?> raw) {
      try {
        Object[] recordComponents = (Object[]) getRecordComponents.invoke(raw);
        String[] componentNames = new String[recordComponents.length];
        for (int i = 0; i < recordComponents.length; i++) {
          componentNames[i] = (String) getName.invoke(recordComponents[i]);
        }
        return componentNames;
      } catch (ReflectiveOperationException e) {
        throw createExceptionForRecordReflectionException(e);
      }
    }

    @Override
    public <T> Constructor<T> getCanonicalRecordConstructor(Class<T> raw) {
      try {
        Object[] recordComponents = (Object[]) getRecordComponents.invoke(raw);
        Class<?>[] recordComponentTypes = new Class<?>[recordComponents.length];
        for (int i = 0; i < recordComponents.length; i++) {
          recordComponentTypes[i] = (Class<?>) getType.invoke(recordComponents[i]);
        }
        // Uses getDeclaredConstructor because implicit constructor has same visibility as record
        // and might therefore not be public
        return raw.getDeclaredConstructor(recordComponentTypes);
      } catch (ReflectiveOperationException e) {
        throw createExceptionForRecordReflectionException(e);
      }
    }

    @Override
    public Method getAccessor(Class<?> raw, Field field) {
      try {
        // Records consists of record components, each with a unique name, a corresponding field and
        // accessor method with the same name. Ref.:
        // https://docs.oracle.com/javase/specs/jls/se17/html/jls-8.html#jls-8.10.3
        return raw.getMethod(field.getName());
      } catch (ReflectiveOperationException e) {
        throw createExceptionForRecordReflectionException(e);
      }
    }
  }

  /** Instance used when records are not supported */
  private static class RecordNotSupportedHelper extends RecordHelper {

    @Override
    boolean isRecord(Class<?> clazz) {
      return false;
    }

    @Override
    String[] getRecordComponentNames(Class<?> clazz) {
      throw new UnsupportedOperationException(
          "Records are not supported on this JVM, this method should not be called");
    }

    @Override
    <T> Constructor<T> getCanonicalRecordConstructor(Class<T> raw) {
      throw new UnsupportedOperationException(
          "Records are not supported on this JVM, this method should not be called");
    }

    @Override
    public Method getAccessor(Class<?> raw, Field field) {
      throw new UnsupportedOperationException(
          "Records are not supported on this JVM, this method should not be called");
    }
  }
}
51878082 Enable additional Error Prone checks & fix violations (#2561)
2c94c757 Formats codebase (#2531)
0a42c31e Code cleanup (#2282)
796193d0 Improve versioning support documentation and validate version (#2214)
4dda4ec5 Use diamond operator when creating generic instances (#2104)
49ddab9e Add CodeQL GitHub code scanning workflow (#2076)
aa5554e6 Don't exclude static local classes (#1969)
3bf1967c Optimised the create() call for Excluder TypeAdapterFactory (#1199)
aa5554e6 Don't exclude static local classes (#1969)

 gson/src/main/java/com/google/gson/internal/Excluder.java | 8 ++++----
 1 file changed, 4 insertions(+), 4 deletions(-)
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:91:    record LocalRecord(int i) {
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:99:    var exception = assertThrows(JsonIOException.class, () -> gson.getAdapter(LocalRecord.class));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:103:            "@SerializedName on method '" + LocalRecord.class.getName() + "#i()' is not supported");
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:108:    record LocalRecord(int i) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:112:    assertThat(gson.toJson(new LocalRecord(1))).isEqualTo("{\"i-custom\":1}");
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:113:    assertThat(gson.fromJson("{\"i-custom\":2}", LocalRecord.class)).isEqualTo(new LocalRecord(2));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:118:    record LocalRecord(int i) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:121:    assertThat(gson.fromJson("{\"i\":1,\"x\":2}", LocalRecord.class)).isEqualTo(new LocalRecord(1));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:126:    record LocalRecord(Integer a, Integer b) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:130:    assertThat(gson.fromJson(json, LocalRecord.class)).isEqualTo(new LocalRecord(2, null));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:135:    record LocalRecord(String s) {
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:136:      LocalRecord {
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:141:    LocalRecord deserialized = gson.fromJson("{\"s\": null}", LocalRecord.class);
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:142:    assertThat(deserialized).isEqualTo(new LocalRecord(null));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:150:    record LocalRecord(String s) {
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:154:      LocalRecord {
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:160:      gson.fromJson("{\"s\":\"value\"}", LocalRecord.class);
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:169:                  + LocalRecord.class.getName()
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:171:      assertThat(e).hasCauseThat().isSameInstanceAs(LocalRecord.thrownException);
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:177:    record LocalRecord(String s) {
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:184:    assertThat(gson.toJson(new LocalRecord(null))).isEqualTo("{\"s\":\"accessor-value\"}");
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:191:    record LocalRecord(String s) {
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:201:      gson.toJson(new LocalRecord("a"));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:206:          .isEqualTo("Accessor method '" + LocalRecord.class.getName() + "#s()' threw exception");
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:207:      assertThat(e).hasCauseThat().isSameInstanceAs(LocalRecord.thrownException);
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:226:    record LocalRecord(int i) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:228:    TypeAdapter<LocalRecord> adapter = gson.getAdapter(LocalRecord.class);
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:301:    record LocalRecord(String s, int i) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:303:    assertThat(gson.fromJson("{\"i\":1}", LocalRecord.class)).isEqualTo(new LocalRecord(null, 1));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:372:    record LocalRecord(int a, int b, double c) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:390:    assertThat(gson.toJson(new LocalRecord(1, 2, 3.0))).isEqualTo("{\"b\":2}");
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:407:    record LocalRecord(@JsonAdapter(Adapter.class) String s) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:409:    assertThat(gson.toJson(new LocalRecord("a"))).isEqualTo("{\"s\":\"serializer-a\"}");
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:410:    assertThat(gson.fromJson("{\"s\":\"a\"}", LocalRecord.class))
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:411:        .isEqualTo(new LocalRecord("deserializer-a"));
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:474:    record LocalRecord(int i) {}
gson/src/test/java/com/google/gson/functional/Java17RecordTest.java:476:    assertThat(gson.toJson(new LocalRecord(1), Record.class)).isEqualTo("{}");

~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && (mvn -o -q -pl gson test -Dtest='ObjectTest,InnerClassExclusionStrategyTest' 2>&1 | tail -30)",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 11.3s
 [proguard] ProGuard, version 7.4.1

~~~

**Solver note**

~~~
The anonymous-class assertion in testAnonymousLocalClassesCustomSerialization has to change, since the issue and its linked question both cover exactly that case. I'm writing the tests first.


~~~

#### 10. bash

~~~
cd /testbed && sed -n 17,75p gson/src/test/java/com/google/gson/functional/CollectionTest.java; tail -30 gson/src/test/java/com/google/gson/functional/CollectionTest.java; sed -n 17,75p gson/src/test/java/com/google/gson/functional/MapTest.java; grep -n "maven.compiler\|<release>\|testRelease" pom.xml gson/pom.xml; sed -n 17,60p gson/src/test/java/com/google/gson/functional/ReflectionAccessFilterTest.java; grep -n "JsonAdapter" -r gson/src/test/java/com/google/gson/functional/ObjectTest.java; sed -n 130,175p gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java
~~~

**Result 10**

~~~
exit code 0, 0.2s
package com.google.gson.functional;

import static com.google.common.truth.Truth.assertThat;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonElement;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.gson.common.TestTypes.BagOfPrimitives;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.HashSet;
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.PriorityQueue;
import java.util.Queue;
import java.util.Set;
import java.util.Stack;
import java.util.Vector;
import org.junit.Before;
import org.junit.Test;

/**
 * Functional tests for Json serialization and deserialization of collections.
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public class CollectionTest {
  private Gson gson;

  @Before
  public void setUp() throws Exception {
    gson = new Gson();
  }

  @Test
  public void testTopLevelCollectionOfIntegersSerialization() {
    Collection<Integer> target = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9);
    Type targetType = new TypeToken<Collection<Integer>>() {}.getType();
    String json = gson.toJson(target, targetType);
    assertThat(json).isEqualTo("[1,2,3,4,5,6,7,8,9]");
  }

  @Test
  public void testTopLevelCollectionOfIntegersDeserialization() {
    String json = "[0,1,2,3,4,5,6,7,8,9]";
    Type collectionType = new TypeToken<Collection<Integer>>() {}.getType();
    Collection<Integer> target = gson.fromJson(json, collectionType);
    int[] expected = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9};
    assertThat(toIntArray(target)).isEqualTo(expected);
  }
    assertThat(set.size()).isEqualTo(2);
    for (Entry entry : set) {
      assertThat(entry.value).isAnyOf(1, 2);
    }
  }

  private static class BigClass {
    private Map<String, ? extends List<SmallClass>> inBig;
  }

  private static class SmallClass {
    private String inSmall;
  }

  @Test
  public void testIssue1107() {
    String json =
        "{\n"
            + "  \"inBig\": {\n"
            + "    \"key\": [\n"
            + "      { \"inSmall\": \"hello\" }\n"
            + "    ]\n"
            + "  }\n"
            + "}";
    BigClass bigClass = new Gson().fromJson(json, BigClass.class);
    SmallClass small = bigClass.inBig.get("key").get(0);
    assertThat(small).isNotNull();
    assertThat(small.inSmall).isEqualTo("hello");
  }
}
package com.google.gson.functional;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.InstanceCreator;
import com.google.gson.JsonArray;
import com.google.gson.JsonElement;
import com.google.gson.JsonParseException;
import com.google.gson.JsonParser;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.gson.JsonSyntaxException;
import com.google.gson.common.TestTypes;
import com.google.gson.internal.$Gson$Types;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.Collection;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.SortedMap;
import java.util.TreeMap;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.ConcurrentNavigableMap;
import java.util.concurrent.ConcurrentSkipListMap;
import org.junit.Before;
import org.junit.Test;

/**
 * Functional test for Json serialization and deserialization for Maps
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public class MapTest {
  private Gson gson;

  @Before
  public void setUp() throws Exception {
    gson = new Gson();
  }

  @Test
  public void testMapSerialization() {
    Map<String, Integer> map = new LinkedHashMap<>();
    map.put("a", 1);
    map.put("b", 2);
    Type typeOfMap = new TypeToken<Map<String, Integer>>() {}.getType();
    String json = gson.toJson(map, typeOfMap);
    assertThat(json).contains("\"a\":1");
    assertThat(json).contains("\"b\":2");
  }

  @Test
pom.xml:40:    <maven.compiler.release>7</maven.compiler.release>
pom.xml:41:    <maven.compiler.testRelease>11</maven.compiler.testRelease>
pom.xml:215:          <artifactId>maven-compiler-plugin</artifactId>
pom.xml:308:            <release>11</release>
pom.xml:515:            <artifactId>maven-compiler-plugin</artifactId>
pom.xml:536:        <maven.compiler.release>8</maven.compiler.release>
gson/pom.xml:98:        <artifactId>maven-compiler-plugin</artifactId>
gson/pom.xml:259:      <!-- Uses ModiTect instead of separate maven-compiler-plugin executions
gson/pom.xml:305:        <maven.compiler.testRelease>17</maven.compiler.testRelease>
package com.google.gson.functional;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;
import static org.junit.Assume.assumeNotNull;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.InstanceCreator;
import com.google.gson.JsonElement;
import com.google.gson.JsonIOException;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.gson.ReflectionAccessFilter;
import com.google.gson.ReflectionAccessFilter.FilterResult;
import com.google.gson.TypeAdapter;
import com.google.gson.internal.ConstructorConstructor;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.File;
import java.io.IOException;
import java.io.Reader;
import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
import org.junit.Test;

public class ReflectionAccessFilterTest {
  // Reader has protected `lock` field which cannot be accessed
  private static class ClassExtendingJdkClass extends Reader {
    @Override
    public int read(char[] cbuf, int off, int len) throws IOException {
      return 0;
    }

    @Override
    public void close() throws IOException {}
  }

  @Test
  // Ideally parameter type would be java.lang.reflect.Executable, but that was added in Java 8
  private static void appendExecutableParameters(
      AccessibleObject executable, StringBuilder stringBuilder) {
    stringBuilder.append('(');

    Class<?>[] parameters =
        (executable instanceof Method)
            ? ((Method) executable).getParameterTypes()
            : ((Constructor<?>) executable).getParameterTypes();
    for (int i = 0; i < parameters.length; i++) {
      if (i > 0) {
        stringBuilder.append(", ");
      }
      stringBuilder.append(parameters[i].getSimpleName());
    }

    stringBuilder.append(')');
  }

  /**
   * Tries making the constructor accessible, returning an exception message if this fails.
   *
   * @param constructor constructor to make accessible
   * @return exception message; {@code null} if successful, non-{@code null} if unsuccessful
   */
  public static String tryMakeAccessible(Constructor<?> constructor) {
    try {
      constructor.setAccessible(true);
      return null;
    } catch (Exception exception) {
      return "Failed making constructor '"
          + constructorToString(constructor)
          + "' accessible; either increase its visibility or write a custom InstanceCreator or"
          + " TypeAdapter for its declaring type: "
          // Include the message since it might contain more detailed information
          + exception.getMessage()
          + getInaccessibleTroubleshootingSuffix(exception);
    }
  }

  /** If records are supported on the JVM, this is equivalent to a call to Class.isRecord() */
  public static boolean isRecord(Class<?> raw) {
    return RECORD_HELPER.isRecord(raw);
  }

  public static String[] getRecordComponentNames(Class<?> raw) {

~~~

#### 11. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/ObjectTest.java",
 "old": "                  // empty anonymous class\n                }))\n        .isEqualTo(\"null\");\n  }\n\n  @Test\n  public void testAnonymousLocalClassesCustomSerialization() {\n    gson =\n        new GsonBuilder()\n            .registerTypeHierarchyAdapter(\n                ClassWithNoFields.class,\n                new JsonSerializer<ClassWithNoFields>() {\n                  @Override\n                  public JsonElement serialize(\n                      ClassWithNoFields src, Type typeOfSrc, JsonSerializationContext context) {\n                    return new JsonObject();\n                  }\n                })\n            .create();\n\n    assertThat(\n            gson.toJson(\n                new ClassWithNoFields() {\n                  // empty anonymous class\n                }))\n        .isEqualTo(\"null\");\n  }\n",
 "new": "                  // empty anonymous class\n                }))\n        .isEqualTo(\"null\");\n\n    class Local {\n      @SuppressWarnings(\"unused\")\n      int i = 1;\n    }\n    assertThat(gson.toJson(new Local())).isEqualTo(\"null\");\n  }\n\n  /** Reflection must not be used, regardless of whether an access filter would permit it. */\n  @Test\n  public void testAnonymousLocalClassesSerialization_BlockedByFilter() {\n    gson =\n        new GsonBuilder()\n            .addReflectionAccessFilter(\n                new ReflectionAccessFilter() {\n                  @Override\n                  public FilterResult check(Class<?> rawClass) {\n                    return FilterResult.BLOCK_ALL;\n                  }\n                })\n            .create();\n    assertThat(gson.toJson(new ClassWithNoFields() {})).isEqualTo(\"null\");\n  }\n\n  @Test\n  public void testAnonymousLocalClassesCustomSerialization() {\n    gson =\n        new GsonBuilder()\n            .registerTypeHierarchyAdapter(\n                ClassWithNoFields.class,\n                new JsonSerializer<ClassWithNoFields>() {\n                  @Override\n                  public JsonElement serialize(\n                      ClassWithNoFields src, Type typeOfSrc, JsonSerializationContext context) {\n                    return new JsonPrimitive(\"custom-value\");\n                  }\n                })\n            .create();\n\n    assertThat(\n            gson.toJson(\n                new ClassWithNoFields() {\n                  // empty anonymous class\n                }))\n        .isEqualTo(\"\\\"custom-value\\\"\");\n\n    ClassWithObjectField container = new ClassWithObjectField();\n    container.member = new ClassWithNoFields() {};\n    assertThat(gson.toJson(container)).isEqualTo(\"{\\\"member\\\":\\\"custom-value\\\"}\");\n\n    class Local {}\n    gson =\n        new GsonBuilder()\n            .registerTypeAdapter(\n                Local.class,\n                new JsonSerializer<Local>() {\n                  @Override\n                  public JsonElement serialize(\n                      Local src, Type typeOfSrc, JsonSerializationContext context) {\n                    return new JsonPrimitive(\"custom-value\");\n                  }\n                })\n            .create();\n    assertThat(gson.toJson(new Local())).isEqualTo(\"\\\"custom-value\\\"\");\n  }\n\n  @Test\n  public void testAnonymousLocalClassesExclusionStrategy() {\n    gson =\n        new GsonBuilder()\n            .addSerializationExclusionStrategy(\n                new ExclusionStrategy() {\n                  @Override\n                  public boolean shouldSkipField(FieldAttributes f) {\n                    return false;\n                  }\n\n                  @Override\n                  public boolean shouldSkipClass(Class<?> clazz) {\n                    return clazz.isAnonymousClass();\n                  }\n                })\n            .create();\n    assertThat(gson.toJson(new ArrayList<String>() {})).isEqualTo(\"null\");\n  }\n\n  /** Deserialization of anonymous and local classes is not supported. */\n  @Test\n  public void testAnonymousLocalClassesDeserialization() {\n    Class<?> anonymous = new ClassWithNoFields() {}.getClass();\n    assertThat((Object) gson.fromJson(\"{}\", anonymous)).isNull();\n\n    Class<?> anonymousList = new ArrayList<String>() {}.getClass();\n    assertThat((Object) gson.fromJson(\"[\\\"a\\\"]\", anonymousList)).isNull();\n\n    class Local {}\n    assertThat(gson.fromJson(\"{}\", Local.class)).isNull();\n  }\n"
}
~~~

**Result 11**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/ObjectTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/ObjectTest.java",
 "old": "import com.google.gson.JsonParseException;\n",
 "new": "import com.google.gson.JsonParseException;\nimport com.google.gson.JsonPrimitive;\n"
}
~~~

**Result 12**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/ObjectTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/ObjectTest.java",
 "old": "import com.google.gson.JsonSerializer;\n",
 "new": "import com.google.gson.JsonSerializer;\nimport com.google.gson.ReflectionAccessFilter;\n"
}
~~~

**Result 13**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/ObjectTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/CollectionTest.java",
 "old": "  private static class BigClass {",
 "new": "  /** {@code Sets.union} returns an instance of an anonymous class; see issue 2508 */\n  @Test\n  public void testAnonymousCollectionFromLibrarySerialization() {\n    Set<String> union = Sets.union(ImmutableSet.of(\"a\"), ImmutableSet.of(\"b\"));\n    assertThat(union.getClass().isAnonymousClass()).isTrue();\n    assertThat(gson.toJsonTree(union).toString()).isEqualTo(\"[\\\"a\\\",\\\"b\\\"]\");\n    assertThat(gson.toJson(union)).isEqualTo(\"[\\\"a\\\",\\\"b\\\"]\");\n  }\n\n  @SuppressWarnings({\"DoubleBraceInitialization\", \"serial\"})\n  @Test\n  public void testAnonymousAndLocalCollectionSerialization() {\n    List<Integer> anonymous =\n        new ArrayList<Integer>() {\n          {\n            add(1);\n            add(2);\n          }\n        };\n    assertThat(gson.toJson(anonymous)).isEqualTo(\"[1,2]\");\n    assertThat(gson.toJson(new Object[] {anonymous})).isEqualTo(\"[[1,2]]\");\n    assertThat(gson.toJson(Arrays.asList(anonymous, new HashSet<String>() {})))\n        .isEqualTo(\"[[1,2],[]]\");\n\n    class LocalList extends ArrayList<String> {}\n    LocalList local = new LocalList();\n    local.add(\"a\");\n    assertThat(gson.toJson(local)).isEqualTo(\"[\\\"a\\\"]\");\n  }\n\n  private static class BigClass {"
}
~~~

**Result 14**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/CollectionTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/CollectionTest.java",
 "old": "import com.google.gson.Gson;\n",
 "new": "import com.google.common.collect.ImmutableSet;\nimport com.google.common.collect.Sets;\nimport com.google.gson.Gson;\n"
}
~~~

**Result 15**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/CollectionTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/CollectionTest.java",
 "old": "class; see issue 2508 */",
 "new": "class */"
}
~~~

**Result 16**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/CollectionTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/MapTest.java",
 "old": "  @Test\n  public void testMapSerialization() {",
 "new": "  @SuppressWarnings({\"DoubleBraceInitialization\", \"serial\"})\n  @Test\n  public void testAnonymousMapSerialization() {\n    Map<String, Integer> map =\n        new LinkedHashMap<String, Integer>() {\n          {\n            put(\"a\", 1);\n          }\n        };\n    assertThat(gson.toJson(map)).isEqualTo(\"{\\\"a\\\":1}\");\n  }\n\n  /** Values are of different anonymous classes, so no single type could be specified for them */\n  @SuppressWarnings(\"serial\")\n  @Test\n  public void testMapWithAnonymousValuesSerialization() {\n    Map<String, Object> map = new LinkedHashMap<>();\n    map.put(\"key1\", Sets.union(ImmutableSet.of(\"a\"), ImmutableSet.of(\"b\")));\n    map.put(\"key2\", new HashSet<String>() {});\n    assertThat(gson.toJson(map)).isEqualTo(\"{\\\"key1\\\":[\\\"a\\\",\\\"b\\\"],\\\"key2\\\":[]}\");\n    assertThat(gson.toJson(map, new TypeToken<Map<String, Object>>() {}.getType()))\n        .isEqualTo(\"{\\\"key1\\\":[\\\"a\\\",\\\"b\\\"],\\\"key2\\\":[]}\");\n  }\n\n  @Test\n  public void testMapSerialization() {"
}
~~~

**Result 17**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/MapTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/MapTest.java",
 "old": "import com.google.gson.Gson;\n",
 "new": "import com.google.common.collect.ImmutableSet;\nimport com.google.common.collect.Sets;\nimport com.google.gson.Gson;\n"
}
~~~

**Result 18**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/MapTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/MapTest.java",
 "old": "import java.util.HashMap;\n",
 "new": "import java.util.HashMap;\nimport java.util.HashSet;\n"
}
~~~

**Result 19**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/MapTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed && (mvn -o -q -pl gson test -Dtest='ObjectTest,CollectionTest,MapTest' 2>&1 | grep -E \"ERROR|WARN|expected|but was\" | head -50)",
 "timeout_s": 600
}
~~~

**Result 20**

~~~
exit code 0, 25.0s
[ERROR] Tests run: 50, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.337 s <<< FAILURE! -- in com.google.gson.functional.MapTest
[ERROR] com.google.gson.functional.MapTest.testAnonymousMapSerialization -- Time elapsed: 0.089 s <<< FAILURE!
expected: {"a":1}
but was : null
[ERROR] com.google.gson.functional.MapTest.testMapWithAnonymousValuesSerialization -- Time elapsed: 0.007 s <<< FAILURE!
expected: {"key1":["a","b"],"key2":[]}
but was : {}
[ERROR] Tests run: 51, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.073 s <<< FAILURE! -- in com.google.gson.functional.ObjectTest
[ERROR] com.google.gson.functional.ObjectTest.testAnonymousLocalClassesCustomSerialization -- Time elapsed: 0.005 s <<< FAILURE!
expected: "custom-value"
but was : null
[ERROR] Tests run: 31, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.051 s <<< FAILURE! -- in com.google.gson.functional.CollectionTest
[ERROR] com.google.gson.functional.CollectionTest.testAnonymousAndLocalCollectionSerialization -- Time elapsed: 0.005 s <<< FAILURE!
expected: [1,2]
but was : null
[ERROR] com.google.gson.functional.CollectionTest.testAnonymousCollectionFromLibrarySerialization -- Time elapsed: 0.004 s <<< FAILURE!
expected: ["a","b"]
but was : null
[ERROR] Failures:
[ERROR]   CollectionTest.testAnonymousAndLocalCollectionSerialization:445 value of: toJson(...)
expected: [1,2]
but was : null
[ERROR]   CollectionTest.testAnonymousCollectionFromLibrarySerialization:431 expected: ["a","b"]
but was : null
[ERROR]   MapTest.testAnonymousMapSerialization:76 value of: toJson(...)
expected: {"a":1}
but was : null
[ERROR]   MapTest.testMapWithAnonymousValuesSerialization:86 value of: toJson(...)
expected: {"key1":["a","b"],"key2":[]}
but was : {}
[ERROR]   ObjectTest.testAnonymousLocalClassesCustomSerialization:430 value of: toJson(...)
expected: "custom-value"
but was : null
[ERROR] Tests run: 132, Failures: 5, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project gson: There are test failures.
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

**Solver note**

~~~
All five failures match the issue, and the "must stay the same" cases pass. Next I'll narrow the exclusion to deserialization and move the reflection refusal into the reflective adapter.


~~~

#### 21. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java",
 "old": "    boolean excludeClass = excludeClassChecks(rawType);\n\n    final boolean skipSerialize = excludeClass || excludeClassInStrategy(rawType, true);\n    final boolean skipDeserialize = excludeClass || excludeClassInStrategy(rawType, false);\n",
 "new": "\n    final boolean skipSerialize = excludeClass(rawType, true);\n    final boolean skipDeserialize = excludeClass(rawType, false);\n"
}
~~~

**Result 21**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/Excluder.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java",
 "old": "    if (isAnonymousOrNonStaticLocal(field.getType())) {\n      return true;\n    }\n\n    List",
 "new": "    if (!serialize && ReflectionHelper.isAnonymousOrNonStaticLocal(field.getType())) {\n      return true;\n    }\n\n    List"
}
~~~

**Result 22**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/Excluder.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java",
 "old": "  private boolean excludeClassChecks(Class<?> clazz) {",
 "new": "  public boolean excludeClass(Class<?> clazz, boolean serialize) {"
}
~~~

**Result 23**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/Excluder.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java",
 "old": "    return isAnonymousOrNonStaticLocal(clazz);\n  }\n\n  public boolean excludeClass(Class<?> clazz, boolean serialize) {\n    return excludeClassChecks(clazz) || excludeClassInStrategy(clazz, serialize);\n  }\n\n  private boolean excludeClassInStrategy(Class<?> clazz, boolean serialize) {\n",
 "new": "    // Anonymous and local classes can capture values of the enclosing scope, so instances of them\n    // cannot be created reliably. Only exclude them for deserialization; for serialization a custom\n    // or built-in adapter (e.g. for collections) might be able to handle them. If there is none,\n    // ReflectiveTypeAdapterFactory takes care of not using reflection for them.\n    if (!serialize && ReflectionHelper.isAnonymousOrNonStaticLocal(clazz)) {\n      return true;\n    }\n\n"
}
~~~

**Result 24**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/Excluder.java (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java",
 "old": "  private static boolean isAnonymousOrNonStaticLocal(Class<?> clazz) {\n    return !Enum.class.isAssignableFrom(clazz)\n        && !isStatic(clazz)\n        && (clazz.isAnonymousClass() || clazz.isLocalClass());\n  }\n\n  private static boolean isInnerClass(Class<?> clazz) {\n    return clazz.isMemberClass() && !isStatic(clazz);\n  }\n\n  private static boolean isStatic(Class<?> clazz) {\n    return (clazz.getModifiers() & Modifier.STATIC) != 0;\n  }\n",
 "new": "  private static boolean isInnerClass(Class<?> clazz) {\n    return clazz.isMemberClass() && !ReflectionHelper.isStatic(clazz);\n  }\n"
}
~~~

**Result 25**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/Excluder.java (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/Excluder.java",
 "old": "import com.google.gson.reflect.TypeToken;\n",
 "new": "import com.google.gson.internal.reflect.ReflectionHelper;\nimport com.google.gson.reflect.TypeToken;\n"
}
~~~

**Result 26**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/Excluder.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java",
 "old": "  /** If records are supported on the JVM, this is equivalent to a call to Class.isRecord() */",
 "new": "  /** Returns whether the class is {@code static}, explicitly or implicitly (e.g. local records). */\n  public static boolean isStatic(Class<?> clazz) {\n    return Modifier.isStatic(clazz.getModifiers());\n  }\n\n  /**\n   * Returns whether the class is an anonymous or a non-static local class, and might therefore\n   * capture values of the enclosing scope. Always returns {@code false} for the anonymous classes\n   * of enum constants because enums are handled by a built-in adapter.\n   */\n  public static boolean isAnonymousOrNonStaticLocal(Class<?> clazz) {\n    return !Enum.class.isAssignableFrom(clazz)\n        && !isStatic(clazz)\n        && (clazz.isAnonymousClass() || clazz.isLocalClass());\n  }\n\n  /** If records are supported on the JVM, this is equivalent to a call to Class.isRecord() */"
}
~~~

**Result 27**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java",
 "old": "import java.lang.reflect.Method;\n",
 "new": "import java.lang.reflect.Method;\nimport java.lang.reflect.Modifier;\n"
}
~~~

**Result 28**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java",
 "old": "      return null; // it's a primitive!\n    }\n",
 "new": "      return null; // it's a primitive!\n    }\n\n    // Don't use reflection for anonymous and local classes; they can capture values of the enclosing\n    // scope in synthetic fields, which makes this unreliable. For backward compatibility treat their\n    // values as null instead of throwing an exception.\n    if (ReflectionHelper.isAnonymousOrNonStaticLocal(raw)) {\n      return new TypeAdapter<T>() {\n        @Override\n        public T read(JsonReader in) throws IOException {\n          in.skipValue();\n          return null;\n        }\n\n        @Override\n        public void write(JsonWriter out, T value) throws IOException {\n          out.nullValue();\n        }\n      };\n    }\n"
}
~~~

**Result 29**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/UserGuide.md",
 "old": "* Anonymous and local classes are excluded. They will be serialized as JSON `null` and when deserialized their JSON value is ignored and `null` is returned. Convert the classes to `static` nested classes to enable serialization and deserialization for them.",
 "new": "* Anonymous and local classes are not supported by reflection-based serialization and deserialization. They will be serialized as JSON `null`, unless a custom or built-in adapter (for example the one for `Collection` or `Map`) handles them. When deserialized their JSON value is always ignored and `null` is returned. Convert the classes to `static` nested classes to enable serialization and deserialization for them."
}
~~~

**Result 30**

~~~
Edited /testbed/UserGuide.md (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/Troubleshooting.md",
 "old": "**Solution:** Convert the class to a `static` nested class. If the class is already `static` make sure you have not specified a Gson `ExclusionStrategy` which might exclude the class.\n\nNotes:\n\n- \"double brace-initialization\" also creates anonymous classes",
 "new": "**Solution:** Convert the class to a `static` nested class. If only serialization is needed, you can alternatively register a custom adapter which handles the class, for example with `GsonBuilder.registerTypeHierarchyAdapter` for its supertype. If the class is already `static` make sure you have not specified a Gson `ExclusionStrategy` which might exclude the class.\n\nNotes:\n\n- Anonymous and local subclasses of types with built-in adapters, such as `Collection` and `Map`, can be serialized (but not deserialized)\n- \"double brace-initialization\" also creates anonymous classes"
}
~~~

**Result 31**

~~~
Edited /testbed/Troubleshooting.md (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/Troubleshooting.md",
 "old": "Note: Gson does not support anonymous and local classes and will serialize them as JSON null, see",
 "new": "Note: Gson does not support reflection-based serialization of anonymous and local classes and will serialize them as JSON null unless a custom or built-in adapter handles them, see"
}
~~~

**Result 32**

~~~
Edited /testbed/Troubleshooting.md (1 replacement(s)).
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed && (mvn -o -pl gson,extras,proto,metrics -am test 2>&1 | grep -E \"ERROR|WARN|Tests run:.*[0-9]$|BUILD|SUCCESS|FAIL|but was\" | tail -50); git status --short; git diff -- '*/src/main'; awk 'length>100' gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java gson/src/main/java/com/google/gson/internal/Excluder.java gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java",
 "timeout_s": 1500
}
~~~

**Result 33**

~~~
exit code 0, 42.9s
[WARNING] /testbed/gson/bnd.bnd [0:0]: Export com.google.gson,  has 1,  private references [com.google.gson.internal]
[WARNING] Tests run: 12, Failures: 0, Errors: 0, Skipped: 11, Time elapsed: 0.001 s -- in com.google.gson.metrics.PerformanceTest
[WARNING] Tests run: 28, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.008 s -- in com.google.gson.stream.JsonReaderPathTest
[WARNING] Tests run: 147, Failures: 0, Errors: 0, Skipped: 4, Time elapsed: 0.095 s -- in com.google.gson.stream.JsonReaderTest
[WARNING] Tests run: 21, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.004 s -- in com.google.gson.functional.CustomTypeAdaptersTest
[WARNING] Tests run: 6, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.003 s -- in com.google.gson.functional.MapAsArrayTypeAdapterTest
[WARNING] Tests run: 1335, Failures: 0, Errors: 0, Skipped: 19
[INFO] Tests run: 37, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[INFO] Gson Parent ........................................ SUCCESS [  0.292 s]
[INFO] Gson ............................................... SUCCESS [ 29.791 s]
[INFO] Gson Extras ........................................ SUCCESS [  4.149 s]
[INFO] Gson Metrics ....................................... SUCCESS [  1.457 s]
[INFO] Gson Protobuf Support .............................. SUCCESS [  4.597 s]
[INFO] BUILD SUCCESS
 M Troubleshooting.md
 M UserGuide.md
 M gson/src/main/java/com/google/gson/internal/Excluder.java
 M gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
 M gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java
 M gson/src/test/java/com/google/gson/functional/CollectionTest.java
 M gson/src/test/java/com/google/gson/functional/MapTest.java
 M gson/src/test/java/com/google/gson/functional/ObjectTest.java
    // Don't use reflection for anonymous and local classes; they can capture values of the enclosing
    // scope in synthetic fields, which makes this unreliable. For backward compatibility treat their

~~~

**Assistant**

~~~
Everything passes. Two comment lines are over the 100-column limit, so I'll rewrap them and review the diff.
~~~

#### 34. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java",
 "old": "    // Don't use reflection for anonymous and local classes; they can capture values of the enclosing\n    // scope in synthetic fields, which makes this unreliable. For backward compatibility treat their\n    // values as null instead of throwing an exception.",
 "new": "    // Don't use reflection for anonymous and local classes; they can capture values of the\n    // enclosing scope in synthetic fields, which makes this unreliable. For backward compatibility\n    // treat their values as null instead of throwing an exception."
}
~~~

**Result 34**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java (1 replacement(s)).
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed && git diff gson/src/main; awk 'length>100' $(git diff --name-only | grep java$); (mvn -o -q -pl gson test -Dtest='ObjectTest,CollectionTest,MapTest,ReflectionAccessFilterTest,EnumTest' 2>&1 | grep -E \"ERROR|expected\" | head); (mvn -o -q -pl gson spotless:check 2>&1 | head -20)",
 "timeout_s": 600
}
~~~

**Result 35**

~~~
exit code 0, 39.4s
diff --git a/gson/src/main/java/com/google/gson/internal/Excluder.java b/gson/src/main/java/com/google/gson/internal/Excluder.java
index b3d2288a..29b3e4b2 100644
--- a/gson/src/main/java/com/google/gson/internal/Excluder.java
+++ b/gson/src/main/java/com/google/gson/internal/Excluder.java
@@ -24,6 +24,7 @@ import com.google.gson.TypeAdapterFactory;
 import com.google.gson.annotations.Expose;
 import com.google.gson.annotations.Since;
 import com.google.gson.annotations.Until;
+import com.google.gson.internal.reflect.ReflectionHelper;
 import com.google.gson.reflect.TypeToken;
 import com.google.gson.stream.JsonReader;
 import com.google.gson.stream.JsonWriter;
@@ -109,10 +110,9 @@ public final class Excluder implements TypeAdapterFactory, Cloneable {
   @Override
   public <T> TypeAdapter<T> create(final Gson gson, final TypeToken<T> type) {
     Class<?> rawType = type.getRawType();
-    boolean excludeClass = excludeClassChecks(rawType);

-    final boolean skipSerialize = excludeClass || excludeClassInStrategy(rawType, true);
-    final boolean skipDeserialize = excludeClass || excludeClassInStrategy(rawType, false);
+    final boolean skipSerialize = excludeClass(rawType, true);
+    final boolean skipDeserialize = excludeClass(rawType, false);

     if (!skipSerialize && !skipDeserialize) {
       return null;
@@ -172,7 +172,7 @@ public final class Excluder implements TypeAdapterFactory, Cloneable {
       return true;
     }

-    if (isAnonymousOrNonStaticLocal(field.getType())) {
+    if (!serialize && ReflectionHelper.isAnonymousOrNonStaticLocal(field.getType())) {
       return true;
     }

@@ -189,7 +189,7 @@ public final class Excluder implements TypeAdapterFactory, Cloneable {
     return false;
   }

-  private boolean excludeClassChecks(Class<?> clazz) {
+  public boolean excludeClass(Class<?> clazz, boolean serialize) {
     if (version != Excluder.IGNORE_VERSIONS
         && !isValidVersion(clazz.getAnnotation(Since.class), clazz.getAnnotation(Until.class))) {
       return true;
@@ -199,14 +199,14 @@ public final class Excluder implements TypeAdapterFactory, Cloneable {
       return true;
     }

-    return isAnonymousOrNonStaticLocal(clazz);
-  }
-
-  public boolean excludeClass(Class<?> clazz, boolean serialize) {
-    return excludeClassChecks(clazz) || excludeClassInStrategy(clazz, serialize);
-  }
+    // Anonymous and local classes can capture values of the enclosing scope, so instances of them
+    // cannot be created reliably. Only exclude them for deserialization; for serialization a custom
+    // or built-in adapter (e.g. for collections) might be able to handle them. If there is none,
+    // ReflectiveTypeAdapterFactory takes care of not using reflection for them.
+    if (!serialize && ReflectionHelper.isAnonymousOrNonStaticLocal(clazz)) {
+      return true;
+    }

-  private boolean excludeClassInStrategy(Class<?> clazz, boolean serialize) {
     List<ExclusionStrategy> list = serialize ? serializationStrategies : deserializationStrategies;
     for (ExclusionStrategy exclusionStrategy : list) {
       if (exclusionStrategy.shouldSkipClass(clazz)) {
@@ -216,18 +216,8 @@ public final class Excluder implements TypeAdapterFactory, Cloneable {
     return false;
   }

-  private static boolean isAnonymousOrNonStaticLocal(Class<?> clazz) {
-    return !Enum.class.isAssignableFrom(clazz)
-        && !isStatic(clazz)
-        && (clazz.isAnonymousClass() || clazz.isLocalClass());
-  }
-
   private static boolean isInnerClass(Class<?> clazz) {
-    return clazz.isMemberClass() && !isStatic(clazz);
-  }
-
-  private static boolean isStatic(Class<?> clazz) {
-    return (clazz.getModifiers() & Modifier.STATIC) != 0;
+    return clazz.isMemberClass() && !ReflectionHelper.isStatic(clazz);
   }

   private boolean isValidVersion(Since since, Until until) {
diff --git a/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java b/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
index 90869c63..2755d0f7 100644
--- a/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
+++ b/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
@@ -110,6 +110,24 @@ public final class ReflectiveTypeAdapterFactory implements TypeAdapterFactory {
       return null; // it's a primitive!
     }

+    // Don't use reflection for anonymous and local classes; they can capture values of the
+    // enclosing scope in synthetic fields, which makes this unreliable. For backward compatibility
+    // treat their values as null instead of throwing an exception.
+    if (ReflectionHelper.isAnonymousOrNonStaticLocal(raw)) {
+      return new TypeAdapter<T>() {
+        @Override
+        public T read(JsonReader in) throws IOException {
+          in.skipValue();
+          return null;
+        }
+
+        @Override
+        public void write(JsonWriter out, T value) throws IOException {
+          out.nullValue();
+        }
+      };
+    }
+
     FilterResult filterResult =
         ReflectionAccessFilterHelper.getFilterResult(reflectionFilters, raw);
     if (filterResult == FilterResult.BLOCK_ALL) {
diff --git a/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java b/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java
index ded1e689..0e0a64a4 100644
--- a/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java
+++ b/gson/src/main/java/com/google/gson/internal/reflect/ReflectionHelper.java
@@ -23,6 +23,7 @@ import java.lang.reflect.AccessibleObject;
 import java.lang.reflect.Constructor;
 import java.lang.reflect.Field;
 import java.lang.reflect.Method;
+import java.lang.reflect.Modifier;

 public class ReflectionHelper {

@@ -167,6 +168,22 @@ public class ReflectionHelper {
     }
   }

+  /** Returns whether the class is {@code static}, explicitly or implicitly (e.g. local records). */
+  public static boolean isStatic(Class<?> clazz) {
+    return Modifier.isStatic(clazz.getModifiers());
+  }
+
+  /**
+   * Returns whether the class is an anonymous or a non-static local class, and might therefore
+   * capture values of the enclosing scope. Always returns {@code false} for the anonymous classes
+   * of enum constants because enums are handled by a built-in adapter.
+   */
+  public static boolean isAnonymousOrNonStaticLocal(Class<?> clazz) {
+    return !Enum.class.isAssignableFrom(clazz)
+        && !isStatic(clazz)
+        && (clazz.isAnonymousClass() || clazz.isLocalClass());
+  }
+
   /** If records are supported on the JVM, this is equivalent to a call to Class.isRecord() */
   public static boolean isRecord(Class<?> raw) {
     return RECORD_HELPER.isRecord(raw);

~~~

**Assistant**

~~~
Gson now serializes anonymous and local classes whenever a built-in or custom adapter can handle them. The issue's `Sets.union(...)` example gives `["a","b"]`, both on its own and as a value in a map. The `gson`, `extras`, `proto` and `metrics` tests pass, except that I had to change one existing test.

**The fix**
- **`Excluder`**: anonymous and local classes are now skipped only when deserializing. When serializing, the normal adapter lookup runs, so collections, maps and registered serializers work. Exclusion strategies and `@Since`/`@Until` still apply.
- **`ReflectiveTypeAdapterFactory`**: if no adapter applies, these classes are still written as `null`. This check runs before any reflection access filter, so a blocking filter doesn't turn the `null` into an exception.
- **`ReflectionHelper`**: holds the shared "anonymous or local" check.
- **Docs**: I updated `UserGuide.md` and `Troubleshooting.md` to match.

**Existing test that conflicts with the issue:** `ObjectTest.testAnonymousLocalClassesCustomSerialization` expected `null` even when a custom serializer was registered for the class. That is the behaviour the issue reports, so I updated the test to expect the serializer's output. The old version of that test will fail against this patch.

**What still gives `null`**
- **Plain anonymous objects:** something like the issue's `new MyRecord(){}` is still `null` unless an adapter handles it. An existing test requires this, and reflection would silently leave out captured variables.
- **Adapters registered for one exact type:** `registerTypeAdapter(Base.class, ...)` still doesn't cover anonymous subclasses of `Base`; use `registerTypeHierarchyAdapter` for that.

I added tests for the issue's examples, anonymous and local collections and maps, custom serializers and exclusion strategies. They also cover the cases that must stay `null`, including deserialization.
~~~

Session completed.
