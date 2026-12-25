# google__gson-2060

Local evaluation result: unresolved.

Submitted patch SHA-256: `3eb3a1f8c304c55abf71a2d7c59ae0e5ae4d35a2f8462f2551a9bcdd6896b4b2`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git status --short | head; git log --oneline | head -5; grep -rln "LazilyParsedNumber\|NUMBER_FACTORY\|TypeAdapters.NUMBER" --include=*.java .; cat gson/src/main/java/com/google/gson/internal/LazilyParsedNumber.java; grep -n "NUMBER\|_FACTORY" gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
~~~

**Result 1**

~~~
exit code 0, 0.4s
8e01b546 Bump maven-compiler-plugin from 3.8.1 to 3.9.0 (#2055)
4d8cab89 Bump maven-jar-plugin from 3.2.1 to 3.2.2 (#2056)
26e08fe7 Fix a mistaken use of StringBuilder('#'). (#2052)
73216b2a Add more `Gson` default constants to be used by `GsonBuilder` (#2051)
ffcfb15f Bump maven-jar-plugin from 3.2.0 to 3.2.1 (#2049)
./gson/src/main/java/com/google/gson/JsonPrimitive.java
./gson/src/main/java/com/google/gson/ToNumberPolicy.java
./gson/src/main/java/com/google/gson/internal/LazilyParsedNumber.java
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
./gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java
./gson/src/test/java/com/google/gson/ToNumberPolicyTest.java
./gson/src/test/java/com/google/gson/internal/LazilyParsedNumberTest.java
./gson/src/test/java/com/google/gson/functional/ToNumberPolicyFunctionalTest.java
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

import java.io.IOException;
import java.io.InvalidObjectException;
import java.io.ObjectInputStream;
import java.io.ObjectStreamException;
import java.math.BigDecimal;

/**
 * This class holds a number value that is lazily converted to a specific number type
 *
 * @author Inderjeet Singh
 */
public final class LazilyParsedNumber extends Number {
  private final String value;

  /** @param value must not be null */
  public LazilyParsedNumber(String value) {
    this.value = value;
  }

  @Override
  public int intValue() {
    try {
      return Integer.parseInt(value);
    } catch (NumberFormatException e) {
      try {
        return (int) Long.parseLong(value);
      } catch (NumberFormatException nfe) {
        return new BigDecimal(value).intValue();
      }
    }
  }

  @Override
  public long longValue() {
    try {
      return Long.parseLong(value);
    } catch (NumberFormatException e) {
      return new BigDecimal(value).longValue();
    }
  }

  @Override
  public float floatValue() {
    return Float.parseFloat(value);
  }

  @Override
  public double doubleValue() {
    return Double.parseDouble(value);
  }

  @Override
  public String toString() {
    return value;
  }

  /**
   * If somebody is unlucky enough to have to serialize one of these, serialize
   * it as a BigDecimal so that they won't need Gson on the other side to
   * deserialize it.
   */
  private Object writeReplace() throws ObjectStreamException {
    return new BigDecimal(value);
  }

  private void readObject(ObjectInputStream in) throws IOException {
    // Don't permit directly deserializing this class; writeReplace() should have written a replacement
    throw new InvalidObjectException("Deserialization is unsupported");
  }

  @Override
  public int hashCode() {
    return value.hashCode();
  }

  @Override
  public boolean equals(Object obj) {
    if (this == obj) {
      return true;
    }
    if (obj instanceof LazilyParsedNumber) {
      LazilyParsedNumber other = (LazilyParsedNumber) obj;
      return value == other.value || value.equals(other.value);
    }
    return false;
  }
}
84:  public static final TypeAdapterFactory CLASS_FACTORY = newFactory(Class.class, CLASS);
95:        case NUMBER:
132:  public static final TypeAdapterFactory BIT_SET_FACTORY = newFactory(BitSet.class, BIT_SET);
171:  public static final TypeAdapterFactory BOOLEAN_FACTORY
200:  public static final TypeAdapterFactory BYTE_FACTORY
229:  public static final TypeAdapterFactory SHORT_FACTORY
250:  public static final TypeAdapterFactory INTEGER_FACTORY
265:  public static final TypeAdapterFactory ATOMIC_INTEGER_FACTORY =
276:  public static final TypeAdapterFactory ATOMIC_BOOLEAN_FACTORY =
307:  public static final TypeAdapterFactory ATOMIC_INTEGER_ARRAY_FACTORY =
378:  public static final TypeAdapterFactory CHARACTER_FACTORY
439:  public static final TypeAdapterFactory STRING_FACTORY = newFactory(String.class, STRING);
456:  public static final TypeAdapterFactory STRING_BUILDER_FACTORY =
474:  public static final TypeAdapterFactory STRING_BUFFER_FACTORY =
493:  public static final TypeAdapterFactory URL_FACTORY = newFactory(URL.class, URL);
515:  public static final TypeAdapterFactory URI_FACTORY = newFactory(URI.class, URI);
533:  public static final TypeAdapterFactory INET_ADDRESS_FACTORY =
556:  public static final TypeAdapterFactory UUID_FACTORY = newFactory(UUID.class, UUID);
573:  public static final TypeAdapterFactory CURRENCY_FACTORY = newFactory(Currency.class, CURRENCY);
640:  public static final TypeAdapterFactory CALENDAR_FACTORY =
678:  public static final TypeAdapterFactory LOCALE_FACTORY = newFactory(Locale.class, LOCALE);
689:      case NUMBER:
756:  public static final TypeAdapterFactory JSON_ELEMENT_FACTORY
814:  public static final TypeAdapterFactory ENUM_FACTORY = new TypeAdapterFactory() {

~~~

#### 2. bash

~~~
cd /testbed && cat gson/src/main/java/com/google/gson/Gson.java | sed -n 90,420p
~~~

**Result 2**

~~~
exit code 0, 0.2s
 *
 * Gson gson = new Gson();
 * String json = gson.toJson(target, listType);
 * List&lt;String&gt; target2 = gson.fromJson(json, listType);
 * </pre>
 *
 * <p>See the <a href="https://sites.google.com/site/gson/gson-user-guide">Gson User Guide</a>
 * for a more complete set of examples.</p>
 *
 * @see com.google.gson.reflect.TypeToken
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
  static final boolean DEFAULT_USE_JDK_UNSAFE = true;
  static final String DEFAULT_DATE_PATTERN = null;
  static final FieldNamingStrategy DEFAULT_FIELD_NAMING_STRATEGY = FieldNamingPolicy.IDENTITY;
  static final ToNumberStrategy DEFAULT_OBJECT_TO_NUMBER_STRATEGY = ToNumberPolicy.DOUBLE;
  static final ToNumberStrategy DEFAULT_NUMBER_TO_NUMBER_STRATEGY = ToNumberPolicy.LAZILY_PARSED_NUMBER;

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
  final boolean useJdkUnsafe;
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
   */
  public Gson() {
    this(Excluder.DEFAULT, DEFAULT_FIELD_NAMING_STRATEGY,
        Collections.<Type, InstanceCreator<?>>emptyMap(), DEFAULT_SERIALIZE_NULLS,
        DEFAULT_COMPLEX_MAP_KEYS, DEFAULT_JSON_NON_EXECUTABLE, DEFAULT_ESCAPE_HTML,
        DEFAULT_PRETTY_PRINT, DEFAULT_LENIENT, DEFAULT_SPECIALIZE_FLOAT_VALUES,
        DEFAULT_USE_JDK_UNSAFE,
        LongSerializationPolicy.DEFAULT, DEFAULT_DATE_PATTERN, DateFormat.DEFAULT, DateFormat.DEFAULT,
        Collections.<TypeAdapterFactory>emptyList(), Collections.<TypeAdapterFactory>emptyList(),
        Collections.<TypeAdapterFactory>emptyList(), DEFAULT_OBJECT_TO_NUMBER_STRATEGY, DEFAULT_NUMBER_TO_NUMBER_STRATEGY);
  }

  Gson(Excluder excluder, FieldNamingStrategy fieldNamingStrategy,
      Map<Type, InstanceCreator<?>> instanceCreators, boolean serializeNulls,
      boolean complexMapKeySerialization, boolean generateNonExecutableGson, boolean htmlSafe,
      boolean prettyPrinting, boolean lenient, boolean serializeSpecialFloatingPointValues,
      boolean useJdkUnsafe,
      LongSerializationPolicy longSerializationPolicy, String datePattern, int dateStyle,
      int timeStyle, List<TypeAdapterFactory> builderFactories,
      List<TypeAdapterFactory> builderHierarchyFactories,
      List<TypeAdapterFactory> factoriesToBeAdded,
      ToNumberStrategy objectToNumberStrategy, ToNumberStrategy numberToNumberStrategy) {
    this.excluder = excluder;
    this.fieldNamingStrategy = fieldNamingStrategy;
    this.instanceCreators = instanceCreators;
    this.constructorConstructor = new ConstructorConstructor(instanceCreators, useJdkUnsafe);
    this.serializeNulls = serializeNulls;
    this.complexMapKeySerialization = complexMapKeySerialization;
    this.generateNonExecutableJson = generateNonExecutableGson;
    this.htmlSafe = htmlSafe;
    this.prettyPrinting = prettyPrinting;
    this.lenient = lenient;
    this.serializeSpecialFloatingPointValues = serializeSpecialFloatingPointValues;
    this.useJdkUnsafe = useJdkUnsafe;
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

~~~

#### 3. bash

~~~
cd /testbed && sed -n 40,460p gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java; sed -n 760,960p gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
import java.util.UUID;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicIntegerArray;

import com.google.gson.Gson;
import com.google.gson.JsonArray;
import com.google.gson.JsonElement;
import com.google.gson.JsonIOException;
import com.google.gson.JsonNull;
import com.google.gson.JsonObject;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSyntaxException;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.annotations.SerializedName;
import com.google.gson.internal.LazilyParsedNumber;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonToken;
import com.google.gson.stream.JsonWriter;

/**
 * Type adapters for basic types.
 */
public final class TypeAdapters {
  private TypeAdapters() {
    throw new UnsupportedOperationException();
  }

  @SuppressWarnings("rawtypes")
  public static final TypeAdapter<Class> CLASS = new TypeAdapter<Class>() {
    @Override
    public void write(JsonWriter out, Class value) throws IOException {
      throw new UnsupportedOperationException("Attempted to serialize java.lang.Class: "
              + value.getName() + ". Forgot to register a type adapter?");
    }
    @Override
    public Class read(JsonReader in) throws IOException {
      throw new UnsupportedOperationException(
              "Attempted to deserialize a java.lang.Class. Forgot to register a type adapter?");
    }
  }.nullSafe();

  public static final TypeAdapterFactory CLASS_FACTORY = newFactory(Class.class, CLASS);

  public static final TypeAdapter<BitSet> BIT_SET = new TypeAdapter<BitSet>() {
    @Override public BitSet read(JsonReader in) throws IOException {
      BitSet bitset = new BitSet();
      in.beginArray();
      int i = 0;
      JsonToken tokenType = in.peek();
      while (tokenType != JsonToken.END_ARRAY) {
        boolean set;
        switch (tokenType) {
        case NUMBER:
        case STRING:
          int intValue = in.nextInt();
          if (intValue == 0) {
            set = false;
          } else if (intValue == 1) {
            set = true;
          } else {
            throw new JsonSyntaxException("Invalid bitset value " + intValue + ", expected 0 or 1; at path " + in.getPreviousPath());
          }
          break;
        case BOOLEAN:
          set = in.nextBoolean();
          break;
        default:
          throw new JsonSyntaxException("Invalid bitset value type: " + tokenType + "; at path " + in.getPath());
        }
        if (set) {
          bitset.set(i);
        }
        ++i;
        tokenType = in.peek();
      }
      in.endArray();
      return bitset;
    }

    @Override public void write(JsonWriter out, BitSet src) throws IOException {
      out.beginArray();
      for (int i = 0, length = src.length(); i < length; i++) {
        int value = (src.get(i)) ? 1 : 0;
        out.value(value);
      }
      out.endArray();
    }
  }.nullSafe();

  public static final TypeAdapterFactory BIT_SET_FACTORY = newFactory(BitSet.class, BIT_SET);

  public static final TypeAdapter<Boolean> BOOLEAN = new TypeAdapter<Boolean>() {
    @Override
    public Boolean read(JsonReader in) throws IOException {
      JsonToken peek = in.peek();
      if (peek == JsonToken.NULL) {
        in.nextNull();
        return null;
      } else if (peek == JsonToken.STRING) {
        // support strings for compatibility with GSON 1.7
        return Boolean.parseBoolean(in.nextString());
      }
      return in.nextBoolean();
    }
    @Override
    public void write(JsonWriter out, Boolean value) throws IOException {
      out.value(value);
    }
  };

  /**
   * Writes a boolean as a string. Useful for map keys, where booleans aren't
   * otherwise permitted.
   */
  public static final TypeAdapter<Boolean> BOOLEAN_AS_STRING = new TypeAdapter<Boolean>() {
    @Override public Boolean read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      return Boolean.valueOf(in.nextString());
    }

    @Override public void write(JsonWriter out, Boolean value) throws IOException {
      out.value(value == null ? "null" : value.toString());
    }
  };

  public static final TypeAdapterFactory BOOLEAN_FACTORY
      = newFactory(boolean.class, Boolean.class, BOOLEAN);

  public static final TypeAdapter<Number> BYTE = new TypeAdapter<Number>() {
    @Override
    public Number read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }

      int intValue;
      try {
        intValue = in.nextInt();
      } catch (NumberFormatException e) {
        throw new JsonSyntaxException(e);
      }
      // Allow up to 255 to support unsigned values
      if (intValue > 255 || intValue < Byte.MIN_VALUE) {
        throw new JsonSyntaxException("Lossy conversion from " + intValue + " to byte; at path " + in.getPreviousPath());
      }
      return (byte) intValue;
    }
    @Override
    public void write(JsonWriter out, Number value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapterFactory BYTE_FACTORY
      = newFactory(byte.class, Byte.class, BYTE);

  public static final TypeAdapter<Number> SHORT = new TypeAdapter<Number>() {
    @Override
    public Number read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }

      int intValue;
      try {
        intValue = in.nextInt();
      } catch (NumberFormatException e) {
        throw new JsonSyntaxException(e);
      }
      // Allow up to 65535 to support unsigned values
      if (intValue > 65535 || intValue < Short.MIN_VALUE) {
        throw new JsonSyntaxException("Lossy conversion from " + intValue + " to short; at path " + in.getPreviousPath())
...[4628 characters omitted]...
 Character read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      String str = in.nextString();
      if (str.length() != 1) {
        throw new JsonSyntaxException("Expecting character, got: " + str + "; at " + in.getPreviousPath());
      }
      return str.charAt(0);
    }
    @Override
    public void write(JsonWriter out, Character value) throws IOException {
      out.value(value == null ? null : String.valueOf(value));
    }
  };

  public static final TypeAdapterFactory CHARACTER_FACTORY
      = newFactory(char.class, Character.class, CHARACTER);

  public static final TypeAdapter<String> STRING = new TypeAdapter<String>() {
    @Override
    public String read(JsonReader in) throws IOException {
      JsonToken peek = in.peek();
      if (peek == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      /* coerce booleans to strings for backwards compatibility */
      if (peek == JsonToken.BOOLEAN) {
        return Boolean.toString(in.nextBoolean());
      }
      return in.nextString();
    }
    @Override
    public void write(JsonWriter out, String value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapter<BigDecimal> BIG_DECIMAL = new TypeAdapter<BigDecimal>() {
    @Override public BigDecimal read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      String s = in.nextString();
      try {
        return new BigDecimal(s);
      } catch (NumberFormatException e) {
        throw new JsonSyntaxException("Failed parsing '" + s + "' as BigDecimal; at path " + in.getPreviousPath(), e);
      }
    }

    @Override public void write(JsonWriter out, BigDecimal value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapter<BigInteger> BIG_INTEGER = new TypeAdapter<BigInteger>() {
    @Override public BigInteger read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      String s = in.nextString();
      try {
        return new BigInteger(s);
      } catch (NumberFormatException e) {
        throw new JsonSyntaxException("Failed parsing '" + s + "' as BigInteger; at path " + in.getPreviousPath(), e);
      }
    }

    @Override public void write(JsonWriter out, BigInteger value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapterFactory STRING_FACTORY = newFactory(String.class, STRING);

  public static final TypeAdapter<StringBuilder> STRING_BUILDER = new TypeAdapter<StringBuilder>() {
    @Override
    public StringBuilder read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      return new StringBuilder(in.nextString());
    }
    @Override
    public void write(JsonWriter out, StringBuilder value) throws IOException {
      out.value(value == null ? null : value.toString());
    }
  };

  public static final TypeAdapterFactory STRING_BUILDER_FACTORY =
    newFactory(StringBuilder.class, STRING_BUILDER);

  public static final TypeAdapter<StringBuffer> STRING_BUFFER = new TypeAdapter<StringBuffer>() {
    @Override
    private final Map<String, T> nameToConstant = new HashMap<String, T>();
    private final Map<T, String> constantToName = new HashMap<T, String>();

    public EnumTypeAdapter(final Class<T> classOfT) {
      try {
        // Uses reflection to find enum constants to work around name mismatches for obfuscated classes
        // Reflection access might throw SecurityException, therefore run this in privileged context;
        // should be acceptable because this only retrieves enum constants, but does not expose anything else
        Field[] constantFields = AccessController.doPrivileged(new PrivilegedAction<Field[]>() {
          @Override public Field[] run() {
            Field[] fields = classOfT.getDeclaredFields();
            ArrayList<Field> constantFieldsList = new ArrayList<Field>(fields.length);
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
          T constant = (T)(constantField.get(null));
          String name = constant.name();
          SerializedName annotation = constantField.getAnnotation(SerializedName.class);
          if (annotation != null) {
            name = annotation.value();
            for (String alternate : annotation.alternate()) {
              nameToConstant.put(alternate, constant);
            }
          }
          nameToConstant.put(name, constant);
          constantToName.put(constant, name);
        }
      } catch (IllegalAccessException e) {
        throw new AssertionError(e);
      }
    }
    @Override public T read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      return nameToConstant.get(in.nextString());
    }

    @Override public void write(JsonWriter out, T value) throws IOException {
      out.value(value == null ? null : constantToName.get(value));
    }
  }

  public static final TypeAdapterFactory ENUM_FACTORY = new TypeAdapterFactory() {
    @SuppressWarnings({"rawtypes", "unchecked"})
    @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
      Class<? super T> rawType = typeToken.getRawType();
      if (!Enum.class.isAssignableFrom(rawType) || rawType == Enum.class) {
        return null;
      }
      if (!rawType.isEnum()) {
        rawType = rawType.getSuperclass(); // handle anonymous subclasses
      }
      return (TypeAdapter<T>) new EnumTypeAdapter(rawType);
    }
  };

  public static <TT> TypeAdapterFactory newFactory(
      final TypeToken<TT> type, final TypeAdapter<TT> typeAdapter) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
      @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
        return typeToken.equals(type) ? (TypeAdapter<T>) typeAdapter : null;
      }
    };
  }

  public static <TT> TypeAdapterFactory newFactory(
      final Class<TT> type, final TypeAdapter<TT> typeAdapter) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
      @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
        return typeToken.getRawType() == type ? (TypeAdapter<T>) typeAdapter : null;
      }
      @Override public String toString() {
        return "Factory[type=" + type.getName() + ",adapter=" + typeAdapter + "]";
      }
    };
  }

  public static <TT> TypeAdapterFactory newFactory(
      final Class<TT> unboxed, final Class<TT> boxed, final TypeAdapter<? super TT> typeAdapter) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
      @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
        Class<? super T> rawType = typeToken.getRawType();
        return (rawType == unboxed || rawType == boxed) ? (TypeAdapter<T>) typeAdapter : null;
      }
      @Override public String toString() {
        return "Factory[type=" + boxed.getName()
            + "+" + unboxed.getName() + ",adapter=" + typeAdapter + "]";
      }
    };
  }

  public static <TT> TypeAdapterFactory newFactoryForMultipleTypes(final Class<TT> base,
      final Class<? extends TT> sub, final TypeAdapter<? super TT> typeAdapter) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
      @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
        Class<? super T> rawType = typeToken.getRawType();
        return (rawType == base || rawType == sub) ? (TypeAdapter<T>) typeAdapter : null;
      }
      @Override public String toString() {
        return "Factory[type=" + base.getName()
            + "+" + sub.getName() + ",adapter=" + typeAdapter + "]";
      }
    };
  }

  /**
   * Returns a factory for all subtypes of {@code typeAdapter}. We do a runtime check to confirm
   * that the deserialized type matches the type requested.
   */
  public static <T1> TypeAdapterFactory newTypeHierarchyFactory(
      final Class<T1> clazz, final TypeAdapter<T1> typeAdapter) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked")
      @Override public <T2> TypeAdapter<T2> create(Gson gson, TypeToken<T2> typeToken) {
        final Class<? super T2> requestedType = typeToken.getRawType();
        if (!clazz.isAssignableFrom(requestedType)) {
          return null;
        }
        return (TypeAdapter<T2>) new TypeAdapter<T1>() {
          @Override public void write(JsonWriter out, T1 value) throws IOException {
            typeAdapter.write(out, value);
          }

          @Override public T1 read(JsonReader in) throws IOException {
            T1 result = typeAdapter.read(in);
            if (result != null && !requestedType.isInstance(result)) {
              throw new JsonSyntaxException("Expected a " + requestedType.getName()
                  + " but was " + result.getClass().getName() + "; at path " + in.getPreviousPath());
            }
            return result;
          }
        };
      }
      @Override public String toString() {
        return "Factory[typeHierarchy=" + clazz.getName() + ",adapter=" + typeAdapter + "]";
      }
    };
  }
}
~~~

#### 4. bash

~~~
cd /testbed && grep -rn "Number\b" --include=*.java gson/src/test | grep -v import | head -80; ls gson/src/test/java/com/google/gson gson/src/test/java/com/google/gson/*/
~~~

**Result 4**

~~~
exit code 0, 0.2s
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:30:    assertEquals(10.1, strategy.readNumber(fromString("10.1")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:31:    assertEquals(3.141592653589793D, strategy.readNumber(fromString("3.141592653589793238462643383279")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:33:      strategy.readNumber(fromString("1e400"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:39:      strategy.readNumber(fromString("\"not-a-number\""));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:45:  public void testLazilyParsedNumber() throws IOException {
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:47:    assertEquals(new LazilyParsedNumber("10.1"), strategy.readNumber(fromString("10.1")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:48:    assertEquals(new LazilyParsedNumber("3.141592653589793238462643383279"), strategy.readNumber(fromString("3.141592653589793238462643383279")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:49:    assertEquals(new LazilyParsedNumber("1e400"), strategy.readNumber(fromString("1e400")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:54:    assertEquals(10L, strategy.readNumber(fromString("10")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:55:    assertEquals(10.1, strategy.readNumber(fromString("10.1")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:56:    assertEquals(3.141592653589793D, strategy.readNumber(fromString("3.141592653589793238462643383279")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:58:      strategy.readNumber(fromString("1e400"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:64:      strategy.readNumber(fromString("\"not-a-number\""));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:70:    assertEquals(Double.NaN, strategy.readNumber(fromStringLenient("NaN")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:71:    assertEquals(Double.POSITIVE_INFINITY, strategy.readNumber(fromStringLenient("Infinity")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:72:    assertEquals(Double.NEGATIVE_INFINITY, strategy.readNumber(fromStringLenient("-Infinity")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:74:      strategy.readNumber(fromString("NaN"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:80:      strategy.readNumber(fromString("Infinity"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:86:      strategy.readNumber(fromString("-Infinity"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:95:    assertEquals(new BigDecimal("10.1"), strategy.readNumber(fromString("10.1")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:96:    assertEquals(new BigDecimal("3.141592653589793238462643383279"), strategy.readNumber(fromString("3.141592653589793238462643383279")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:97:    assertEquals(new BigDecimal("1e400"), strategy.readNumber(fromString("1e400")));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:100:      strategy.readNumber(fromString("\"not-a-number\""));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:109:      ToNumberPolicy.DOUBLE.readNumber(fromString("null"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:114:      ToNumberPolicy.LAZILY_PARSED_NUMBER.readNumber(fromString("null"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:119:      ToNumberPolicy.LONG_OR_DOUBLE.readNumber(fromString("null"));
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:124:      ToNumberPolicy.BIG_DECIMAL.readNumber(fromString("null"));
gson/src/test/java/com/google/gson/internal/LazilyParsedNumberTest.java:29:    LazilyParsedNumber n1 = new LazilyParsedNumber("1");
gson/src/test/java/com/google/gson/internal/LazilyParsedNumberTest.java:30:    LazilyParsedNumber n1Another = new LazilyParsedNumber("1");
gson/src/test/java/com/google/gson/internal/LazilyParsedNumberTest.java:35:    LazilyParsedNumber n1 = new LazilyParsedNumber("1");
gson/src/test/java/com/google/gson/internal/LazilyParsedNumberTest.java:36:    LazilyParsedNumber n1Another = new LazilyParsedNumber("1");
gson/src/test/java/com/google/gson/internal/LazilyParsedNumberTest.java:43:    objOut.writeObject(new LazilyParsedNumber("123"));
gson/src/test/java/com/google/gson/internal/LazilyParsedNumberTest.java:47:    Number deserialized = (Number) objIn.readObject();
gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:61:    assertEquals($Gson$Types.supertypeOf(Number.class),
gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:62:            $Gson$Types.supertypeOf($Gson$Types.supertypeOf(Number.class)));
gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:66:    assertEquals($Gson$Types.subtypeOf(Number.class),
gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:67:            $Gson$Types.subtypeOf($Gson$Types.subtypeOf(Number.class)));
gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:72:            $Gson$Types.supertypeOf($Gson$Types.subtypeOf(Number.class)));
gson/src/test/java/com/google/gson/internal/bind/RecursiveTypesResolveTest.java:77:            $Gson$Types.subtypeOf($Gson$Types.supertypeOf(Number.class)));
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:467:    assertNotANumber("-");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:468:    assertNotANumber(".");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:471:    assertNotANumber("e");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:472:    assertNotANumber("0e");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:473:    assertNotANumber(".e");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:474:    assertNotANumber("0.e");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:475:    assertNotANumber("-.0e");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:478:    assertNotANumber("e1");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:479:    assertNotANumber(".e1");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:480:    assertNotANumber("-e1");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:483:    assertNotANumber("1x");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:484:    assertNotANumber("1.1x");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:485:    assertNotANumber("1e1x");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:486:    assertNotANumber("1ex");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:487:    assertNotANumber("1.1ex");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:488:    assertNotANumber("1.1e1x");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:491:    assertNotANumber("0.");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:492:    assertNotANumber("-0.");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:493:    assertNotANumber("0.e1");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:494:    assertNotANumber("-0.e1");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:497:    assertNotANumber(".0");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:498:    assertNotANumber("-.0");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:499:    assertNotANumber(".0e1");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:500:    assertNotANumber("-.0e1");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:503:  private void assertNotANumber(String s) throws IOException {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1431:  public void testStrictVeryLongNumber() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1441:  public void testLenientVeryLongNumber() throws IOException {
gson/src/test/java/com/google/gson/JavaSerializationTest.java:57:    Type type = new TypeToken<List<Number>>() {}.getType();
gson/src/test/java/com/google/gson/JavaSerializationTest.java:58:    List<Number> list = gson.fromJson("[1,3.14,6.673e-11]", type);
gson/src/test/java/com/google/gson/JavaSerializationTest.java:59:    List<Number> serialized = serializedCopy(list);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:198:    Number expected = 1L;
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:202:    json = gson.toJson(expected, Number.class);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:208:    Number expected = Integer.valueOf(json);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:209:    Number actual = gson.fromJson(json, Number.class);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:214:    actual = gson.fromJson(json, Number.class);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:218:    actual = gson.fromJson(json, Number.class);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:223:    Number value = gson.fromJson("\"18\"", Number.class);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:780:  public void testDeserializeJsonArrayAsNumber() {
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:782:      gson.fromJson("[1,2,3,4]", Number.class);
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:787:  public void testDeserializeJsonObjectAsNumber() {
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:789:      gson.fromJson("{'c':2}", Number.class);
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

gson/src/test/java/com/google/gson/common/:
MoreAsserts.java
TestTypes.java

gson/src/test/java/com/google/gson/functional/:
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

gson/src/test/java/com/google/gson/internal/:
GsonBuildConfigTest.java
GsonTypesTest.java
JavaVersionTest.java
LazilyParsedNumberTest.java
LinkedTreeMapTest.java
UnsafeAllocatorInstantiationTest.java
bind
sql

gson/src/test/java/com/google/gson/metrics/:
PerformanceTest.java

gson/src/test/java/com/google/gson/reflect/:
TypeTokenTest.java

gson/src/test/java/com/google/gson/regression/:
JsonAdapterNullSafeTest.java
OSGiTest.java

gson/src/test/java/com/google/gson/stream/:
JsonReaderPathTest.java
JsonReaderTest.java
JsonWriterTest.java

~~~

#### 5. bash (JSON string)

~~~
"cd /testbed/gson/src/main/java/com/google/gson && cat internal/bind/NumberTypeAdapter.java internal/bind/TypeAdapterRuntimeTypeWrapper.java | grep -v '^import\\|^ \\*'; grep -n \"Lazily\" -B3 -A12 JsonPrimitive.java; sed -n 680,760p internal/bind/TypeAdapters.java; grep -n \"value(Number\" -A25 internal/bind/JsonTreeWriter.java stream/JsonWriter.java; sed -n 40,260p internal/bind/MapTypeAdapterFactory.java | grep -n \"complex\\|keyTo\" "
~~~

**Result 5**

~~~
exit code 0, 0.3s
/*

package com.google.gson.internal.bind;



/**
public final class NumberTypeAdapter extends TypeAdapter<Number> {
  /**
   * Gson default factory using {@link ToNumberPolicy#LAZILY_PARSED_NUMBER}.
   */
  private static final TypeAdapterFactory LAZILY_PARSED_NUMBER_FACTORY = newFactory(ToNumberPolicy.LAZILY_PARSED_NUMBER);

  private final ToNumberStrategy toNumberStrategy;

  private NumberTypeAdapter(ToNumberStrategy toNumberStrategy) {
    this.toNumberStrategy = toNumberStrategy;
  }

  private static TypeAdapterFactory newFactory(ToNumberStrategy toNumberStrategy) {
    final NumberTypeAdapter adapter = new NumberTypeAdapter(toNumberStrategy);
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked")
      @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {
        return type.getRawType() == Number.class ? (TypeAdapter<T>) adapter : null;
      }
    };
  }

  public static TypeAdapterFactory getFactory(ToNumberStrategy toNumberStrategy) {
    if (toNumberStrategy == ToNumberPolicy.LAZILY_PARSED_NUMBER) {
      return LAZILY_PARSED_NUMBER_FACTORY;
    } else {
      return newFactory(toNumberStrategy);
    }
  }

  @Override public Number read(JsonReader in) throws IOException {
    JsonToken jsonToken = in.peek();
    switch (jsonToken) {
    case NULL:
      in.nextNull();
      return null;
    case NUMBER:
    case STRING:
      return toNumberStrategy.readNumber(in);
    default:
      throw new JsonSyntaxException("Expecting number, got: " + jsonToken + "; at path " + in.getPath());
    }
  }

  @Override public void write(JsonWriter out, Number value) throws IOException {
    out.value(value);
  }
}
/*
package com.google.gson.internal.bind;



final class TypeAdapterRuntimeTypeWrapper<T> extends TypeAdapter<T> {
  private final Gson context;
  private final TypeAdapter<T> delegate;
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

  @SuppressWarnings({"rawtypes", "unchecked"})
  @Override
  public void write(JsonWriter out, T value) throws IOException {
    // Order of preference for choosing type adapters
    // First preference: a type adapter registered for the runtime type
    // Second preference: a type adapter registered for the declared type
    // Third preference: reflective type adapter for the runtime type (if it is a sub class of the declared type)
    // Fourth preference: reflective type adapter for the declared type

    TypeAdapter chosen = delegate;
    Type runtimeType = getRuntimeTypeIfMoreSpecific(type, value);
    if (runtimeType != type) {
      TypeAdapter runtimeTypeAdapter = context.getAdapter(TypeToken.get(runtimeType));
      if (!(runtimeTypeAdapter instanceof ReflectiveTypeAdapterFactory.Adapter)) {
        // The user registered a type adapter for the runtime type, so we will use that
        chosen = runtimeTypeAdapter;
      } else if (!(delegate instanceof ReflectiveTypeAdapterFactory.Adapter)) {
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
   * Finds a compatible runtime type if it is more specific
   */
  private Type getRuntimeTypeIfMoreSpecific(Type type, Object value) {
    if (value != null
        && (type == Object.class || type instanceof TypeVariable<?> || type instanceof Class<?>)) {
      type = value.getClass();
    }
    return type;
  }
}
20-import java.math.BigDecimal;
21-import java.math.BigInteger;
22-
23:import com.google.gson.internal.LazilyParsedNumber;
24-
25-/**
26- * A class representing a Json primitive value. A primitive value
27- * is either a String, a Java primitive, or a Java primitive
28- * wrapper type.
29- *
30- * @author Inderjeet Singh
31- * @author Joel Leitch
32- */
33-public final class JsonPrimitive extends JsonElement {
34-
35-  private final Object value;
--
122-   */
123-  @Override
124-  public Number getAsNumber() {
125:    return value instanceof String ? new LazilyParsedNumber((String) value) : (Number) value;
126-  }
127-
128-  /**
129-   * Check whether this primitive contains a String value.
130-   *
131-   * @return true if this primitive contains a String value, false otherwise.
132-   */
133-  public boolean isString() {
134-    return value instanceof String;
135-  }
136-
137-  /**
  public static final TypeAdapter<JsonElement> JSON_ELEMENT = new TypeAdapter<JsonElement>() {
    @Override public JsonElement read(JsonReader in) throws IOException {
      if (in instanceof JsonTreeReader) {
        return ((JsonTreeReader) in).nextJsonElement();
      }

      switch (in.peek()) {
      case STRING:
        return new JsonPrimitive(in.nextString());
      case NUMBER:
        String number = in.nextString();
        return new JsonPrimitive(new LazilyParsedNumber(number));
      case BOOLEAN:
        return new JsonPrimitive(in.nextBoolean());
      case NULL:
        in.nextNull();
        return JsonNull.INSTANCE;
      case BEGIN_ARRAY:
        JsonArray array = new JsonArray();
        in.beginArray();
        while (in.hasNext()) {
          array.add(read(in));
        }
        in.endArray();
        return array;
      case BEGIN_OBJECT:
        JsonObject object = new JsonObject();
        in.beginObject();
        while (in.hasNext()) {
          object.add(in.nextName(), read(in));
        }
        in.endObject();
        return object;
      case END_DOCUMENT:
      case NAME:
      case END_OBJECT:
      case END_ARRAY:
      default:
        throw new IllegalArgumentException();
      }
    }

    @Override public void write(JsonWriter out, JsonElement value) throws IOException {
      if (value == null || value.isJsonNull()) {
        out.nullValue();
      } else if (value.isJsonPrimitive()) {
        JsonPrimitive primitive = value.getAsJsonPrimitive();
        if (primitive.isNumber()) {
          out.value(primitive.getAsNumber());
        } else if (primitive.isBoolean()) {
          out.value(primitive.getAsBoolean());
        } else {
          out.value(primitive.getAsString());
        }

      } else if (value.isJsonArray()) {
        out.beginArray();
        for (JsonElement e : value.getAsJsonArray()) {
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

  public static final TypeAdapterFactory JSON_ELEMENT_FACTORY
      = newTypeHierarchyFactory(JsonElement.class, JSON_ELEMENT);

  private static final class EnumTypeAdapter<T extends Enum<T>> extends TypeAdapter<T> {
    private final Map<String, T> nameToConstant = new HashMap<String, T>();
internal/bind/JsonTreeWriter.java:186:  @Override public JsonWriter value(Number value) throws IOException {
internal/bind/JsonTreeWriter.java-187-    if (value == null) {
internal/bind/JsonTreeWriter.java-188-      return nullValue();
internal/bind/JsonTreeWriter.java-189-    }
internal/bind/JsonTreeWriter.java-190-
internal/bind/JsonTreeWriter.java-191-    if (!isLenient()) {
internal/bind/JsonTreeWriter.java-192-      double d = value.doubleValue();
internal/bind/JsonTreeWriter.java-193-      if (Double.isNaN(d) || Double.isInfinite(d)) {
internal/bind/JsonTreeWriter.java-194-        throw new IllegalArgumentException("JSON forbids NaN and infinities: " + value);
internal/bind/JsonTreeWriter.java-195-      }
internal/bind/JsonTreeWriter.java-196-    }
internal/bind/JsonTreeWriter.java-197-
internal/bind/JsonTreeWriter.java-198-    put(new JsonPrimitive(value));
internal/bind/JsonTreeWriter.java-199-    return this;
internal/bind/JsonTreeWriter.java-200-  }
internal/bind/JsonTreeWriter.java-201-
internal/bind/JsonTreeWriter.java-202-  @Override public void flush() throws IOException {
internal/bind/JsonTreeWriter.java-203-  }
internal/bind/JsonTreeWriter.java-204-
internal/bind/JsonTreeWriter.java-205-  @Override public void close() throws IOException {
internal/bind/JsonTreeWriter.java-206-    if (!stack.isEmpty()) {
internal/bind/JsonTreeWriter.java-207-      throw new IOException("Incomplete document");
internal/bind/JsonTreeWriter.java-208-    }
internal/bind/JsonTreeWriter.java-209-    stack.add(SENTINEL_CLOSED);
internal/bind/JsonTreeWriter.java-210-  }
internal/bind/JsonTreeWriter.java-211-}
--
stream/JsonWriter.java:521:  public JsonWriter value(Number value) throws IOException {
stream/JsonWriter.java-522-    if (value == null) {
stream/JsonWriter.java-523-      return nullValue();
stream/JsonWriter.java-524-    }
stream/JsonWriter.java-525-
stream/JsonWriter.java-526-    writeDeferredName();
stream/JsonWriter.java-527-    String string = value.toString();
stream/JsonWriter.java-528-    if (!lenient
stream/JsonWriter.java-529-        && (string.equals("-Infinity") || string.equals("Infinity") || string.equals("NaN"))) {
stream/JsonWriter.java-530-      throw new IllegalArgumentException("Numeric values must be finite, but was " + value);
stream/JsonWriter.java-531-    }
stream/JsonWriter.java-532-    beforeValue();
stream/JsonWriter.java-533-    out.append(string);
stream/JsonWriter.java-534-    return this;
stream/JsonWriter.java-535-  }
stream/JsonWriter.java-536-
stream/JsonWriter.java-537-  /**
stream/JsonWriter.java-538-   * Ensures all buffered data is written to the underlying {@link Writer}
stream/JsonWriter.java-539-   * and flushes that writer.
stream/JsonWriter.java-540-   */
stream/JsonWriter.java-541-  public void flush() throws IOException {
stream/JsonWriter.java-542-    if (stackSize == 0) {
stream/JsonWriter.java-543-      throw new IllegalStateException("JsonWriter is closed.");
stream/JsonWriter.java-544-    }
stream/JsonWriter.java-545-    out.flush();
stream/JsonWriter.java-546-  }
5: * For primitive keys or when complex map key serialization is not enabled, this
31: * complex map key serialization is enabled is to encode maps as arrays of map
68:  final boolean complexMapKeySerialization;
71:      boolean complexMapKeySerialization) {
73:    this.complexMapKeySerialization = complexMapKeySerialization;
165:      if (!complexMapKeySerialization) {
199:          out.name(keyToString(keyElement));
206:    private String keyToString(JsonElement keyElement) {

~~~

#### 6. bash

~~~
cd /testbed/gson/src/test/java/com/google/gson && cat functional/ToNumberPolicyFunctionalTest.java internal/LazilyParsedNumberTest.java OverrideCoreTypeAdaptersTest.java | grep -v '^ \*'; sed -n 190,240p functional/PrimitiveTest.java; sed -n 1,75p functional/PrimitiveTest.java; grep -n "public void\|^import" functional/DefaultTypeAdaptersTest.java functional/MapTest.java| cut -c1-150; cd /testbed; git log --oneline -8 -- gson/src/main/java/com/google/gson/internal/LazilyParsedNumber.java; git log --stat --oneline -4 -- gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java; head -30 CHANGELOG.md
~~~

**Result 6**

~~~
exit code 0, 0.5s
/*

package com.google.gson.functional;

import java.lang.reflect.Type;
import java.math.BigDecimal;
import java.util.Arrays;
import java.util.Collection;
import java.util.LinkedList;
import java.util.List;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.ToNumberPolicy;
import com.google.gson.ToNumberStrategy;
import com.google.gson.internal.LazilyParsedNumber;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import junit.framework.TestCase;

public class ToNumberPolicyFunctionalTest extends TestCase {
  public void testDefault() {
    Gson gson = new Gson();
    assertEquals(null, gson.fromJson("null", Object.class));
    assertEquals(10D, gson.fromJson("10", Object.class));
    assertEquals(null, gson.fromJson("null", Number.class));
    assertEquals(new LazilyParsedNumber("10"), gson.fromJson("10", Number.class));
  }

  public void testAsDoubles() {
    Gson gson = new GsonBuilder()
        .setObjectToNumberStrategy(ToNumberPolicy.DOUBLE)
        .setNumberToNumberStrategy(ToNumberPolicy.DOUBLE)
        .create();
    assertEquals(null, gson.fromJson("null", Object.class));
    assertEquals(10.0, gson.fromJson("10", Object.class));
    assertEquals(null, gson.fromJson("null", Number.class));
    assertEquals(10.0, gson.fromJson("10", Number.class));
  }

  public void testAsLazilyParsedNumbers() {
    Gson gson = new GsonBuilder()
        .setObjectToNumberStrategy(ToNumberPolicy.LAZILY_PARSED_NUMBER)
        .setNumberToNumberStrategy(ToNumberPolicy.LAZILY_PARSED_NUMBER)
        .create();
    assertEquals(null, gson.fromJson("null", Object.class));
    assertEquals(new LazilyParsedNumber("10"), gson.fromJson("10", Object.class));
    assertEquals(null, gson.fromJson("null", Number.class));
    assertEquals(new LazilyParsedNumber("10"), gson.fromJson("10", Number.class));
  }

  public void testAsLongsOrDoubles() {
    Gson gson = new GsonBuilder()
        .setObjectToNumberStrategy(ToNumberPolicy.LONG_OR_DOUBLE)
        .setNumberToNumberStrategy(ToNumberPolicy.LONG_OR_DOUBLE)
        .create();
    assertEquals(null, gson.fromJson("null", Object.class));
    assertEquals(10L, gson.fromJson("10", Object.class));
    assertEquals(10.0, gson.fromJson("10.0", Object.class));
    assertEquals(null, gson.fromJson("null", Number.class));
    assertEquals(10L, gson.fromJson("10", Number.class));
    assertEquals(10.0, gson.fromJson("10.0", Number.class));
  }

  public void testAsBigDecimals() {
    Gson gson = new GsonBuilder()
        .setObjectToNumberStrategy(ToNumberPolicy.BIG_DECIMAL)
        .setNumberToNumberStrategy(ToNumberPolicy.BIG_DECIMAL)
        .create();
    assertEquals(null, gson.fromJson("null", Object.class));
    assertEquals(new BigDecimal("10"), gson.fromJson("10", Object.class));
    assertEquals(new BigDecimal("10.0"), gson.fromJson("10.0", Object.class));
    assertEquals(null, gson.fromJson("null", Number.class));
    assertEquals(new BigDecimal("10"), gson.fromJson("10", Number.class));
    assertEquals(new BigDecimal("10.0"), gson.fromJson("10.0", Number.class));
    assertEquals(new BigDecimal("3.141592653589793238462643383279"), gson.fromJson("3.141592653589793238462643383279", BigDecimal.class));
    assertEquals(new BigDecimal("1e400"), gson.fromJson("1e400", BigDecimal.class));
  }

  public void testAsListOfLongsOrDoubles() {
    Gson gson = new GsonBuilder()
        .setObjectToNumberStrategy(ToNumberPolicy.LONG_OR_DOUBLE)
        .setNumberToNumberStrategy(ToNumberPolicy.LONG_OR_DOUBLE)
        .create();
    List<Object> expected = new LinkedList<Object>();
    expected.add(null);
    expected.add(10L);
    expected.add(10.0);
    Type objectCollectionType = new TypeToken<Collection<Object>>() { }.getType();
    Collection<Object> objects = gson.fromJson("[null,10,10.0]", objectCollectionType);
    assertEquals(expected, objects);
    Type numberCollectionType = new TypeToken<Collection<Number>>() { }.getType();
    Collection<Object> numbers = gson.fromJson("[null,10,10.0]", numberCollectionType);
    assertEquals(expected, numbers);
  }

  public void testCustomStrategiesCannotAffectConcreteDeclaredNumbers() {
    ToNumberStrategy fail = new ToNumberStrategy() {
      @Override
      public Byte readNumber(JsonReader in) {
        throw new UnsupportedOperationException();
      }
    };
    Gson gson = new GsonBuilder()
        .setObjectToNumberStrategy(fail)
        .setNumberToNumberStrategy(fail)
        .create();
    List<Object> numbers = gson.fromJson("[null, 10, 20, 30]", new TypeToken<List<Byte>>() {}.getType());
    assertEquals(Arrays.asList(null, (byte) 10, (byte) 20, (byte) 30), numbers);
    try {
      gson.fromJson("[null, 10, 20, 30]", new TypeToken<List<Object>>() {}.getType());
      fail();
    } catch (UnsupportedOperationException ex) {
    }
    try {
      gson.fromJson("[null, 10, 20, 30]", new TypeToken<List<Number>>() {}.getType());
      fail();
    } catch (UnsupportedOperationException ex) {
    }
  }
}
/*
package com.google.gson.internal;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.math.BigDecimal;

import junit.framework.TestCase;

public class LazilyParsedNumberTest extends TestCase {
  public void testHashCode() {
    LazilyParsedNumber n1 = new LazilyParsedNumber("1");
    LazilyParsedNumber n1Another = new LazilyParsedNumber("1");
    assertEquals(n1.hashCode(), n1Another.hashCode());
  }

  public void testEquals() {
    LazilyParsedNumber n1 = new LazilyParsedNumber("1");
    LazilyParsedNumber n1Another = new LazilyParsedNumber("1");
    assertTrue(n1.equals(n1Another));
  }

  public void testJavaSerialization() throws IOException, ClassNotFoundException {
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    ObjectOutputStream objOut = new ObjectOutputStre
...[13205 characters omitted]...
serialization() throws Exception {
functional/DefaultTypeAdaptersTest.java:448:  public void testDateSerializationWithPattern() throws Exception {
functional/DefaultTypeAdaptersTest.java:457:  public void testDateDeserializationWithPattern() throws Exception {
functional/DefaultTypeAdaptersTest.java:468:  public void testDateSerializationWithPatternNotOverridenByTypeAdapter() throws Exception {
functional/DefaultTypeAdaptersTest.java:487:  public void testDateSerializationInCollection() throws Exception {
functional/DefaultTypeAdaptersTest.java:505:  public void testJsonPrimitiveSerialization() {
functional/DefaultTypeAdaptersTest.java:512:  public void testJsonPrimitiveDeserialization() {
functional/DefaultTypeAdaptersTest.java:523:  public void testJsonNullSerialization() {
functional/DefaultTypeAdaptersTest.java:528:  public void testNullJsonElementSerialization() {
functional/DefaultTypeAdaptersTest.java:533:  public void testJsonArraySerialization() {
functional/DefaultTypeAdaptersTest.java:541:  public void testJsonArrayDeserialization() {
functional/DefaultTypeAdaptersTest.java:552:  public void testJsonObjectSerialization() {
functional/DefaultTypeAdaptersTest.java:559:  public void testJsonObjectDeserialization() {
functional/DefaultTypeAdaptersTest.java:572:  public void testJsonNullDeserialization() {
functional/DefaultTypeAdaptersTest.java:577:  public void testJsonElementTypeMismatch() {
functional/DefaultTypeAdaptersTest.java:607:  public void testPropertiesSerialization() {
functional/DefaultTypeAdaptersTest.java:615:  public void testPropertiesDeserialization() {
functional/DefaultTypeAdaptersTest.java:621:  public void testTreeSetSerialization() {
functional/DefaultTypeAdaptersTest.java:628:  public void testTreeSetDeserialization() {
functional/DefaultTypeAdaptersTest.java:635:  public void testStringBuilderSerialization() {
functional/DefaultTypeAdaptersTest.java:641:  public void testStringBuilderDeserialization() {
functional/DefaultTypeAdaptersTest.java:646:  public void testStringBufferSerialization() {
functional/DefaultTypeAdaptersTest.java:652:  public void testStringBufferDeserialization() {
functional/DefaultTypeAdaptersTest.java:660:    public void write(JsonWriter out, Class value) throws IOException {
functional/DefaultTypeAdaptersTest.java:679:    @Override public void write(JsonWriter out, Number value) throws IOException {
functional/MapTest.java:19:import java.lang.reflect.Type;
functional/MapTest.java:20:import java.util.Collection;
functional/MapTest.java:21:import java.util.HashMap;
functional/MapTest.java:22:import java.util.LinkedHashMap;
functional/MapTest.java:23:import java.util.Map;
functional/MapTest.java:24:import java.util.SortedMap;
functional/MapTest.java:25:import java.util.TreeMap;
functional/MapTest.java:26:import java.util.concurrent.ConcurrentHashMap;
functional/MapTest.java:27:import java.util.concurrent.ConcurrentMap;
functional/MapTest.java:28:import java.util.concurrent.ConcurrentNavigableMap;
functional/MapTest.java:29:import java.util.concurrent.ConcurrentSkipListMap;
functional/MapTest.java:31:import com.google.gson.Gson;
functional/MapTest.java:32:import com.google.gson.GsonBuilder;
functional/MapTest.java:33:import com.google.gson.InstanceCreator;
functional/MapTest.java:34:import com.google.gson.JsonArray;
functional/MapTest.java:35:import com.google.gson.JsonElement;
functional/MapTest.java:36:import com.google.gson.JsonParseException;
functional/MapTest.java:37:import com.google.gson.JsonParser;
functional/MapTest.java:38:import com.google.gson.JsonPrimitive;
functional/MapTest.java:39:import com.google.gson.JsonSerializationContext;
functional/MapTest.java:40:import com.google.gson.JsonSerializer;
functional/MapTest.java:41:import com.google.gson.JsonSyntaxException;
functional/MapTest.java:42:import com.google.gson.common.TestTypes;
functional/MapTest.java:43:import com.google.gson.internal.$Gson$Types;
functional/MapTest.java:44:import com.google.gson.reflect.TypeToken;
functional/MapTest.java:46:import junit.framework.TestCase;
functional/MapTest.java:63:  public void testMapSerialization() {
functional/MapTest.java:73:  public void testMapDeserialization() {
functional/MapTest.java:82:  public void testRawMapSerialization() {
functional/MapTest.java:91:  public void testMapSerializationEmpty() {
functional/MapTest.java:98:  public void testMapDeserializationEmpty() {
functional/MapTest.java:104:  public void testMapSerializationWithNullValue() {
functional/MapTest.java:114:  public void testMapDeserializationWithNullValue() {
functional/MapTest.java:121:  public void testMapSerializationWithNullValueButSerializeNulls() {
functional/MapTest.java:131:  public void testMapSerializationWithNullKey() {
functional/MapTest.java:140:  public void testMapDeserializationWithNullKey() {
functional/MapTest.java:153:  public void testMapSerializationWithIntegerKeys() {
functional/MapTest.java:162:  public void testMapDeserializationWithIntegerKeys() {
functional/MapTest.java:170:  public void testMapDeserializationWithUnquotedIntegerKeys() {
functional/MapTest.java:178:  public void testMapDeserializationWithLongKeys() {
functional/MapTest.java:188:  public void testMapDeserializationWithUnquotedLongKeys() {
functional/MapTest.java:198:  public void testHashMapDeserialization() throws Exception {
functional/MapTest.java:206:  public void testSortedMap() throws Exception {
functional/MapTest.java:214:  public void testConcurrentMap() throws Exception {
functional/MapTest.java:224:  public void testConcurrentHashMap() throws Exception {
functional/MapTest.java:234:  public void testConcurrentNavigableMap() throws Exception {
functional/MapTest.java:244:  public void testConcurrentSkipListMap() throws Exception {
functional/MapTest.java:254:  public void testParameterizedMapSubclassSerialization() {
functional/MapTest.java:270:  public void testMapSubclassSerialization() {
functional/MapTest.java:277:  public void testMapStandardSubclassDeserialization() {
functional/MapTest.java:285:  public void testMapSubclassDeserialization() {
functional/MapTest.java:297:  public void testCustomSerializerForSpecificMapType() {
functional/MapTest.java:330:  public void testMapSerializationWithNullValues() {
functional/MapTest.java:342:  public void testMapSerializationWithNullValuesSerialized() {
functional/MapTest.java:352:  public void testMapSerializationWithWildcardValues() {
functional/MapTest.java:363:  public void testMapDeserializationWithWildcardValues() {
functional/MapTest.java:381:  public void testMapOfMapSerialization() {
functional/MapTest.java:396:  public void testMapOfMapDeserialization() {
functional/MapTest.java:408:  public void testMapWithQuotes() {
functional/MapTest.java:418:  public void testWriteMapsWithEmptyStringKey() {
functional/MapTest.java:425:  public void testReadMapsWithEmptyStringKey() {
functional/MapTest.java:433:  public void testSerializeMaps() {
functional/MapTest.java:516:  public void testGeneralMapField() throws Exception {
functional/MapTest.java:532:  public void testComplexKeysSerialization() {
functional/MapTest.java:541:  public void testComplexKeysDeserialization() {
functional/MapTest.java:550:  public void testStringKeyDeserialization() {
functional/MapTest.java:558:  public void testNumberKeyDeserialization() {
functional/MapTest.java:566:  public void testBooleanKeyDeserialization() {
functional/MapTest.java:574:  public void testMapDeserializationWithDuplicateKeys() {
functional/MapTest.java:582:  public void testSerializeMapOfMaps() {
functional/MapTest.java:591:  public void testDeerializeMapOfMaps() {
functional/MapTest.java:607:  public void testMapNamePromotionWithJsonElementReader() {
e6fae590 Prevent Java deserialization of internal classes (#1991)
96b2ada7 incorporated code review feedback: optimized LazilyParsedNumber.equals/hashcode() by utilizing the fact that value is never passed as null.
3aec1732 small reformatting
3daf5859 Implemented equals and hashcode for LazilyParsedNumber to fix https://github.com/google/gson/issues/627
3f4bc4cd Remove unused import
e4508227 Added test to use BigDecimal to parse number when requesting it as a long.
26016ca6 removed eclipse warnings, unused fields. Made inner classes static where possible.
1a4f6903 Regretfully enable serialization for StringMap and LazilyParsedNumber.
b4dab86b Make default adapters stricter; improve exception messages (#2000)
 gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
fe30b852 Support arbitrary Number implementation for Object and Number deserialization (#1290)
 .../gson/internal/bind/NumberTypeAdapter.java      | 82 ++++++++++++++++++++++
 1 file changed, 82 insertions(+)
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

~~~

#### 7. bash

~~~
cd /testbed/gson/src/test/java/com/google/gson && tail -30 functional/PrimitiveTest.java; sed -n 185,235p functional/PrimitiveTest.java; sed -n 17,50p functional/PrimitiveTest.java; sed -n 345,380p functional/MapTest.java; tail -30 functional/MapTest.java; grep -n "public void\|^import" functional/MapAsArrayTypeAdapterTest.java functional/JsonTreeTest.java; grep -n "Number.class" functional/TypeHierarchyAdapterTest.java functional/CustomTypeAdaptersTest.java
~~~

**Result 7**

~~~
exit code 1, 0.4s
    float actual = gson.fromJson(json, float.class);
    assertEquals(-0.0f, actual);
  }

  public void testDeserializingBigDecimalAsDouble() {
    String json = "-122.08e-2132332";
    double actual = gson.fromJson(json, double.class);
    assertEquals(-0.0d, actual);
  }

  public void testDeserializingBigDecimalAsBigIntegerFails() {
    try {
      gson.fromJson("-122.08e-213", BigInteger.class);
      fail();
    } catch (JsonSyntaxException expected) {
    }
  }

  public void testDeserializingBigIntegerAsBigDecimal() {
    BigDecimal actual =
      gson.fromJson("12121211243123245845384534687435634558945453489543985435", BigDecimal.class);
    assertEquals("12121211243123245845384534687435634558945453489543985435", actual.toPlainString());
  }

  public void testStringsAsBooleans() {
    String json = "['true', 'false', 'TRUE', 'yes', '1']";
    assertEquals(Arrays.asList(true, false, true, false, false),
        gson.<List<Boolean>>fromJson(json, new TypeToken<List<Boolean>>() {}.getType()));
  }
}
    assertEquals(false, value);
    value = gson.fromJson("true", boolean.class);
    assertEquals(true, value);
  }

  public void testPrimitiveBooleanAutoboxedInASingleElementArraySerialization() {
    boolean target[] = {false};
    assertEquals("[false]", gson.toJson(target));
    assertEquals("[false]", gson.toJson(target, boolean[].class));
    assertEquals("[false]", gson.toJson(target, Boolean[].class));
  }

  public void testNumberSerialization() {
    Number expected = 1L;
    String json = gson.toJson(expected);
    assertEquals(expected.toString(), json);

    json = gson.toJson(expected, Number.class);
    assertEquals(expected.toString(), json);
  }

  public void testNumberDeserialization() {
    String json = "1";
    Number expected = Integer.valueOf(json);
    Number actual = gson.fromJson(json, Number.class);
    assertEquals(expected.intValue(), actual.intValue());

    json = String.valueOf(Long.MAX_VALUE);
    expected = Long.valueOf(json);
    actual = gson.fromJson(json, Number.class);
    assertEquals(expected.longValue(), actual.longValue());

    json = "1.0";
    actual = gson.fromJson(json, Number.class);
    assertEquals(1L, actual.longValue());
  }

  public void testNumberAsStringDeserialization() {
    Number value = gson.fromJson("\"18\"", Number.class);
    assertEquals(18, value.intValue());
  }

  public void testPrimitiveDoubleAutoboxedSerialization() {
    assertEquals("-122.08234335", gson.toJson(-122.08234335D));
    assertEquals("122.08112002", gson.toJson(122.08112002D));
  }

  public void testPrimitiveDoubleAutoboxedDeserialization() {
    double actual = gson.fromJson("-122.08858585", double.class);
    assertEquals(-122.08858585D, actual);

package com.google.gson.functional;

import static org.junit.Assert.assertArrayEquals;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSyntaxException;
import com.google.gson.LongSerializationPolicy;
import com.google.gson.reflect.TypeToken;
import java.io.Serializable;
import java.io.StringReader;
import java.math.BigDecimal;
import java.math.BigInteger;
import java.util.Arrays;
import java.util.List;
import junit.framework.TestCase;

/**
 * Functional tests for Json primitive values: integers, and floating point numbers.
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public class PrimitiveTest extends TestCase {
  private Gson gson;

  @Override
  protected void setUp() throws Exception {
    super.setUp();
    gson = new Gson();
  }

  public void testPrimitiveIntegerAutoboxedSerialization() {
    target.map.put("name1", null);
    target.map.put("name2", "value2");
    String json = gson.toJson(target);
    assertTrue(json.contains("name1"));
    assertTrue(json.contains("name2"));
  }

  public void testMapSerializationWithWildcardValues() {
    Map<String, ? extends Collection<? extends Integer>> map =
        new LinkedHashMap<String, Collection<Integer>>();
    map.put("test", null);
    Type typeOfMap =
        new TypeToken<Map<String, ? extends Collection<? extends Integer>>>() {}.getType();
    String json = gson.toJson(map, typeOfMap);

    assertEquals("{}", json);
  }

  public void testMapDeserializationWithWildcardValues() {
    Type typeOfMap = new TypeToken<Map<String, ? extends Long>>() {}.getType();
    Map<String, ? extends Long> map = gson.fromJson("{\"test\":123}", typeOfMap);
    assertEquals(1, map.size());
    assertEquals(Long.valueOf(123L), map.get("test"));
  }


  private static class MyMap extends LinkedHashMap<String, String> {
    private static final long serialVersionUID = 1L;

    @SuppressWarnings("unused")
    int foo = 10;
  }

  /**
   * From bug report http://code.google.com/p/google-gson/issues/detail?id=95
   */
      return o instanceof Point && x == ((Point) o).x && y == ((Point) o).y;
    }

    @Override public int hashCode() {
      return x * 37 + y;
    }

    @Override public String toString() {
      return x + "," + y;
    }
  }

  static final class MapClass {
    private final Map<String, TestTypes.Base> bases = new HashMap<String, TestTypes.Base>();
    private final Map<String, TestTypes.Sub> subs = new HashMap<String, TestTypes.Sub>();

    public final void addBase(String name, TestTypes.Base value) {
      bases.put(name, value);
    }

    public final void addSub(String name, TestTypes.Sub value) {
      subs.put(name, value);
    }
  }

  static final class MapWithGeneralMapParameters {
    @SuppressWarnings({"rawtypes", "unchecked"})
    final Map<String, Object> map = new LinkedHashMap();
  }
}
functional/MapAsArrayTypeAdapterTest.java:19:import com.google.gson.Gson;
functional/MapAsArrayTypeAdapterTest.java:20:import com.google.gson.GsonBuilder;
functional/MapAsArrayTypeAdapterTest.java:21:import com.google.gson.JsonSyntaxException;
functional/MapAsArrayTypeAdapterTest.java:22:import com.google.gson.reflect.TypeToken;
functional/MapAsArrayTypeAdapterTest.java:23:import java.lang.reflect.Type;
functional/MapAsArrayTypeAdapterTest.java:24:import java.util.HashMap;
functional/MapAsArrayTypeAdapterTest.java:25:import java.util.LinkedHashMap;
functional/MapAsArrayTypeAdapterTest.java:26:import java.util.Map;
functional/MapAsArrayTypeAdapterTest.java:27:import junit.framework.TestCase;
functional/MapAsArrayTypeAdapterTest.java:31:  public void testSerializeComplexMapWithTypeAdapter() {
functional/MapAsArrayTypeAdapterTest.java:56:  public void disabled_testTwoTypesCollapseToOneSerialize() {
functional/MapAsArrayTypeAdapterTest.java:71:  public void testTwoTypesCollapseToOneDeserialize() {
functional/MapAsArrayTypeAdapterTest.java:84:  public void testMultipleEnableComplexKeyRegistrationHasNoEffect() throws Exception {
functional/MapAsArrayTypeAdapterTest.java:99:  public void testMapWithTypeVariableSerialization() {
functional/MapAsArrayTypeAdapterTest.java:108:  public void testMapWithTypeVariableDeserialization() {
functional/JsonTreeTest.java:3:import com.google.gson.Gson;
functional/JsonTreeTest.java:4:import com.google.gson.JsonElement;
functional/JsonTreeTest.java:5:import com.google.gson.JsonObject;
functional/JsonTreeTest.java:6:import com.google.gson.JsonPrimitive;
functional/JsonTreeTest.java:7:import com.google.gson.common.TestTypes.BagOfPrimitives;
functional/JsonTreeTest.java:8:import java.util.Map;
functional/JsonTreeTest.java:9:import java.util.Map.Entry;
functional/JsonTreeTest.java:10:import java.util.Set;
functional/JsonTreeTest.java:11:import junit.framework.TestCase;
functional/JsonTreeTest.java:29:  public void testToJsonTree() {
functional/JsonTreeTest.java:42:  public void testToJsonTreeObjectType() {
functional/JsonTreeTest.java:55:  public void testJsonTreeToString() {
functional/JsonTreeTest.java:63:  public void testJsonTreeNull() {

~~~

**Assistant**

~~~
Tests first: the issue's scenario, direct and nested forms, and what must stay unchanged.
~~~

#### 8. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/PrimitiveTest.java",
 "old": "    assertEquals(18, value.intValue());\n  }\n",
 "new": "    assertEquals(18, value.intValue());\n  }\n\n  public void testLazilyParsedNumberSerialization() {\n    for (String number : new String[] {\"2\", \"-1.50\", \"1e400\", \"3.141592653589793238462643383279\"}) {\n      LazilyParsedNumber target = new LazilyParsedNumber(number);\n      assertEquals(number, gson.toJson(target));\n      assertEquals(number, gson.toJson(target, LazilyParsedNumber.class));\n      assertEquals(number, gson.toJson(target, Number.class));\n      assertEquals(number, gson.toJson(target, Object.class));\n      assertEquals(\"[\" + number + \"]\", gson.toJson(new LazilyParsedNumber[] {target}));\n      assertEquals(\"[\" + number + \"]\", gson.toJson(new Object[] {target}));\n      assertEquals(\"[\" + number + \"]\", gson.toJson(Arrays.asList(target)));\n    }\n    assertEquals(\"null\", gson.toJson(null, LazilyParsedNumber.class));\n    assertEquals(new JsonPrimitive(2), gson.toJsonTree(new LazilyParsedNumber(\"2\")));\n  }\n\n  public void testLazilyParsedNumberDeserialization() {\n    assertEquals(new LazilyParsedNumber(\"1.50\"), gson.fromJson(\"1.50\", LazilyParsedNumber.class));\n    assertEquals(new LazilyParsedNumber(\"18\"), gson.fromJson(\"\\\"18\\\"\", LazilyParsedNumber.class));\n    assertNull(gson.fromJson(\"null\", LazilyParsedNumber.class));\n    for (String json : new String[] {\"[1]\", \"{\\\"value\\\":\\\"2\\\"}\", \"true\"}) {\n      try {\n        gson.fromJson(json, LazilyParsedNumber.class);\n        fail();\n      } catch (JsonSyntaxException expected) {\n      }\n    }\n  }\n\n  public void testLazilyParsedNumberDeserializationIgnoresNumberStrategy() {\n    Gson gson = new GsonBuilder().setNumberToNumberStrategy(ToNumberPolicy.DOUBLE).create();\n    LazilyParsedNumber actual = gson.fromJson(\"10\", LazilyParsedNumber.class);\n    assertEquals(new LazilyParsedNumber(\"10\"), actual);\n    assertEquals(\"10\", gson.toJson(actual));\n  }\n\n  private static class ClassWithNumber {\n    Number number;\n  }\n\n  public void testNumberFieldRoundTrip() {\n    String json = \"{\\\"number\\\":2}\";\n    assertEquals(json, gson.toJson(gson.fromJson(json, ClassWithNumber.class)));\n  }\n\n  public void testCustomNumberSerializerIsUsedForParsedNumberField() {\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapter(Number.class, new JsonSerializer<Number>() {\n          @Override public JsonElement serialize(Number src, Type type, JsonSerializationContext context) {\n            return new JsonPrimitive(\"custom-\" + src);\n          }\n        })\n        .create();\n    ClassWithNumber target = gson.fromJson(\"{\\\"number\\\":2}\", ClassWithNumber.class);\n    assertEquals(\"{\\\"number\\\":\\\"custom-2\\\"}\", gson.toJson(target));\n  }\n\n  public void testCustomLazilyParsedNumberSerializer() {\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapter(LazilyParsedNumber.class, new JsonSerializer<LazilyParsedNumber>() {\n          @Override public JsonElement serialize(LazilyParsedNumber src, Type type, JsonSerializationContext context) {\n            return new JsonPrimitive(\"custom-\" + src);\n          }\n        })\n        .create();\n    assertEquals(\"\\\"custom-2\\\"\", gson.toJson(new LazilyParsedNumber(\"2\")));\n  }\n"
}
~~~

**Result 8**

~~~
Edited gson/src/test/java/com/google/gson/functional/PrimitiveTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/PrimitiveTest.java",
 "old": "import com.google.gson.JsonPrimitive;\nimport com.google.gson.JsonSyntaxException;\nimport com.google.gson.LongSerializationPolicy;\nimport com.google.gson.reflect.TypeToken;\nimport java.io.Serializable;\nimport java.io.StringReader;\n",
 "new": "import com.google.gson.JsonElement;\nimport com.google.gson.JsonPrimitive;\nimport com.google.gson.JsonSerializationContext;\nimport com.google.gson.JsonSerializer;\nimport com.google.gson.JsonSyntaxException;\nimport com.google.gson.LongSerializationPolicy;\nimport com.google.gson.ToNumberPolicy;\nimport com.google.gson.internal.LazilyParsedNumber;\nimport com.google.gson.reflect.TypeToken;\nimport java.io.Serializable;\nimport java.io.StringReader;\nimport java.lang.reflect.Type;\n"
}
~~~

**Result 9**

~~~
Edited gson/src/test/java/com/google/gson/functional/PrimitiveTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/MapTest.java",
 "old": "    assertEquals(Long.valueOf(123L), map.get(\"test\"));\n  }\n\n",
 "new": "    assertEquals(Long.valueOf(123L), map.get(\"test\"));\n  }\n\n  /** From issue: numbers obtained from a JsonElement were serialized as {\"value\":\"2\"} */\n  public void testMapSerializationWithNumbersFromJsonElement() {\n    String json = \"{\\\"class\\\":\\\"Setting\\\",\\\"event\\\":4,\\\"severity\\\":2,\\\"notify\\\":true,\\\"sound\\\":false,\"\n        + \"\\\"feeds\\\":[{\\\"code\\\":\\\"USGS\\\",\\\"language\\\":\\\"eng\\\"}]}\";\n    MapWithGeneralMapParameters target = new MapWithGeneralMapParameters();\n    for (Map.Entry<String, JsonElement> entry : JsonParser.parseString(json).getAsJsonObject().entrySet()) {\n      if (entry.getValue().isJsonPrimitive()) {\n        JsonPrimitive primitive = entry.getValue().getAsJsonPrimitive();\n        if (primitive.isBoolean()) {\n          target.map.put(entry.getKey(), primitive.getAsBoolean());\n        } else if (primitive.isNumber()) {\n          target.map.put(entry.getKey(), primitive.getAsNumber());\n        }\n      }\n    }\n    String expected = \"{\\\"map\\\":{\\\"event\\\":4,\\\"severity\\\":2,\\\"notify\\\":true,\\\"sound\\\":false}}\";\n    assertEquals(expected, gson.toJson(target));\n    assertEquals(expected, gson.toJsonTree(target).toString());\n  }\n\n  public void testComplexMapKeySerializationWithParsedNumberKey() {\n    Gson gson = new GsonBuilder().enableComplexMapKeySerialization().create();\n    Map<Object, Object> map = new LinkedHashMap<Object, Object>();\n    map.put(new JsonPrimitive(\"5\").getAsNumber(), \"a\");\n    assertEquals(\"{\\\"5\\\":\\\"a\\\"}\",\n        gson.toJson(map, new TypeToken<Map<Object, Object>>() {}.getType()));\n  }\n\n"
}
~~~

**Result 10**

~~~
Edited gson/src/test/java/com/google/gson/functional/MapTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am -DfailIfNoTests=false test -Dtest='PrimitiveTest,MapTest' 2>&1 | grep -v \"^\\s*at \" | head -60; sed -n 17,40p gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 31.5s
 [proguard] ProGuard, version 7.2.0-beta4
[ERROR] Tests run: 108, Failures: 1, Errors: 2, Skipped: 0, Time elapsed: 0.316 s <<< FAILURE! - in com.google.gson.functional.PrimitiveTest
[ERROR] com.google.gson.functional.PrimitiveTest.testLazilyParsedNumberDeserialization  Time elapsed: 0.024 s  <<< ERROR!
com.google.gson.JsonSyntaxException: java.lang.IllegalStateException: Expected BEGIN_OBJECT but was NUMBER at line 1 column 1 path $
Caused by: java.lang.IllegalStateException: Expected BEGIN_OBJECT but was NUMBER at line 1 column 1 path $

[ERROR] com.google.gson.functional.PrimitiveTest.testLazilyParsedNumberSerialization  Time elapsed: 0.003 s  <<< FAILURE!
junit.framework.ComparisonFailure: expected:<[2]> but was:<[{"value":"2"}]>

[ERROR] com.google.gson.functional.PrimitiveTest.testLazilyParsedNumberDeserializationIgnoresNumberStrategy  Time elapsed: 0 s  <<< ERROR!
com.google.gson.JsonSyntaxException: java.lang.IllegalStateException: Expected BEGIN_OBJECT but was NUMBER at line 1 column 3 path $
Caused by: java.lang.IllegalStateException: Expected BEGIN_OBJECT but was NUMBER at line 1 column 3 path $

[ERROR] Tests run: 50, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.055 s <<< FAILURE! - in com.google.gson.functional.MapTest
[ERROR] com.google.gson.functional.MapTest.testComplexMapKeySerializationWithParsedNumberKey  Time elapsed: 0 s  <<< FAILURE!
junit.framework.ComparisonFailure: expected:<[{"5":"a"}]> but was:<[[[{"value":"5"},"a"]]]>

[ERROR] com.google.gson.functional.MapTest.testMapSerializationWithNumbersFromJsonElement  Time elapsed: 0.013 s  <<< FAILURE!
junit.framework.ComparisonFailure: expected:<{"map":{"event":[4,"severity":2],"notify":true,"soun...> but was:<{"map":{"event":[{"value":"4"},"severity":{"value":"2"}],"notify":true,"soun...>

[ERROR] Failures:
[ERROR]   MapTest.testComplexMapKeySerializationWithParsedNumberKey:394 expected:<[{"5":"a"}]> but was:<[[[{"value":"5"},"a"]]]>
[ERROR]   MapTest.testMapSerializationWithNumbersFromJsonElement:386 expected:<{"map":{"event":[4,"severity":2],"notify":true,"soun...> but was:<{"map":{"event":[{"value":"4"},"severity":{"value":"2"}],"notify":true,"soun...>
[ERROR]   PrimitiveTest.testLazilyParsedNumberSerialization:236 expected:<[2]> but was:<[{"value":"2"}]>
[ERROR] Errors:
[ERROR]   PrimitiveTest.testLazilyParsedNumberDeserialization:249 ? JsonSyntax java.lang...
[ERROR]   PrimitiveTest.testLazilyParsedNumberDeserializationIgnoresNumberStrategy:263 ? JsonSyntax
[ERROR] Tests run: 158, Failures: 3, Errors: 2, Skipped: 0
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
package com.google.gson.internal.bind;

import com.google.gson.Gson;
import com.google.gson.JsonSyntaxException;
import com.google.gson.ToNumberStrategy;
import com.google.gson.ToNumberPolicy;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonToken;
import com.google.gson.stream.JsonWriter;

import java.io.IOException;

/**
 * Type adapter for {@link Number}.
 */
public final class NumberTypeAdapter extends TypeAdapter<Number> {
  /**
   * Gson default factory using {@link ToNumberPolicy#LAZILY_PARSED_NUMBER}.
   */
  private static final TypeAdapterFactory LAZILY_PARSED_NUMBER_FACTORY = newFactory(ToNumberPolicy.LAZILY_PARSED_NUMBER);


~~~

**Assistant**

~~~
These fail for the issue's reason. The custom `Number` serializer test already passes, so the fix has to keep that behaviour.
~~~

#### 12. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java",
 "old": "        return type.getRawType() == Number.class ? (TypeAdapter<T>) adapter : null;\n      }\n    };\n  }\n",
 "new": "        Class<? super T> rawType = type.getRawType();\n        if (rawType == Number.class) {\n          return (TypeAdapter<T>) adapter;\n        }\n        if (rawType == LazilyParsedNumber.class) {\n          return (TypeAdapter<T>) newLazilyParsedNumberAdapter(gson.getAdapter(Number.class));\n        }\n        return null;\n      }\n    };\n  }\n\n  /**\n   * Creates the adapter for {@link LazilyParsedNumber}, the internal class which represents a\n   * {@link Number} whose concrete type is not known. Because users only see it as {@code Number},\n   * it is written by the adapter for {@code Number}, which might be a user-defined one.\n   */\n  private static TypeAdapter<LazilyParsedNumber> newLazilyParsedNumberAdapter(\n      final TypeAdapter<Number> numberAdapter) {\n    return new TypeAdapter<LazilyParsedNumber>() {\n      // Independent of the configured ToNumberStrategy, which might create other Number types\n      private final NumberTypeAdapter reader = new NumberTypeAdapter(ToNumberPolicy.LAZILY_PARSED_NUMBER);\n\n      @Override public LazilyParsedNumber read(JsonReader in) throws IOException {\n        return (LazilyParsedNumber) reader.read(in);\n      }\n\n      @Override public void write(JsonWriter out, LazilyParsedNumber value) throws IOException {\n        numberAdapter.write(out, value);\n      }\n    };\n  }\n"
}
~~~

**Result 12**

~~~
Edited gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java",
 "old": "import com.google.gson.TypeAdapterFactory;\n",
 "new": "import com.google.gson.TypeAdapterFactory;\nimport com.google.gson.internal.LazilyParsedNumber;\n"
}
~~~

**Result 13**

~~~
Edited gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java",
 "old": " * Type adapter for {@link Number}.\n",
 "new": " * Type adapter for {@link Number}. The factory also supports {@link LazilyParsedNumber}.\n"
}
~~~

**Result 14**

~~~
Edited gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am -DfailIfNoTests=false test 2>&1 | grep -v \"^\\s*at \" | tail -40; grep -h \"tests=\" gson/target/surefire-reports/*.xml | grep -o ' tests=\"[0-9]*\"' | tr -dc '0-9\\n' | paste -sd+ | bc; git status --short",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 29.7s
 [proguard] ProGuard, version 7.2.0-beta4
/usr/bin/bash: line 1: bc: command not found
 M gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java
 M gson/src/test/java/com/google/gson/functional/MapTest.java
 M gson/src/test/java/com/google/gson/functional/PrimitiveTest.java

~~~

**Assistant**

~~~
`LazilyParsedNumber` values now serialise as plain JSON numbers, so the issue's example gives `"severity": 2` instead of `"severity": {"value": "2"}`. The full `gson` module test suite passes, including the new tests.

**Cause:** Gson had an adapter for `Number` but none for its own `LazilyParsedNumber` class. In a `Map<String, Object>` the value's actual class decides the adapter, so Gson fell back to writing the object's fields.

**Fix:** it is all in `NumberTypeAdapter.java`, whose factory now also handles `LazilyParsedNumber`:
- **Writing** goes through whatever adapter is in use for `Number`. If you registered your own `Number` serializer, parsed numbers in `Number` fields still use it. A separate built-in adapter would have bypassed it.
- **Reading** into `LazilyParsedNumber` directly now accepts numbers, numeric strings and `null`, whatever number strategy is configured. Anything else throws `JsonSyntaxException`.

**Behaviour changes to know about:**
- The old `{"value":"2"}` form can no longer be read back as a `LazilyParsedNumber`, which matters if you have stored JSON written that way.
- If a custom `Number` serializer passes the value back to `context.serialize(src)`, it will now recurse endlessly on parsed numbers. Before, it produced the `{"value": ...}` object.

**Tests:** I added cases to `PrimitiveTest` and `MapTest`. They cover the issue's JSON in a map, arrays and lists, complex map keys, reading, and custom serializers.
~~~

Session completed.
