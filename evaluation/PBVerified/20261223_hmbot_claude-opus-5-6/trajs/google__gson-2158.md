# google__gson-2158

Local evaluation result: resolved.

Submitted patch SHA-256: `ff4d5ea0185a7d6d34206d4cc082787a41e6c4aa0adae2664315127942a3e30c`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short && sed -n 60,480p gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java; grep -rn "TypeAdapter<Number>\|JsonWriter.*value(float\|value(Number\|value(double\|value(long" --include=*.java .
~~~

**Result 1**

~~~
exit code 0, 0.3s
924c496b Bump maven-resources-plugin from 3.2.0 to 3.3.0 (#2157)
503c20bb Rename ReflectiveTypeAdapterFactory field inclusion check method (#2121)
01062473 Bump maven-deploy-plugin from 3.0.0-M2 to 3.0.0 (#2148)
eeba71c5 Upgrade to oss-parent 9 (#2149)
2eb37589 Fix RuntimeTypeAdapterFactory (#2139)
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicIntegerArray;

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
        throw new JsonSyntaxException("Lossy conversion from " + intValue + " to short; at path " + in.getPreviousPath());
      }
      return (short) intValue;
    }
    @Override
    public void write(JsonWriter out, Number value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapterFactory SHORT_FACTORY
      = newFactory(short.class, Short.class, SHORT);

  public static final TypeAdapter<Number> INTEGER = new TypeAdapter<Number>() {
    @Override
    public Number read(JsonReader in) t
...[1778 characters omitted]...
der in) throws IOException {
        List<Integer> list = new ArrayList<>();
        in.beginArray();
        while (in.hasNext()) {
          try {
            int integer = in.nextInt();
            list.add(integer);
          } catch (NumberFormatException e) {
            throw new JsonSyntaxException(e);
          }
        }
        in.endArray();
        int length = list.size();
        AtomicIntegerArray array = new AtomicIntegerArray(length);
        for (int i = 0; i < length; ++i) {
          array.set(i, list.get(i));
        }
        return array;
    }
    @Override public void write(JsonWriter out, AtomicIntegerArray value) throws IOException {
      out.beginArray();
      for (int i = 0, length = value.length(); i < length; i++) {
        out.value(value.get(i));
      }
      out.endArray();
    }
  }.nullSafe();
  public static final TypeAdapterFactory ATOMIC_INTEGER_ARRAY_FACTORY =
      newFactory(AtomicIntegerArray.class, TypeAdapters.ATOMIC_INTEGER_ARRAY);

  public static final TypeAdapter<Number> LONG = new TypeAdapter<Number>() {
    @Override
    public Number read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      try {
        return in.nextLong();
      } catch (NumberFormatException e) {
        throw new JsonSyntaxException(e);
      }
    }
    @Override
    public void write(JsonWriter out, Number value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapter<Number> FLOAT = new TypeAdapter<Number>() {
    @Override
    public Number read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      return (float) in.nextDouble();
    }
    @Override
    public void write(JsonWriter out, Number value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapter<Number> DOUBLE = new TypeAdapter<Number>() {
    @Override
    public Number read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      return in.nextDouble();
    }
    @Override
    public void write(JsonWriter out, Number value) throws IOException {
      out.value(value);
    }
  };

  public static final TypeAdapter<Character> CHARACTER = new TypeAdapter<Character>() {
    @Override
    public Character read(JsonReader in) throws IOException {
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

  public static final TypeAdapter<LazilyParsedNumber> LAZILY_PARSED_NUMBER = new TypeAdapter<LazilyParsedNumber>() {
    // Normally users should not be able to access and deserialize LazilyParsedNumber because
    // it is an internal type, but implement this nonetheless in case there are legit corner
    // cases where this is possible
    @Override public LazilyParsedNumber read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      return new LazilyParsedNumber(in.nextString());
    }

    @Override public void write(JsonWriter out, LazilyParsedNumber value) throws IOException {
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
    public StringBuffer read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
./gson/src/main/java/com/google/gson/Gson.java:284:    TypeAdapter<Number> longAdapter = longAdapter(longSerializationPolicy);
./gson/src/main/java/com/google/gson/Gson.java:382:  private TypeAdapter<Number> doubleAdapter(boolean serializeSpecialFloatingPointValues) {
./gson/src/main/java/com/google/gson/Gson.java:386:    return new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/Gson.java:406:  private TypeAdapter<Number> floatAdapter(boolean serializeSpecialFloatingPointValues) {
./gson/src/main/java/com/google/gson/Gson.java:410:    return new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/Gson.java:438:  private static TypeAdapter<Number> longAdapter(LongSerializationPolicy longSerializationPolicy) {
./gson/src/main/java/com/google/gson/Gson.java:442:    return new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/Gson.java:460:  private static TypeAdapter<AtomicLong> atomicLongAdapter(final TypeAdapter<Number> longAdapter) {
./gson/src/main/java/com/google/gson/Gson.java:472:  private static TypeAdapter<AtomicLongArray> atomicLongArrayAdapter(final TypeAdapter<Number> longAdapter) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:175:  public static final TypeAdapter<Number> BYTE = new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:204:  public static final TypeAdapter<Number> SHORT = new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:233:  public static final TypeAdapter<Number> INTEGER = new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:311:  public static final TypeAdapter<Number> LONG = new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:330:  public static final TypeAdapter<Number> FLOAT = new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:345:  public static final TypeAdapter<Number> DOUBLE = new TypeAdapter<Number>() {
./gson/src/main/java/com/google/gson/internal/bind/NumberTypeAdapter.java:35:public final class NumberTypeAdapter extends TypeAdapter<Number> {
./gson/src/main/java/com/google/gson/internal/bind/JsonTreeWriter.java:173:  @Override public JsonWriter value(float value) throws IOException {
./gson/src/main/java/com/google/gson/internal/bind/JsonTreeWriter.java:181:  @Override public JsonWriter value(double value) throws IOException {
./gson/src/main/java/com/google/gson/internal/bind/JsonTreeWriter.java:189:  @Override public JsonWriter value(long value) throws IOException {
./gson/src/main/java/com/google/gson/internal/bind/JsonTreeWriter.java:194:  @Override public JsonWriter value(Number value) throws IOException {
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:503:  public JsonWriter value(float value) throws IOException {
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:522:  public JsonWriter value(double value) throws IOException {
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:537:  public JsonWriter value(long value) throws IOException {
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:566:  public JsonWriter value(Number value) throws IOException {
./gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:674:  static class NumberAsStringAdapter extends TypeAdapter<Number> {

~~~

#### 2. bash

~~~
cd /testbed && sed -n 320,470p gson/src/main/java/com/google/gson/Gson.java; sed -n 415,600p gson/src/main/java/com/google/gson/stream/JsonWriter.java; sed -n 1,260p gson/src/main/java/com/google/gson/internal/bind/JsonTreeWriter.java
~~~

**Result 2**

~~~
exit code 0, 0.2s
    factories.add(TypeAdapters.CLASS_FACTORY);

    // type adapters for composite and user-defined types
    factories.add(new CollectionTypeAdapterFactory(constructorConstructor));
    factories.add(new MapTypeAdapterFactory(constructorConstructor, complexMapKeySerialization));
    this.jsonAdapterFactory = new JsonAdapterAnnotationTypeAdapterFactory(constructorConstructor);
    factories.add(jsonAdapterFactory);
    factories.add(TypeAdapters.ENUM_FACTORY);
    factories.add(new ReflectiveTypeAdapterFactory(
        constructorConstructor, fieldNamingStrategy, excluder, jsonAdapterFactory, reflectionFilters));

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
        longAdapter.write(out, value.get());
      }
      @Override public AtomicLong read(JsonReader in) throws IOException {
        Number value = longAdapter.read(in);
        return new AtomicLong(value.longValue());
      }
    }.nullSafe();
  }
   * Encodes {@code value}.
   *
   * @param value the literal string value, or null to encode a null literal.
   * @return this writer.
   */
  public JsonWriter value(String value) throws IOException {
    if (value == null) {
      return nullValue();
    }
    writeDeferredName();
    beforeValue();
    string(value);
    return this;
  }

  /**
   * Writes {@code value} directly to the writer without quoting or
   * escaping.
   *
   * @param value the literal string value, or null to encode a null literal.
   * @return this writer.
   */
  public JsonWriter jsonValue(String value) throws IOException {
    if (value == null) {
      return nullValue();
    }
    writeDeferredName();
    beforeValue();
    out.append(value);
    return this;
  }

  /**
   * Encodes {@code null}.
   *
   * @return this writer.
   */
  public JsonWriter nullValue() throws IOException {
    if (deferredName != null) {
      if (serializeNulls) {
        writeDeferredName();
      } else {
        deferredName = null;
        return this; // skip the name and the value
      }
    }
    beforeValue();
    out.write("null");

...[883 characters omitted]...
link
   *     #setLenient(boolean) lenient}.
   */
  public JsonWriter value(float value) throws IOException {
    writeDeferredName();
    if (!lenient && (Float.isNaN(value) || Float.isInfinite(value))) {
      throw new IllegalArgumentException("Numeric values must be finite, but was " + value);
    }
    beforeValue();
    out.append(Float.toString(value));
    return this;
  }

  /**
   * Encodes {@code value}.
   *
   * @param value a finite value, or if {@link #setLenient(boolean) lenient},
   *     also {@link Double#isNaN() NaN} or {@link Double#isInfinite() infinity}.
   * @return this writer.
   * @throws IllegalArgumentException if the value is NaN or Infinity and this writer is
   *     not {@link #setLenient(boolean) lenient}.
   */
  public JsonWriter value(double value) throws IOException {
    writeDeferredName();
    if (!lenient && (Double.isNaN(value) || Double.isInfinite(value))) {
      throw new IllegalArgumentException("Numeric values must be finite, but was " + value);
    }
    beforeValue();
    out.append(Double.toString(value));
    return this;
  }

  /**
   * Encodes {@code value}.
   *
   * @return this writer.
   */
  public JsonWriter value(long value) throws IOException {
    writeDeferredName();
    beforeValue();
    out.write(Long.toString(value));
    return this;
  }

  /**
   * Returns whether the {@code toString()} of {@code c} can be trusted to return
   * a valid JSON number.
   */
  private static boolean isTrustedNumberType(Class<? extends Number> c) {
    // Note: Don't consider LazilyParsedNumber trusted because it could contain
    // an arbitrary malformed string
    return c == Integer.class || c == Long.class || c == Double.class || c == Float.class || c == Byte.class || c == Short.class
        || c == BigDecimal.class || c == BigInteger.class || c == AtomicInteger.class || c == AtomicLong.class;
  }

  /**
   * Encodes {@code value}. The value is written by directly writing the {@link Number#toString()}
   * result to JSON. Implementations must make sure that the result represents a valid JSON number.
   *
   * @param value a finite value, or if {@link #setLenient(boolean) lenient},
   *     also {@link Double#isNaN() NaN} or {@link Double#isInfinite() infinity}.
   * @return this writer.
   * @throws IllegalArgumentException if the value is NaN or Infinity and this writer is
   *     not {@link #setLenient(boolean) lenient}; or if the {@code toString()} result is not a
   *     valid JSON number.
   */
  public JsonWriter value(Number value) throws IOException {
    if (value == null) {
      return nullValue();
    }

    writeDeferredName();
    String string = value.toString();
    if (string.equals("-Infinity") || string.equals("Infinity") || string.equals("NaN")) {
      if (!lenient) {
        throw new IllegalArgumentException("Numeric values must be finite, but was " + string);
      }
    } else {
      Class<? extends Number> numberClass = value.getClass();
      // Validate that string is valid before writing it directly to JSON output
      if (!isTrustedNumberType(numberClass) && !VALID_JSON_NUMBER_PATTERN.matcher(string).matches()) {
        throw new IllegalArgumentException("String created by " + numberClass + " is not a valid JSON number: " + string);
      }
    }

    beforeValue();
    out.append(string);
    return this;
  }

  /**
   * Ensures all buffered data is written to the underlying {@link Writer}
   * and flushes that writer.
   */
  @Override public void flush() throws IOException {
    if (stackSize == 0) {
      throw new IllegalStateException("JsonWriter is closed.");
    }
    out.flush();
  }

/*
 * Copyright (C) 2011 Google Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package com.google.gson.internal.bind;

import com.google.gson.JsonArray;
import com.google.gson.JsonElement;
import com.google.gson.JsonNull;
import com.google.gson.JsonObject;
import com.google.gson.JsonPrimitive;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.io.Writer;
import java.util.ArrayList;
import java.util.List;

/**
 * This writer creates a JsonElement.
 */
public final class JsonTreeWriter extends JsonWriter {
  private static final Writer UNWRITABLE_WRITER = new Writer() {
    @Override public void write(char[] buffer, int offset, int counter) {
      throw new AssertionError();
    }
    @Override public void flush() throws IOException {
      throw new AssertionError();
    }
    @Override public void close() throws IOException {
      throw new AssertionError();
    }
  };
  /** Added to the top of the stack when this writer is closed to cause following ops to fail. */
  private static final JsonPrimitive SENTINEL_CLOSED = new JsonPrimitive("closed");

  /** The JsonElements and JsonArrays under modification, outermost to innermost. */
  private final List<JsonElement> stack = new ArrayList<>();

  /** The name for the next JSON object value. If non-null, the top of the stack is a JsonObject. */
  private String pendingName;

  /** the JSON element constructed by this writer. */
  private JsonElement product = JsonNull.INSTANCE; // TODO: is this really what we want?;

  public JsonTreeWriter() {
    super(UNWRITABLE_WRITER);
  }

  /**
   * Returns the top level object produced by this writer.
   */
  public JsonElement get() {
    if (!stack.isEmpty()) {
      throw new IllegalStateException("Expected one JSON element but was " + stack);
    }
    return product;
  }

  private JsonElement peek() {
    return stack.get(stack.size() - 1);
  }

  private void put(JsonElement value) {
    if (pendingName != null) {
      if (!value.isJsonNull() || getSerializeNulls()) {
        JsonObject object = (JsonObject) peek();
        object.add(pendingName, value);
      }
      pendingName = null;
    } else if (stack.isEmpty()) {
      product = value;
    } else {
      JsonElement element = peek();
      if (element instanceof JsonArray) {
        ((JsonArray) element).add(value);
      } else {
        throw new IllegalStateException();
      }
    }
  }

  @Override public JsonWriter beginArray() throws IOException {
    JsonArray array = new JsonArray();
    put(array);
    stack.add(array);
    return this;
  }

  @Override public JsonWriter endArray() throws IOException {
    if (stack.isEmpty() || pendingName != null) {
      throw new IllegalStateException();
    }
    JsonElement element = peek();
    if (element instanceof JsonArray) {
      stack.remove(stack.size() - 1);
      return this;
    }
    throw new IllegalStateException();
  }

  @Override public JsonWriter beginObject() throws IOException {
    JsonObject object = new JsonObject();
    put(object);
    stack.add(object);
    return this;
  }

  @Override public JsonWriter endObject() throws IOException {
    if (stack.isEmpty() || pendingName != null) {
      throw new IllegalStateException();
    }
    JsonElement element = peek();
    if (element instanceof JsonObject) {
      stack.remove(stack.size() - 1);
      return this;
    }
    throw new IllegalStateException();
  }

  @Override public JsonWriter name(String name) throws IOException {
    if (name == null) {
      throw new NullPointerException("name == null");
    }
    if (stack.isEmpty() || pendingName != null) {
      throw new IllegalStateException();
    }
    JsonElement element = peek();
    if (element instanceof JsonObject) {
      pendingName = name;
      return this;
    }
    throw new IllegalStateException();
  }

  @Override public JsonWriter value(String value) throws IOException {
    if (value == null) {
      return nullValue();
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @Override public JsonWriter nullValue() throws IOException {
    put(JsonNull.INSTANCE);
    return this;
  }

  @Override public JsonWriter value(boolean value) throws IOException {
    put(new JsonPrimitive(value));
    return this;
  }

  @Override public JsonWriter value(Boolean value) throws IOException {
    if (value == null) {
      return nullValue();
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @Override public JsonWriter value(float value) throws IOException {
    if (!isLenient() && (Float.isNaN(value) || Float.isInfinite(value))) {
      throw new IllegalArgumentException("JSON forbids NaN and infinities: " + value);
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @Override public JsonWriter value(double value) throws IOException {
    if (!isLenient() && (Double.isNaN(value) || Double.isInfinite(value))) {
      throw new IllegalArgumentException("JSON forbids NaN and infinities: " + value);
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @Override public JsonWriter value(long value) throws IOException {
    put(new JsonPrimitive(value));
    return this;
  }

  @Override public JsonWriter value(Number value) throws IOException {
    if (value == null) {
      return nullValue();
    }

    if (!isLenient()) {
      double d = value.doubleValue();
      if (Double.isNaN(d) || Double.isInfinite(d)) {
        throw new IllegalArgumentException("JSON forbids NaN and infinities: " + value);
      }
    }

    put(new JsonPrimitive(value));
    return this;
  }

  @Override public void flush() throws IOException {
  }

  @Override public void close() throws IOException {
    if (!stack.isEmpty()) {
      throw new IOException("Incomplete document");
    }
    stack.add(SENTINEL_CLOSED);
  }
}

~~~

#### 3. bash

~~~
cd /testbed && cat gson/src/test/java/com/google/gson/functional/PrimitiveTest.java; grep -n "void test" gson/src/test/java/com/google/gson/stream/JsonWriterTest.java gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java
~~~

**Result 3**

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

import static org.junit.Assert.assertArrayEquals;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSyntaxException;
import com.google.gson.LongSerializationPolicy;
import com.google.gson.internal.LazilyParsedNumber;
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
    assertEquals("1", gson.toJson(1));
  }

  public void testPrimitiveIntegerAutoboxedDeserialization() {
    int expected = 1;
    int actual = gson.fromJson("1", int.class);
    assertEquals(expected, actual);

    actual = gson.fromJson("1", Integer.class);
    assertEquals(expected, actual);
  }

  public void testByteSerialization() {
    assertEquals("1", gson.toJson(1, byte.class));
    assertEquals("1", gson.toJson(1, Byte.class));
  }

  public void testByteDeserialization() {
    Byte boxed = gson.fromJson("1", Byte.class);
    assertEquals(1, (byte)boxed);
    byte primitive = gson.fromJson("1", byte.class);
    assertEquals(1, primitive);

    byte[] bytes = gson.fromJson("[-128, 0, 127, 255]", byte[].class);
    assertArrayEquals(new byte[] {-128, 0, 127, -1}, bytes);
  }

  public void testByteDeserializationLossy() {
    try {
      gson.fromJson("-129", byte.class);
      fail();
    } catch (JsonSyntaxException e) {
      assertEquals("Lossy conversion from -129 to byte; at path $", e.getMessage());
    }

    try {
      gson.fromJson("256", byte.class);
      fail();
    } catch (JsonSyntaxException e) {
      assertEquals("Lossy conversion from 256 to byte; at path $", e.getMessage());
    }

    try {
      gson.fromJson("2147483648", byte.class);
      fail();
    } catch (JsonSyntaxException e) {
      assertEquals("java.lang.NumberFormatException: Expected an int but was 2147483648 at line 1 column 11 path $", e.getMessage());
    }
  }

  public void testShortSerialization() {
    assertEquals("1", gson.toJson(1, short.class));
    assertEquals("1", gson.toJson(1, Short.class));
  }

  public void testShortDeserialization() {
    Short boxed = gson.fromJson("1", Short.class);
    assertEquals(1, (short)boxed);
    short primitive = gson.fromJson("1", short.class);
    assertEquals(1, primitive);

    short[] shorts = gson.fromJson("[-32768, 0, 32767, 65535]", short[].class);
    assertArrayEquals(new short[] {-32768, 0, 32767, -1}, shorts);
  }

  public void testShortDeserializationLossy() {
    try {
      gson.fromJson("-32769", short.class);
      fail();
    } catch (JsonSyntaxException e) {
      assertEquals("Lossy conversion from -32769 to short; at path $", e.getMessage());
    }

    try {
      gson.fromJson("65536", short.class);
      fail();
    } catch (JsonSyntaxException e) {
      assertEquals("Lossy conversion from 65536 to short; at path $", e.getMessage());
    }

    try {
      gson.fromJson("2147483648", short.class);
      fail();
    } catch (JsonSyntaxException e) {
      assertEquals("java.lang.NumberFormatException: Expected an int but was 2147483648 at line 1 column 11 path $", e.getMessage());
    }
  }

  public void testPrimitiveIntegerAutoboxedInASingleElementArraySerialization() {
    int target[] = {-9332};
    assertEquals("[-9332]", gson.toJson(target));
    assertEquals("[-9332]", gson.toJson(target, int[].class));
    assertEquals("[-9332]", gson.toJson(target, Integer[].class));
  }

  public void testReallyLongValuesSerialization() {
    long value = 333961828784581L;
    assertEquals("333961828784581", gson.toJson(value));
  }

  public void testReallyLongValuesDeserialization() {
    String json = "333961828784581";
    long value = gson.fromJson(json, Long.class);
    assertEquals(333961828784581L, value);
  }

  public void testPrimitiveLongAutoboxedSerialization() {
    assertEquals("1", gson.toJson(1L, long.class));
    assertEquals("1", gson.toJson(1L, Long.class));
  }

  public void testPrimitiveLongAutoboxedDeserialization() {
    long expected = 1L;
    long actual = gson.fromJson("1", long.class);
    assertEquals(expected, actual);

    actual = gson.fromJson("1", Long.class);
    assertEquals(expected, actual);
  }

  public void testPrimitiveLongAutoboxedInASingleElementArraySerialization() {
    long[] target = {-23L};
    assertEquals("[-23]", gson.toJson(target));
    assertEquals("[-23]", gson.toJson(target, long[].class));
    assertEquals("[-23]", gson.toJson(target, Long[].class));
  }

  public void testPrimitiveBooleanAutoboxedSerialization() {
    assertEquals("true", gson.toJson(true));
    assertEquals("false", gson.toJson(false));
  }

  public void testBooleanDeserialization() {
    boolean value = gson.fromJson("false", boolean.class);
    assertEquals(false, value);
    value = gson.fromJson("true", boolean.class);
    assertEquals(true, value);
  }

  public void testPri
...[21710 characters omitted]...
13", Integer.class);
      fail();
    } catch (JsonSyntaxException expected) {
    }
  }

  public void testDeserializingBigIntegerAsInteger() {
    try {
      gson.fromJson("12121211243123245845384534687435634558945453489543985435", Integer.class);
      fail();
    } catch (JsonSyntaxException expected) {
    }
  }

  public void testDeserializingBigIntegerAsLong() {
    try {
      gson.fromJson("12121211243123245845384534687435634558945453489543985435", Long.class);
      fail();
    } catch (JsonSyntaxException expected) {
    }
  }

  public void testValueVeryCloseToZeroIsZero() {
    assertEquals(0, (byte) gson.fromJson("-122.08e-2132", byte.class));
    assertEquals(0, (short) gson.fromJson("-122.08e-2132", short.class));
    assertEquals(0, (int) gson.fromJson("-122.08e-2132", int.class));
    assertEquals(0, (long) gson.fromJson("-122.08e-2132", long.class));
    assertEquals(-0.0f, gson.fromJson("-122.08e-2132", float.class));
    assertEquals(-0.0, gson.fromJson("-122.08e-2132", double.class));
    assertEquals(0.0f, gson.fromJson("122.08e-2132", float.class));
    assertEquals(0.0, gson.fromJson("122.08e-2132", double.class));
  }

  public void testDeserializingBigDecimalAsFloat() {
    String json = "-122.08e-2132332";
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
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:29:  public void testTopLevelValueTypes() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:61:  public void testInvalidTopLevelTypes() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:72:  public void testTwoNames() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:84:  public void testNameWithoutValue() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:96:  public void testValueWithoutName() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:107:  public void testMultipleTopLevelValues() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:118:  public void testBadNestingObject() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:130:  public void testBadNestingArray() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:142:  public void testNullName() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:153:  public void testNullStringValue() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:163:  public void testJsonValue() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:175:  public void testNonFiniteFloats() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:199:  public void testNonFiniteDoubles() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:223:  public void testNonFiniteNumbers() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:253:  public void testNonFiniteFloatsWhenLenient() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:265:  public void testNonFiniteDoublesWhenLenient() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:277:  public void testNonFiniteNumbersWhenLenient() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:290:  public void testFloats() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:320:  public void testDoubles() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:346:  public void testLongs() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:364:  public void testNumbers() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:383:  public void testNumbersCustomClass() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:416:  public void testMalformedNumbers() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:455:  public void testBooleans() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:465:  public void testBoxedBooleans() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:476:  public void testNulls() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:485:  public void testStrings() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:528:  public void testUnicodeLineBreaksEscaped() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:537:  public void testEmptyArray() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:545:  public void testEmptyObject() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:553:  public void testObjectsInArrays() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:570:  public void testArraysInObjects() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:589:  public void testDeepNestingArrays() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:601:  public void testDeepNestingObjects() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:618:  public void testRepeatedName() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:629:  public void testPrettyPrintObject() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:666:  public void testPrettyPrintArray() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:703:  public void testLenientWriterPermitsMultipleTopLevelValues() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:715:  public void testStrictWriterDoesNotPermitMultipleTopLevelValues() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:727:  public void testClosedWriterThrowsOnStructure() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:755:  public void testClosedWriterThrowsOnName() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:768:  public void testClosedWriterThrowsOnValue() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:781:  public void testClosedWriterThrowsOnFlush() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:794:  public void testWriterCloseIsIdempotent() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:25:  public void testArray() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:35:  public void testNestedArray() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:48:  public void testObject() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:57:  public void testNestedObject() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:73:  public void testWriteAfterClose() throws Exception {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:87:  public void testPrematureClose() throws Exception {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:98:  public void testSerializeNullsFalse() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:108:  public void testSerializeNullsTrue() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:118:  public void testEmptyWriter() {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:123:  public void testBeginArray() throws Exception {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:128:  public void testBeginObject() throws Exception {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:133:  public void testValueString() throws Exception {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:139:  public void testBoolValue() throws Exception {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:145:  public void testBoolMaisValue() throws Exception {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:151:  public void testLenientNansAndInfinities() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:165:  public void testStrictNansAndInfinities() throws IOException {
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:201:  public void testStrictBoxedNansAndInfinities() throws IOException {

~~~

**Assistant**

~~~
The numeric adapters all hand the raw `Number` to the writer. Next I'll look at the parts of the tests and source that were cut off above.
~~~

#### 4. bash

~~~
cd /testbed && sed -n 228,262p gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java; sed -n 205,480p gson/src/test/java/com/google/gson/functional/PrimitiveTest.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
  };

  public static final TypeAdapterFactory SHORT_FACTORY
      = newFactory(short.class, Short.class, SHORT);

  public static final TypeAdapter<Number> INTEGER = new TypeAdapter<Number>() {
    @Override
    public Number read(JsonReader in) throws IOException {
      if (in.peek() == JsonToken.NULL) {
        in.nextNull();
        return null;
      }
      try {
        return in.nextInt();
      } catch (NumberFormatException e) {
        throw new JsonSyntaxException(e);
      }
    }
    @Override
    public void write(JsonWriter out, Number value) throws IOException {
      out.value(value);
    }
  };
  public static final TypeAdapterFactory INTEGER_FACTORY
      = newFactory(int.class, Integer.class, INTEGER);

  public static final TypeAdapter<AtomicInteger> ATOMIC_INTEGER = new TypeAdapter<AtomicInteger>() {
    @Override public AtomicInteger read(JsonReader in) throws IOException {
      try {
        return new AtomicInteger(in.nextInt());
      } catch (NumberFormatException e) {
        throw new JsonSyntaxException(e);
      }
    }
    @Override public void write(JsonWriter out, AtomicInteger value) throws IOException {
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

    actual = gson.fromJson("122.023900008000", Double.class);
    assertEquals(122.023900008D, actual);
  }

  public void testPrimitiveDoubleAutoboxedInASingleElementArraySerialization() {
    double[] target = {-122.08D};
    assertEquals("[-122.08]", gson.toJson(target));
    assertEquals("[-122.08]", gson.toJson(target, double[].class));
    assertEquals("[-122.08]", gson.toJson(target, Double[].class));
  }

  public void testDoubleAsStringRepresentationDeserialization() {
    String doubleValue = "1.0043E+5";
    Double expected = Double.valueOf(doubleValue);
    Double actual = gson.fromJson(doubleValue, Double.class);
    assertEquals(expected, actual);

    double actual1 = gson.fromJson(doubleValue, double.class);
    assertEquals(expected.doubleValue(), actual1);
  }

  public void testDoubleNoFractAsStringRepresentationDeserialization() {
    String doubleValue = "1E+5";
    Double expected = Double.valueOf(doubleValue);
    Double actual = gson.fromJson(doubleValue, Double.class);
    assertEquals(expected, actual);

    double actual1 = gson.fromJson(doubleValue, double.class);
    assertEquals(expected.doubleValue(), actual1);
  }

  public void testDoubleArrayDeserialization() {
      String json = "[0.0, 0.004761904761904762, 3.4013606962703525E-4, 7.936508173034305E-4,"
              + "0.0011904761904761906, 0.0]";
      double[] values = gson.fromJson(json, double[].class);
      assertEquals(6, values.length);
      assertEquals(0.0, values[0]);
      assertEquals(0.004761904761904762, values[1]);
      assertEquals(3.4013606962703525E-4, values[2]);
      assertEquals(7.936508173034305E-4, values[3]);
      assertEquals(0.0011904761904761906, values[4]);
      assertEquals(0.0, values[5]);
  }

  public void testLargeDoubleDeserialization() {
    String doubleValue = "1.234567899E8";
    Double expected = Double.valueOf(doubleValue);
    Double actual = gson.fromJson(doubleValue, Double.class);
    assertEquals(expected, actual);

    double actual1 = gson.fromJson(doubleValue, double.class);
    assertEquals(expected.doubleValue(), actual1);
  }

  public void testBigDecimalSerialization() {
    BigDecimal target = new BigDecimal("-122.0e-21");
    String json = gson.toJson(target);
    assertEquals(target, new BigDecimal(json));
  }

  public void testBigDecimalDeserialization() {
    BigDecimal target = new BigDecimal("-122.0e-21");
    String json = "-122.0e-21";
    assertEquals(target, gson.fromJson(json, BigDecimal.class));
  }

  public void testBigDecimalInASingleElementArraySerialization() {
    BigDecimal[] target = {new BigDecimal("-122.08e-21")};
    String json = gson.toJson(target);
    String actual = extractElementFromArray(json);
    assertEquals(target[0], new BigDecimal(actual));

    json = gson.toJson(target, BigDecimal[].class);
    actual = extractElementFromArray(json);
    assertEquals(target[0], new BigDecimal(actual));
  }

  public void testSmallValueForBigDecimalSerialization() {
    BigDecimal target = new BigDecimal("1.55");
    String actual = gson.toJson(target);
    assertEquals(target.toString(), actual);
  }

  public void testSmallValueForBigDecimalDeserialization() {
    BigDecimal expected = new BigDecimal("1.55");
    BigDecimal actual = gson.fromJson("1.55", BigDecimal.class);
    assertEquals(expected, actual);
  }

  public void testBigDecimalPreservePrecisionSerialization() {
    String expectedValue = "1.000";
    BigDecimal obj = new BigDecimal(expectedValue);
    String actualValue = gson.toJson(obj);

    assertEquals(expectedValue, actualValue);
  }

  public void testBigDecimalPreservePrecisionDeserialization() {
    String json = "1.000";
    BigDecimal expected = new BigDecimal(json);
    BigDecimal actual = gson.fromJson(json, BigDecimal.class);

    assertEquals(expected, actual);
  }

  public void testBigDecimalAsStringRepresentationDeserialization() {
    String doubleValue = "0.05E+5";
    BigDecimal expected = new BigDecimal(doubleValue);
    BigDecimal actual = gson.fromJson(doubleValue, BigDecimal.class);
    assertEquals(expected, actual);
  }

  public void testBigDecimalNoFractAsStringRepresentationDeserialization() {
    String doubleValue = "5E+5";
    BigDecimal expected = new BigDecimal(doubleValue);
    BigDecimal actual = gson.fromJson(doubleValue, BigDecimal.class);
    assertEquals(expected, actual);
  }

  public void testBigIntegerSerialization() {
    BigInteger target = new BigInteger("12121211243123245845384534687435634558945453489543985435");
    assertEquals(target.toString(), gson.toJson(target));
  }

  public void testBigIntegerDeserialization() {
    String json = "12121211243123245845384534687435634558945453489543985435";
    BigInteger target = new BigInteger(json);
    assertEquals(target, gson.fromJson(json, BigInteger.class));
  }

  public void testBigIntegerInASingleElementArraySerialization() {
    BigInteger[] target = {new BigInteger("1212121243434324323254365345367456456456465464564564")};
    String json = gson.toJson(target);
    String actual = extractElementFromArray(json);
    assertEquals(target[0], new BigInteger(actual));

    json = gson.toJson(target, BigInteger[].class);
    actual = extractElementFromArray(json);
    assertEquals(target[0], new BigInteger(actual));
  }

  public void testSmallValueForBigIntegerSerialization() {
    BigInteger target = new BigInteger("15");
    String actual = gson.toJson(target);
    assertEquals(target.toString(), actual);
  }

  public void testSmallValueForBigIntegerDeserialization() {
    BigInteger expected = new BigInteger("15");
    BigInteger actual = gson.fromJson("15", BigInteger.class);
    assertEquals(expected, actual);
  }

  public void testBadValueForBigIntegerDeserialization() {
    try {
      gson.fromJson("15.099", BigInteger.class);
      fail("BigInteger can not be decimal values.");
    } catch (JsonSyntaxException expected) { }
  }

  public void testLazilyParsedNumberSerialization() {
    LazilyParsedNumber target = new LazilyParsedNumber("1.5");
    String actual = gson.toJson(target);
    assertEquals("1.5", actual);
  }

  public void testLazilyParsedNumberDeserialization() {
    LazilyParsedNumber expected = new LazilyParsedNumber("1.5");
    LazilyParsedNumber actual = gson.fromJson("1.5", LazilyParsedNumber.class);
    assertEquals(expected, actual);
  }

  public void testMoreSpecificSerialization() {
    Gson gson = new Gson();
    String expected = "This is a string";
    String expectedJson = gson.toJson(expected);

    Serializable serializableString = expected;
    String actualJson = gson.toJson(serializableString, Serializable.class);
    assertFalse(expectedJson.equals(actualJson));
  }

  private String extractElementFromArray(String json) {
    return json.substring(json.indexOf('[') + 1, json.indexOf(']'));
  }

  public void testDoubleNaNSerializationNotSupportedByDefault() {
    try {
      double nan = Double.NaN;
      gson.toJson(nan);
      fail("Gson should not accept NaN for serialization");
    } catch (IllegalArgumentException expected) {
    }
    try {
      gson.toJson(Double.NaN);
      fail("Gson should not accept NaN for serialization");
    } catch (IllegalArgumentException expected) {
    }
  }

  public void testDoubleNaNSerialization() {
    Gson gson = new GsonBuilder().serializeSpecialFloatingPointValues().create();
    double nan = Double.NaN;
    assertEquals("NaN", gson.toJson(nan));
    assertEquals("NaN", gson.toJson(Double.NaN));
  }

  public void testDoubleNaNDeserialization() {
    assertTrue(Double.isNaN(gson.fromJson("NaN", Double.class)));
    assertTrue(Double.isNaN(gson.fromJson("NaN", double.class)));
  }

  public void testFloatNaNSerializationNotSupportedByDefault() {
    try {
      float nan = Float.NaN;
      gson.toJson(nan);
      fail("Gson should not accept NaN for serialization");
    } catch (IllegalArgumentException expected) {
    }
    try {
      gson.toJson(Float.NaN);
      fail("Gson should not accept NaN for serialization");
    } catch (IllegalArgumentException expected) {
    }
  }

  public void testFloatNaNSerialization() {
    Gson gson = new GsonBuilder().serializeSpecialFloatingPointValues().create();
    float nan = Float.NaN;
    assertEquals("NaN", gson.toJson(nan));
    assertEquals("NaN", gson.toJson(Float.NaN));
  }

  public void testFloatNaNDeserialization() {
    assertTrue(Float.isNaN(gson.fromJson("NaN", Float.class)));
    assertTrue(Float.isNaN(gson.fromJson("NaN", float.class)));
  }

  public void testBigDecimalNaNDeserializationNotSupported() {
    try {
      gson.fromJson("NaN", BigDecimal.class);
      fail("Gson should not accept NaN for deserialization by default.");
    } catch (JsonSyntaxException expected) {
    }

~~~

#### 5. bash

~~~
cd /testbed && sed -n 480,800p gson/src/test/java/com/google/gson/functional/PrimitiveTest.java
~~~

**Result 5**

~~~
exit code 0, 0.2s
    }
  }

  public void testDoubleInfinitySerializationNotSupportedByDefault() {
    try {
      double infinity = Double.POSITIVE_INFINITY;
      gson.toJson(infinity);
      fail("Gson should not accept positive infinity for serialization by default.");
    } catch (IllegalArgumentException expected) {
    }
    try {
      gson.toJson(Double.POSITIVE_INFINITY);
      fail("Gson should not accept positive infinity for serialization by default.");
    } catch (IllegalArgumentException expected) {
    }
  }

  public void testDoubleInfinitySerialization() {
    Gson gson = new GsonBuilder().serializeSpecialFloatingPointValues().create();
    double infinity = Double.POSITIVE_INFINITY;
    assertEquals("Infinity", gson.toJson(infinity));
    assertEquals("Infinity", gson.toJson(Double.POSITIVE_INFINITY));
  }

  public void testDoubleInfinityDeserialization() {
    assertTrue(Double.isInfinite(gson.fromJson("Infinity", Double.class)));
    assertTrue(Double.isInfinite(gson.fromJson("Infinity", double.class)));
  }

  public void testFloatInfinitySerializationNotSupportedByDefault() {
    try {
      float infinity = Float.POSITIVE_INFINITY;
      gson.toJson(infinity);
      fail("Gson should not accept positive infinity for serialization by default");
    } catch (IllegalArgumentException expected) {
    }
    try {
      gson.toJson(Float.POSITIVE_INFINITY);
      fail("Gson should not accept positive infinity for serialization by default");
    } catch (IllegalArgumentException expected) {
    }
  }

  public void testFloatInfinitySerialization() {
    Gson gson = new GsonBuilder().serializeSpecialFloatingPointValues().create();
    float infinity = Float.POSITIVE_INFINITY;
    assertEquals("Infinity", gson.toJson(infinity));
    assertEquals("Infinity", gson.toJson(Float.POSITIVE_INFINITY));
  }

  public void testFloatInfinityDeserialization() {
    assertTrue(Float.isInfinite(gson.fromJson("Infinity", Float.class)));
    assertTrue(Float.isInfinite(gson.fromJson("Infinity", float.class)));
  }

  public void testBigDecimalInfinityDeserializationNotSupported() {
    try {
      gson.fromJson("Infinity", BigDecimal.class);
      fail("Gson should not accept positive infinity for deserialization with BigDecimal");
    } catch (JsonSyntaxException expected) {
    }
  }

  public void testNegativeInfinitySerializationNotSupportedByDefault() {
    try {
      double negativeInfinity = Double.NEGATIVE_INFINITY;
      gson.toJson(negativeInfinity);
      fail("Gson should not accept negative infinity for serialization by default");
    } catch (IllegalArgumentException expected) {
    }
    try {
      gson.toJson(Double.NEGATIVE_INFINITY);
      fail("Gson should not accept negative infinity for serialization by default");
    } catch (IllegalArgumentException expected) {
    }
  }

  public void testNegativeInfinitySerialization() {
    Gson gson = new GsonBuilder().serializeSpecialFloatingPointValues().create();
    double negativeInfinity = Double.NEGATIVE_INFINITY;
    assertEquals("-Infinity", gson.toJson(negativeInfinity));
    assertEquals("-Infinity", gson.toJson(Double.NEGATIVE_INFINITY));
  }

  public void testNegativeInfinityDeserialization() {
    assertTrue(Double.isInfinite(gson.fromJson("-Infinity", double.class)));
    assertTrue(Double.isInfinite(gson.fromJson("-Infinity", Double.class)));
  }

  public void testNegativeInfinityFloatSerializationNotSupportedByDefault() {
    try {
      float negativeInfinity = Float.NEGATIVE_INFINITY;
      gson.toJson(negativeInfinity);
      fail("Gson should not accept negative infinity for serialization by default");
    } catch (IllegalArgumentException expected) {
    }
    try {
      gson.toJson(Float.NEGATIVE_INFINITY);
      fail("Gson should not accept negative infinity for serialization by default");
    } catch (IllegalArgumentException expected) {
    }
  }

  public void testNegativeInfinityFloatSerialization() {
    Gson gson = new GsonBuilder().serializeSpecialFloatingPointValues().create();
    float negativeInfinity = Float.NEGATIVE_INFINITY;
    assertEquals("-Infinity", gson.toJson(negativeInfinity));
    assertEquals("-Infinity", gson.toJson(Float.NEGATIVE_INFINITY));
  }

  public void testNegativeInfinityFloatDeserialization() {
    assertTrue(Float.isInfinite(gson.fromJson("-Infinity", float.class)));
    assertTrue(Float.isInfinite(gson.fromJson("-Infinity", Float.class)));
  }

  public void testBigDecimalNegativeInfinityDeserializationNotSupported() {
    try {
      gson.fromJson("-Infinity", BigDecimal.class);
      fail("Gson should not accept positive infinity for deserialization");
    } catch (JsonSyntaxException expected) {
    }
  }

  public void testLongAsStringSerialization() throws Exception {
    gson = new GsonBuilder().setLongSerializationPolicy(LongSerializationPolicy.STRING).create();
    String result = gson.toJson(15L);
    assertEquals("\"15\"", result);

    // Test with an integer and ensure its still a number
    result = gson.toJson(2);
    assertEquals("2", result);
  }

  public void testLongAsStringDeserialization() throws Exception {
    long value = gson.fromJson("\"15\"", long.class);
    assertEquals(15, value);

    gson = new GsonBuilder().setLongSerializationPolicy(LongSerializationPolicy.STRING).create();
    value = gson.fromJson("\"25\"", long.class);
    assertEquals(25, value);
  }

  public void testQuotedStringSerializationAndDeserialization() throws Exception {
    String value = "String Blah Blah Blah...1, 2, 3";
    String serializedForm = gson.toJson(value);
    assertEquals("\"" + value + "\"", serializedForm);

    String actual = gson.fromJson(serializedForm, String.class);
    assertEquals(value, actual);
  }

  public void testUnquotedStringDeserializationFails() throws Exception {
    assertEquals("UnquotedSingleWord", gson.fromJson("UnquotedSingleWord", String.class));

    String value = "String Blah Blah Blah...1, 2, 3";
    try {
      gson.fromJson(value, String.class);
      fail();
    } catch (JsonSyntaxException expected) { }
  }

  public void testHtmlCharacterSerialization() throws Exception {
    String target = "<script>var a = 12;</script>";
    String result = gson.toJson(target);
    assertFalse(result.equals('"' + target + '"'));

    gson = new GsonBuilder().disableHtmlEscaping().create();
    result = gson.toJson(target);
    assertTrue(result.equals('"' + target + '"'));
  }

  public void testDeserializePrimitiveWrapperAsObjectField() {
    String json = "{i:10}";
    ClassWithIntegerField target = gson.fromJson(json, ClassWithIntegerField.class);
    assertEquals(10, target.i.intValue());
  }

  private static class ClassWithIntegerField {
    Integer i;
  }

  public void testPrimitiveClassLiteral() {
    assertEquals(1, gson.fromJson("1", int.class).intValue());
    assertEquals(1, gson.fromJson(new StringReader("1"), int.class).intValue());
    assertEquals(1, gson.fromJson(new JsonPrimitive(1), int.class).intValue());
  }

  public void testDeserializeJsonObjectAsLongPrimitive() {
    try {
      gson.fromJson("{'abc':1}", long.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsLongWrapper() {
    try {
      gson.fromJson("[1,2,3]", Long.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsInt() {
    try {
      gson.fromJson("[1, 2, 3, 4]", int.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsInteger() {
    try {
      gson.fromJson("{}", Integer.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsShortPrimitive() {
    try {
      gson.fromJson("{'abc':1}", short.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsShortWrapper() {
    try {
      gson.fromJson("['a','b']", Short.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsDoublePrimitive() {
    try {
      gson.fromJson("[1,2]", double.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsDoubleWrapper() {
    try {
      gson.fromJson("{'abc':1}", Double.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsFloatPrimitive() {
    try {
      gson.fromJson("{'abc':1}", float.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsFloatWrapper() {
    try {
      gson.fromJson("[1,2,3]", Float.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsBytePrimitive() {
    try {
      gson.fromJson("{'abc':1}", byte.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsByteWrapper() {
    try {
      gson.fromJson("[1,2,3,4]", Byte.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsBooleanPrimitive() {
    try {
      gson.fromJson("{'abc':1}", boolean.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsBooleanWrapper() {
    try {
      gson.fromJson("[1,2,3,4]", Boolean.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsBigDecimal() {
    try {
      gson.fromJson("[1,2,3,4]", BigDecimal.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsBigDecimal() {
    try {
      gson.fromJson("{'a':1}", BigDecimal.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsBigInteger() {
    try {
      gson.fromJson("[1,2,3,4]", BigInteger.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsBigInteger() {
    try {
      gson.fromJson("{'c':2}", BigInteger.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonArrayAsNumber() {
    try {
      gson.fromJson("[1,2,3,4]", Number.class);
      fail();
    } catch (JsonSyntaxException expected) {}
  }

  public void testDeserializeJsonObjectAsNumber() {

~~~

#### 6. bash

~~~
cd /testbed && git log --oneline -8 -- gson/src/test/java/com/google/gson/functional/PrimitiveTest.java; grep -rn "LongSerializationPolicy.STRING" gson/src/test | head -20; cat gson/src/test/java/com/google/gson/LongSerializationPolicyTest.java | sed -n 25,120p; grep -rn "getAsNumber()" gson/src/test extras/src | head -20
~~~

**Result 6**

~~~
exit code 0, 0.3s
e2e851c9 Add LazilyParsedNumber default adapter (#2060)
b4dab86b Make default adapters stricter; improve exception messages (#2000)
7845c380 Minor cleanups in deprecations and other warnings (#1522)
44cad04a Allow deserialization of a Number represented as a String (#964)
fbb8696e Added tests for deserialization of double array
e4508227 Added test to use BigDecimal to parse number when requesting it as a long.
0340e01f Support booleans as strings in stream binding. Remove support for interpreting "1" as true.
6b2c275b Deleted Long, Float and Double serializers from legacy DefaultTypeAdapters. This stuff is not invoked anymore as the MiniGson takes care of it.
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:604:    gson = new GsonBuilder().setLongSerializationPolicy(LongSerializationPolicy.STRING).create();
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:617:    gson = new GsonBuilder().setLongSerializationPolicy(LongSerializationPolicy.STRING).create();
gson/src/test/java/com/google/gson/functional/JavaUtilConcurrentAtomicTest.java:66:        .setLongSerializationPolicy(LongSerializationPolicy.STRING)
gson/src/test/java/com/google/gson/functional/JavaUtilConcurrentAtomicTest.java:96:        .setLongSerializationPolicy(LongSerializationPolicy.STRING)
gson/src/test/java/com/google/gson/LongSerializationPolicyTest.java:58:    JsonElement element = LongSerializationPolicy.STRING.serialize(1556L);
gson/src/test/java/com/google/gson/LongSerializationPolicyTest.java:69:      .setLongSerializationPolicy(LongSerializationPolicy.STRING)
gson/src/test/java/com/google/gson/LongSerializationPolicyTest.java:76:    LongSerializationPolicy policy = LongSerializationPolicy.STRING;
 * @author Joel Leitch
 */
public class LongSerializationPolicyTest extends TestCase {

  public void testDefaultLongSerialization() throws Exception {
    JsonElement element = LongSerializationPolicy.DEFAULT.serialize(1556L);
    assertTrue(element.isJsonPrimitive());

    JsonPrimitive jsonPrimitive = element.getAsJsonPrimitive();
    assertFalse(jsonPrimitive.isString());
    assertTrue(jsonPrimitive.isNumber());
    assertEquals(1556L, element.getAsLong());
  }

  public void testDefaultLongSerializationIntegration() {
    Gson gson = new GsonBuilder()
      .setLongSerializationPolicy(LongSerializationPolicy.DEFAULT)
      .create();
    assertEquals("[1]", gson.toJson(new long[] { 1L }, long[].class));
    assertEquals("[1]", gson.toJson(new Long[] { 1L }, Long[].class));
  }

  public void testDefaultLongSerializationNull() {
    LongSerializationPolicy policy = LongSerializationPolicy.DEFAULT;
    assertTrue(policy.serialize(null).isJsonNull());

    Gson gson = new GsonBuilder()
      .setLongSerializationPolicy(policy)
      .create();
    assertEquals("null", gson.toJson(null, Long.class));
  }

  public void testStringLongSerialization() throws Exception {
    JsonElement element = LongSerializationPolicy.STRING.serialize(1556L);
    assertTrue(element.isJsonPrimitive());

    JsonPrimitive jsonPrimitive = element.getAsJsonPrimitive();
    assertFalse(jsonPrimitive.isNumber());
    assertTrue(jsonPrimitive.isString());
    assertEquals("1556", element.getAsString());
  }

  public void testStringLongSerializationIntegration() {
    Gson gson = new GsonBuilder()
      .setLongSerializationPolicy(LongSerializationPolicy.STRING)
      .create();
    assertEquals("[\"1\"]", gson.toJson(new long[] { 1L }, long[].class));
    assertEquals("[\"1\"]", gson.toJson(new Long[] { 1L }, Long[].class));
  }

  public void testStringLongSerializationNull() {
    LongSerializationPolicy policy = LongSerializationPolicy.STRING;
    assertTrue(policy.serialize(null).isJsonNull());

    Gson gson = new GsonBuilder()
      .setLongSerializationPolicy(policy)
      .create();
    assertEquals("null", gson.toJson(null, Long.class));
  }
}

~~~

**Assistant**

~~~
Tests first, in the project's own test files.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/PrimitiveTest.java",
 "old": "    assertEquals(\"1\", gson.toJson(1, byte.class));\n    assertEquals(\"1\", gson.toJson(1, Byte.class));\n  }\n",
 "new": "    assertEquals(\"1\", gson.toJson(1, byte.class));\n    assertEquals(\"1\", gson.toJson(1, Byte.class));\n    assertEquals(\"-128\", gson.toJson(Byte.MIN_VALUE, Byte.class));\n    assertEquals(\"127\", gson.toJson(Byte.MAX_VALUE, Byte.class));\n    assertEquals(\"null\", gson.toJson(null, byte.class));\n    // Should perform narrowing conversion\n    assertEquals(\"1\", gson.toJson(1.5, byte.class));\n    assertEquals(\"1\", gson.toJson(1.5, Byte.class));\n    assertEquals(\"-128\", gson.toJson(128, Byte.class));\n    assertEquals(\"1\", gson.toJson(new BigDecimal(\"1.5\"), Byte.class));\n    assertEquals(\"1\", gson.toJson(new LazilyParsedNumber(\"1.5\"), Byte.class));\n  }\n"
}
~~~

**Result 7**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/PrimitiveTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/PrimitiveTest.java",
 "old": "    assertEquals(\"1\", gson.toJson(1, short.class));\n    assertEquals(\"1\", gson.toJson(1, Short.class));\n  }\n",
 "new": "    assertEquals(\"1\", gson.toJson(1, short.class));\n    assertEquals(\"1\", gson.toJson(1, Short.class));\n    assertEquals(\"-32768\", gson.toJson(Short.MIN_VALUE, Short.class));\n    assertEquals(\"32767\", gson.toJson(Short.MAX_VALUE, Short.class));\n    assertEquals(\"null\", gson.toJson(null, short.class));\n    // Should perform widening conversion\n    assertEquals(\"1\", gson.toJson((byte) 1, Short.class));\n    // Should perform narrowing conversion\n    assertEquals(\"-32768\", gson.toJson(32768, Short.class));\n    assertEquals(\"1\", gson.toJson(1.5, short.class));\n    assertEquals(\"1\", gson.toJson(1.5, Short.class));\n  }\n\n  public void testIntSerialization() {\n    assertEquals(\"1\", gson.toJson(1, int.class));\n    assertEquals(\"1\", gson.toJson(1, Integer.class));\n    assertEquals(\"-2147483648\", gson.toJson(Integer.MIN_VALUE, Integer.class));\n    assertEquals(\"2147483647\", gson.toJson(Integer.MAX_VALUE, Integer.class));\n    assertEquals(\"null\", gson.toJson(null, int.class));\n    // Should perform widening conversion\n    assertEquals(\"1\", gson.toJson((byte) 1, Integer.class));\n    // Should perform narrowing conversion\n    assertEquals(\"-2147483648\", gson.toJson(2147483648L, Integer.class));\n    assertEquals(\"1\", gson.toJson(1.5, int.class));\n    assertEquals(\"1\", gson.toJson(1.5, Integer.class));\n  }\n\n  public void testLongSerialization() {\n    assertEquals(\"1\", gson.toJson(1L, long.class));\n    assertEquals(\"1\", gson.toJson(1L, Long.class));\n    assertEquals(\"-9223372036854775808\", gson.toJson(Long.MIN_VALUE, Long.class));\n    assertEquals(\"9223372036854775807\", gson.toJson(Long.MAX_VALUE, Long.class));\n    assertEquals(\"null\", gson.toJson(null, long.class));\n    // Should perform widening conversion\n    assertEquals(\"1\", gson.toJson((byte) 1, Long.class));\n    // Should perform narrowing conversion\n    assertEquals(\"-9223372036854775808\",\n        gson.toJson(new BigInteger(\"9223372036854775808\"), Long.class));\n    assertEquals(\"1\", gson.toJson(1.5, long.class));\n    assertEquals(\"1\", gson.toJson(1.5, Long.class));\n  }\n\n  public void testFloatSerialization() {\n    assertFloatSerialization(gson);\n    // Uses a different adapter\n    assertFloatSerialization(new GsonBuilder().serializeSpecialFloatingPointValues().create());\n  }\n\n  private static void assertFloatSerialization(Gson gson) {\n    assertEquals(\"1.5\", gson.toJson(1.5f, float.class));\n    assertEquals(\"1.1\", gson.toJson(1.1f, Float.class));\n    assertEquals(\"1.4E-45\", gson.toJson(Float.MIN_VALUE, Float.class));\n    assertEquals(\"3.4028235E38\", gson.toJson(Float.MAX_VALUE, Float.class));\n    assertEquals(\"null\", gson.toJson(null, float.class));\n    // Should perform widening conversion\n    assertEquals(\"1.0\", gson.toJson(1, float.class));\n    assertEquals(\"1.0\", gson.toJson(1, Float.class));\n    // Should perform narrowing conversion\n    assertEquals(\"0.0\", gson.toJson(Double.MIN_VALUE, Float.class));\n    assertEquals(\"1.2345679\", gson.toJson(1.23456789, Float.class));\n  }\n\n  public void testDoubleSerialization() {\n    assertDoubleSerialization(gson);\n    // Uses a different adapter\n    assertDoubleSerialization(new GsonBuilder().serializeSpecialFloatingPointValues().create());\n  }\n\n  private static void assertDoubleSerialization(Gson gson) {\n    assertEquals(\"1.5\", gson.toJson(1.5, double.class));\n    assertEquals(\"1.1\", gson.toJson(1.1, Double.class));\n    assertEquals(\"1.7976931348623157E308\", gson.toJson(Double.MAX_VALUE, Double.class));\n    assertEquals(\"null\", gson.toJson(null, double.class));\n    // Should perform widening conversion\n    assertEquals(\"1.0\", gson.toJson(1, double.class));\n    assertEquals(\"1.0\", gson.toJson(1, Double.class));\n    assertEquals(Double.toString(1.1f), gson.toJson(1.1f, Double.class));\n    // Should perform narrowing conversion\n    assertEquals(\"1.2345678901234567\",\n        gson.toJson(new BigDecimal(\"1.23456789012345678901234\"), Double.class));\n  }\n\n  /** Narrowing conversion can turn a finite value into infinity */\n  public void testNarrowingToInfinitySerialization() {\n    BigDecimal tooLargeForDouble = new BigDecimal(\"1E+400\");\n    try {\n      gson.toJson(Double.MAX_VALUE, float.class);\n      fail();\n    } catch (IllegalArgumentException expected) {\n    }\n    try {\n      gson.toJson(tooLargeForDouble, double.class);\n      fail();\n    } catch (IllegalArgumentException expected) {\n    }\n\n    Gson gson = new GsonBuilder().serializeSpecialFloatingPointValues().create();\n    assertEquals(\"Infinity\", gson.toJson(Double.MAX_VALUE, float.class));\n    assertEquals(\"Infinity\", gson.toJson(tooLargeForDouble, double.class));\n  }\n\n  public void testNumericConversionToJsonTree() {\n    assertEquals(new JsonPrimitive(1), gson.toJsonTree(1.5, byte.class));\n    assertEquals(new JsonPrimitive(1), gson.toJsonTree(1.5, short.class));\n    assertEquals(new JsonPrimitive(1), gson.toJsonTree(1.5, int.class));\n    assertEquals(new JsonPrimitive(1), gson.toJsonTree(1.5, long.class));\n    assertEquals(\"1.0\", gson.toJsonTree(1, float.class).toString());\n    assertEquals(\"1.0\", gson.toJsonTree(1, double.class).toString());\n  }\n\n  /** The type of the number stored in the JSON tree should match the adapter type */\n  public void testJsonTreeNumberType() {\n    assertEquals((Number) (byte) 1, gson.toJsonTree((byte) 1).getAsNumber());\n    assertEquals((Number) (short) 1, gson.toJsonTree((short) 1).getAsNumber());\n    assertEquals((Number) 1, gson.toJsonTree(1).getAsNumber());\n    assertEquals((Number) 1L, gson.toJsonTree(1L).getAsNumber());\n    assertEquals((Number) 1.5f, gson.toJsonTree(1.5f).getAsNumber());\n    assertEquals((Number) 1.5, gson.toJsonTree(1.5).getAsNumber());\n  }\n"
}
~~~

**Result 8**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/PrimitiveTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/PrimitiveTest.java",
 "old": "    // Test with an integer and ensure its still a number\n    result = gson.toJson(2);\n    assertEquals(\"2\", result);\n",
 "new": "    // Test with an integer and ensure its still a number\n    result = gson.toJson(2);\n    assertEquals(\"2\", result);\n\n    // Should perform numeric conversion\n    assertEquals(\"\\\"1\\\"\", gson.toJson((byte) 1, long.class));\n    assertEquals(\"\\\"1\\\"\", gson.toJson(1.5, long.class));\n    assertEquals(\"\\\"1\\\"\", gson.toJson(1.5, Long.class));\n    assertEquals(\"null\", gson.toJson(null, long.class));\n"
}
~~~

**Result 9**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/PrimitiveTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson test -Dtest=PrimitiveTest 2>&1 | head -70; git status --short",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 13.4s
 [proguard] ProGuard, version 7.2.2
[ERROR] Tests run: 111, Failures: 9, Errors: 0, Skipped: 0, Time elapsed: 0.179 s <<< FAILURE! - in com.google.gson.functional.PrimitiveTest
[ERROR] com.google.gson.functional.PrimitiveTest.testFloatSerialization  Time elapsed: 0.007 s  <<< FAILURE!
junit.framework.ComparisonFailure: expected:<1[.0]> but was:<1[]>
	at junit.framework.Assert.assertEquals(Assert.java:100)
	at junit.framework.Assert.assertEquals(Assert.java:107)
	at junit.framework.TestCase.assertEquals(TestCase.java:260)
	at com.google.gson.functional.PrimitiveTest.assertFloatSerialization(PrimitiveTest.java:167)
	at com.google.gson.functional.PrimitiveTest.testFloatSerialization(PrimitiveTest.java:155)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at junit.framework.TestCase.runTest(TestCase.java:177)
	at junit.framework.TestCase.runBare(TestCase.java:142)
	at junit.framework.TestResult$1.protect(TestResult.java:122)
	at junit.framework.TestResult.runProtected(TestResult.java:142)
	at junit.framework.TestResult.run(TestResult.java:125)
	at junit.framework.TestCase.run(TestCase.java:130)
	at junit.framework.TestSuite.runTest(TestSuite.java:241)
	at junit.framework.TestSuite.run(TestSuite.java:236)
	at org.junit.internal.runners.JUnit38ClassRunner.run(JUnit38ClassRunner.java:90)
	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:377)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:284)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:248)
	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:167)
	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:456)
	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:169)
	at org.apache.maven.surefire.booter.ForkedBooter.run(ForkedBooter.java:595)
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:581)

[ERROR] com.google.gson.functional.PrimitiveTest.testNumericConversionToJsonTree  Time elapsed: 0.001 s  <<< FAILURE!
junit.framework.AssertionFailedError: expected:<1> but was:<1.5>
	at junit.framework.Assert.fail(Assert.java:57)
	at junit.framework.Assert.failNotEquals(Assert.java:329)
	at junit.framework.Assert.assertEquals(Assert.java:78)
	at junit.framework.Assert.assertEquals(Assert.java:86)
	at junit.framework.TestCase.assertEquals(TestCase.java:246)
	at com.google.gson.functional.PrimitiveTest.testNumericConversionToJsonTree(PrimitiveTest.java:214)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at junit.framework.TestCase.runTest(TestCase.java:177)
	at junit.framework.TestCase.runBare(TestCase.java:142)
	at junit.framework.TestResult$1.protect(TestResult.java:122)
	at junit.framework.TestResult.runProtected(TestResult.java:142)
	at junit.framework.TestResult.run(TestResult.java:125)
	at junit.framework.TestCase.run(TestCase.java:130)
	at junit.framework.TestSuite.runTest(TestSuite.java:241)
	at junit.framework.TestSuite.run(TestSuite.java:236)
	at org.junit.internal.runners.JUnit38ClassRunner.run(JUnit38ClassRunner.java:90)
	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:377)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:284)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:248)
	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:167)
	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:456)
	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:169)
	at org.apache.maven.surefire.booter.ForkedBooter.run(ForkedBooter.java:595)
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:581)

[ERROR] com.google.gson.functional.PrimitiveTest.testIntSerialization  Time elapsed: 0 s  <<< FAILURE!
junit.framework.ComparisonFailure: expected:<[-]2147483648> but was:<[]2147483648>
	at junit.framework.Assert.assertEquals(Assert.java:100)
	at junit.framework.Assert.assertEquals(Assert.java:107)
	at junit.framework.TestCase.assertEquals(TestCase.java:260)
	at com.google.gson.functional.PrimitiveTest.testIntSerialization(PrimitiveTest.java:134)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
 M gson/src/test/java/com/google/gson/functional/PrimitiveTest.java

~~~

**Solver note**

~~~
The nine failures are all missing conversions, and `testJsonTreeNumberType` must keep passing, so I'll convert to the adapter's own type while still passing a boxed `Number`.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java",
 "old": "      out.value(value);\n    }\n  };\n\n  public static final TypeAdapterFactory BYTE_FACTORY",
 "new": "      if (value == null) {\n        out.nullValue();\n      } else {\n        out.value(Byte.valueOf(value.byteValue()));\n      }\n    }\n  };\n\n  public static final TypeAdapterFactory BYTE_FACTORY"
}
~~~

**Result 11**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java",
 "old": "  public static final TypeAdapter<Number> BYTE = ",
 "new": "  /*\n   * The value passed to the `write` method of the following numeric adapters might not have the\n   * type the adapter is intended for, for example for `gson.toJson(1.5, byte.class)`. Therefore\n   * they convert the value to the desired type. The result is written as boxed Number (instead of\n   * using `JsonWriter.value(long)` or similar) to preserve its type when creating a JsonElement.\n   */\n\n  public static final TypeAdapter<Number> BYTE = "
}
~~~

**Result 12**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java",
 "old": "      out.value(value);\n    }\n  };\n\n  public static final TypeAdapterFactory SHORT_FACTORY",
 "new": "      if (value == null) {\n        out.nullValue();\n      } else {\n        out.value(Short.valueOf(value.shortValue()));\n      }\n    }\n  };\n\n  public static final TypeAdapterFactory SHORT_FACTORY"
}
~~~

**Result 13**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java",
 "old": "      out.value(value);\n    }\n  };\n  public static final TypeAdapterFactory INTEGER_FACTORY",
 "new": "      if (value == null) {\n        out.nullValue();\n      } else {\n        out.value(Integer.valueOf(value.intValue()));\n      }\n    }\n  };\n  public static final TypeAdapterFactory INTEGER_FACTORY"
}
~~~

**Result 14**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java",
 "old": "      out.value(value);\n    }\n  };\n\n  public static final TypeAdapter<Number> FLOAT ",
 "new": "      if (value == null) {\n        out.nullValue();\n      } else {\n        out.value(Long.valueOf(value.longValue()));\n      }\n    }\n  };\n\n  public static final TypeAdapter<Number> FLOAT "
}
~~~

**Result 15**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java",
 "old": "      out.value(value);\n    }\n  };\n\n  public static final TypeAdapter<Number> DOUBLE ",
 "new": "      if (value == null) {\n        out.nullValue();\n      } else {\n        out.value(Float.valueOf(value.floatValue()));\n      }\n    }\n  };\n\n  public static final TypeAdapter<Number> DOUBLE "
}
~~~

**Result 16**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java",
 "old": "      out.value(value);\n    }\n  };\n\n  public static final TypeAdapter<Character> CHARACTER ",
 "new": "      if (value == null) {\n        out.nullValue();\n      } else {\n        out.value(Double.valueOf(value.doubleValue()));\n      }\n    }\n  };\n\n  public static final TypeAdapter<Character> CHARACTER "
}
~~~

**Result 17**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/Gson.java",
 "old": "        checkValidFloatingPoint(doubleValue);\n        out.value(value);",
 "new": "        checkValidFloatingPoint(doubleValue);\n        out.value(Double.valueOf(doubleValue));"
}
~~~

**Result 18**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/Gson.java",
 "old": "        checkValidFloatingPoint(floatValue);\n        out.value(value);",
 "new": "        checkValidFloatingPoint(floatValue);\n        out.value(Float.valueOf(floatValue));"
}
~~~

**Result 19**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/Gson.java",
 "old": "        out.value(value.toString());\n      }\n    };\n  }\n\n  private static TypeAdapter<AtomicLong> ",
 "new": "        out.value(Long.toString(value.longValue()));\n      }\n    };\n  }\n\n  private static TypeAdapter<AtomicLong> "
}
~~~

**Result 20**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson,extras -am -DfailIfNoTests=false test 2>&1 | grep -v \"^\\sat\" | tail -40; echo \"exit ${PIPESTATUS[0]}\"; grep -h -o 'testsuite [^>]*' gson/target/surefire-reports/*.xml | grep -o ' tests=\"[0-9]*\"' | grep -o '[0-9]*' | paste -sd+ | bc; git diff gson/src/main; git status --short",
 "timeout_s": 900
}
~~~

**Result 21**

~~~
exit code 0, 15.9s
 [proguard] ProGuard, version 7.2.2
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
exit 1
/usr/bin/bash: line 1: bc: command not found
diff --git a/gson/src/main/java/com/google/gson/Gson.java b/gson/src/main/java/com/google/gson/Gson.java
index 666e5f8b..cba5ed8b 100644
--- a/gson/src/main/java/com/google/gson/Gson.java
+++ b/gson/src/main/java/com/google/gson/Gson.java
@@ -398,7 +398,7 @@ public final class Gson {
         }
         double doubleValue = value.doubleValue();
         checkValidFloatingPoint(doubleValue);
-        out.value(value);
+        out.value(Double.valueOf(doubleValue));
       }
     };
   }
@@ -422,7 +422,7 @@ public final class Gson {
         }
         float floatValue = value.floatValue();
         checkValidFloatingPoint(floatValue);
-        out.value(value);
+        out.value(Float.valueOf(floatValue));
       }
     };
   }
@@ -452,7 +452,7 @@ public final class Gson {
           out.nullValue();
           return;
         }
-        out.value(value.toString());
+        out.value(Long.toString(value.longValue()));
       }
     };
   }
diff --git a/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java b/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
index 9ba13637..0e16f7c4 100644
--- a/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
+++ b/gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
@@ -172,6 +172,13 @@ public final class TypeAdapters {
   public static final TypeAdapterFactory BOOLEAN_FACTORY
       = newFactory(boolean.class, Boolean.class, BOOLEAN);

+  /*
+   * The value passed to the `write` method of the following numeric adapters might not have the
+   * type the adapter is intended for, for example for `gson.toJson(1.5, byte.class)`. Therefore
+   * they convert the value to the desired type. The result is written as boxed Number (instead of
+   * using `JsonWriter.value(long)` or similar) to preserve its type when creating a JsonElement.
+   */
+
   public static final TypeAdapter<Number> BYTE = new TypeAdapter<Number>() {
     @Override
     public Number read(JsonReader in) throws IOException {
@@ -194,7 +201,11 @@ public final class TypeAdapters {
     }
     @Override
     public void write(JsonWriter out, Number value) throws IOException {
-      out.value(value);
+      if (value == null) {
+        out.nullValue();
+      } else {
+        out.value(Byte.valueOf(value.byteValue()));
+      }
     }
   };

@@ -223,7 +234,11 @@ public final class TypeAdapters {
     }
     @Override
     public void write(JsonWriter out, Number value) throws IOException {
-      out.value(value);
+      if (value == null) {
+        out.nullValue();
+      } else {
+        out.value(Short.valueOf(value.shortValue()));
+      }
     }
   };

@@ -245,7 +260,11 @@ public final class TypeAdapters {
     }
     @Override
     public void write(JsonWriter out, Number value) throws IOException {
-      out.value(value);
+      if (value == null) {
+        out.nullValue();
+      } else {
+        out.value(Integer.valueOf(value.intValue()));
+      }
     }
   };
   public static final TypeAdapterFactory INTEGER_FACTORY
@@ -323,7 +342,11 @@ public final class TypeAdapters {
     }
     @Override
     public void write(JsonWriter out, Number value) throws IOException {
-      out.value(value);
+      if (value == null) {
+        out.nullValue();
+      } else {
+        out.value(Long.valueOf(value.longValue()));
+      }
     }
   };

@@ -338,7 +361,11 @@ public final class TypeAdapters {
     }
     @Override
     public void write(JsonWriter out, Number value) throws IOException {
-      out.value(value);
+      if (value == null) {
+        out.nullValue();
+      } else {
+        out.value(Float.valueOf(value.floatValue()));
+      }
     }
   };

@@ -353,7 +380,11 @@ public final class TypeAdapters {
     }
     @Override
     public void write(JsonWriter out, Number value) throws IOException {
-      out.value(value);
+      if (value == null) {
+        out.nullValue();
+      } else {
+        out.value(Double.valueOf(value.doubleValue()));
+      }
     }
   };

 M gson/src/main/java/com/google/gson/Gson.java
 M gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
 M gson/src/test/java/com/google/gson/functional/PrimitiveTest.java

~~~

**Assistant**

~~~
The `gson` module passes. `extras` compiled, but its surefire provider isn't available offline, so I'll run its tests with JUnit directly.
~~~

#### 22. bash

~~~
cd /testbed && for f in gson/target/surefire-reports/*.txt; do sed -n 's/^Tests run: \([0-9]*\), Failures: \([0-9]*\), Errors: \([0-9]*\).*/\1 \2 \3/p' $f; done | awk '{a+=$1;b+=$2;c+=$3}END{print "gson",a,b,c}'
CP=extras/target/classes:extras/target/test-classes:gson/target/classes:$(find ~/.m2 -name 'junit-4*.jar' -o -name 'hamcrest-core*.jar' -o -name 'jsr250-api*.jar' -o -name '*annotation-api*.jar'| paste -sd:)
java -cp $CP org.junit.runner.JUnitCore $(cd extras/target/test-classes && find . -name '*Test.class' | sed 's#^\./##;s#\.class##;s#/#.#g') 2>&1 | tail -15
~~~

**Result 22**

~~~
exit code 0, 2.9s
gson 1144 0 0
JUnit version 4.13.2
....................................
Time: 0.22

OK (36 tests)


~~~

**Assistant**

~~~
The built-in numeric adapters now convert the value to their own type before writing it, so `new Gson().toJson(1.5, byte.class)` gives `1`. All 1144 `gson` tests pass, and so do the 36 `extras` tests. I ran those directly with JUnit because Maven's test plugin for that module isn't available offline.

**The fix**
- **Conversion rule:** of the two options in the issue, I chose conversion over throwing an exception. It follows Java's normal rules: `128` as `byte` gives `-128`, and `1` as `double` gives `1.0`.
- **All the numeric adapters:** in `TypeAdapters.java` this covers `byte`, `short`, `int`, `long`, `float` and `double`.
- **Variants in `Gson.java`:** the default `float` and `double` adapters that reject NaN and infinity now convert too. So does the `long` adapter for `LongSerializationPolicy.STRING`, where `1.5` as `long` gives `"1"`.

**Behaviour to know about**
- **Not the primitive `JsonWriter.value` methods:** the issue mentions wanting to call these directly, but I still pass a boxed number. Using `value(long)` would have made `toJsonTree(1).getAsNumber()` return a `Long` instead of an `Integer`.
- **`double` values too large for `float`:** these still throw by default. With `serializeSpecialFloatingPointValues()` they are now written as `Infinity`, where the original number was written before.
- **`float` values written as `double`:** these now show Java's widened digits, so `1.1f` comes out as `1.100000023841858`.

I added tests to `PrimitiveTest` for each type: the issue's example, narrowing and widening, limits, null, overflow to infinity, the string policy and `toJsonTree`.
~~~

Session completed.
