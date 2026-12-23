# google__gson-1989

Local evaluation result: resolved.

Submitted patch SHA-256: `0e35392dc1cd96e7fcd67e4af7fea71b946e3957511fb1df5dff39996bc34d9f`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; grep -rn "newJsonWriter\|newJsonReader" --include=*.java --include=*.md . ; grep -n "htmlSafe\|lenient\|serializeNulls\|setHtmlSafe\|setLenient" gson/src/main/java/com/google/gson/Gson.java gson/src/main/java/com/google/gson/GsonBuilder.java
~~~

**Result 1**

~~~
exit code 0, 0.3s
fe30b852 Support arbitrary Number implementation for Object and Number deserialization (#1290)
1cc16274 Fix incorrect feature request template label (#1982)
7b9a283a Bump bnd-maven-plugin from 5.3.0 to 6.0.0 (#1985)
7cfdf448 Add GitHub issue templates (#1977)
b0f3237b Bump proguard-maven-plugin from 2.4.0 to 2.5.1 (#1980)
./gson/src/main/java/com/google/gson/Gson.java:691:      JsonWriter jsonWriter = newJsonWriter(Streams.writerForAppendable(writer));
./gson/src/main/java/com/google/gson/Gson.java:750:      JsonWriter jsonWriter = newJsonWriter(Streams.writerForAppendable(writer));
./gson/src/main/java/com/google/gson/Gson.java:760:  public JsonWriter newJsonWriter(Writer writer) throws IOException {
./gson/src/main/java/com/google/gson/Gson.java:775:  public JsonReader newJsonReader(Reader reader) {
./gson/src/main/java/com/google/gson/Gson.java:878:    JsonReader jsonReader = newJsonReader(json);
./gson/src/main/java/com/google/gson/Gson.java:905:    JsonReader jsonReader = newJsonReader(json);
./CHANGELOG.md:91:   factory method `Gson.newJsonReader()`.
./CHANGELOG.md:112: * New: `Gson.newJsonWriter` method returns configured `JsonWriter` instances.
gson/src/main/java/com/google/gson/Gson.java:137:  final boolean serializeNulls;
gson/src/main/java/com/google/gson/Gson.java:140:  final boolean htmlSafe;
gson/src/main/java/com/google/gson/Gson.java:142:  final boolean lenient;
gson/src/main/java/com/google/gson/Gson.java:163:   *   by setting {@link GsonBuilder#serializeNulls()}.</li>
gson/src/main/java/com/google/gson/Gson.java:198:      Map<Type, InstanceCreator<?>> instanceCreators, boolean serializeNulls,
gson/src/main/java/com/google/gson/Gson.java:199:      boolean complexMapKeySerialization, boolean generateNonExecutableGson, boolean htmlSafe,
gson/src/main/java/com/google/gson/Gson.java:200:      boolean prettyPrinting, boolean lenient, boolean serializeSpecialFloatingPointValues,
gson/src/main/java/com/google/gson/Gson.java:210:    this.serializeNulls = serializeNulls;
gson/src/main/java/com/google/gson/Gson.java:213:    this.htmlSafe = htmlSafe;
gson/src/main/java/com/google/gson/Gson.java:215:    this.lenient = lenient;
gson/src/main/java/com/google/gson/Gson.java:310:  public boolean serializeNulls() {
gson/src/main/java/com/google/gson/Gson.java:311:    return serializeNulls;
gson/src/main/java/com/google/gson/Gson.java:314:  public boolean htmlSafe() {
gson/src/main/java/com/google/gson/Gson.java:315:    return htmlSafe;
gson/src/main/java/com/google/gson/Gson.java:707:    writer.setLenient(true);
gson/src/main/java/com/google/gson/Gson.java:709:    writer.setHtmlSafe(htmlSafe);
gson/src/main/java/com/google/gson/Gson.java:711:    writer.setSerializeNulls(serializeNulls);
gson/src/main/java/com/google/gson/Gson.java:721:      writer.setLenient(oldLenient);
gson/src/main/java/com/google/gson/Gson.java:722:      writer.setHtmlSafe(oldHtmlSafe);
gson/src/main/java/com/google/gson/Gson.java:768:    jsonWriter.setSerializeNulls(serializeNulls);
gson/src/main/java/com/google/gson/Gson.java:777:    jsonReader.setLenient(lenient);
gson/src/main/java/com/google/gson/Gson.java:787:    writer.setLenient(true);
gson/src/main/java/com/google/gson/Gson.java:789:    writer.setHtmlSafe(htmlSafe);
gson/src/main/java/com/google/gson/Gson.java:791:    writer.setSerializeNulls(serializeNulls);
gson/src/main/java/com/google/gson/Gson.java:801:      writer.setLenient(oldLenient);
gson/src/main/java/com/google/gson/Gson.java:802:      writer.setHtmlSafe(oldHtmlSafe);
gson/src/main/java/com/google/gson/Gson.java:935:    reader.setLenient(true);
gson/src/main/java/com/google/gson/Gson.java:962:      reader.setLenient(oldLenient);
gson/src/main/java/com/google/gson/Gson.java:1042:    return new StringBuilder("{serializeNulls:")
gson/src/main/java/com/google/gson/Gson.java:1043:        .append(serializeNulls)
gson/src/main/java/com/google/gson/GsonBuilder.java:58: *     .serializeNulls()
gson/src/main/java/com/google/gson/GsonBuilder.java:88:  private boolean serializeNulls = DEFAULT_SERIALIZE_NULLS;
gson/src/main/java/com/google/gson/GsonBuilder.java:97:  private boolean lenient = DEFAULT_LENIENT;
gson/src/main/java/com/google/gson/GsonBuilder.java:120:    this.serializeNulls = gson.serializeNulls;
gson/src/main/java/com/google/gson/GsonBuilder.java:123:    this.escapeHtmlChars = gson.htmlSafe;
gson/src/main/java/com/google/gson/GsonBuilder.java:125:    this.lenient = gson.lenient;
gson/src/main/java/com/google/gson/GsonBuilder.java:195:  public GsonBuilder serializeNulls() {
gson/src/main/java/com/google/gson/GsonBuilder.java:196:    this.serializeNulls = true;
gson/src/main/java/com/google/gson/GsonBuilder.java:423:   * @see JsonReader#setLenient(boolean)
gson/src/main/java/com/google/gson/GsonBuilder.java:425:  public GsonBuilder setLenient() {
gson/src/main/java/com/google/gson/GsonBuilder.java:426:    lenient = true;
gson/src/main/java/com/google/gson/GsonBuilder.java:625:        serializeNulls, complexMapKeySerialization,
gson/src/main/java/com/google/gson/GsonBuilder.java:626:        generateNonExecutableJson, escapeHtmlChars, prettyPrinting, lenient,

~~~

#### 2. bash

~~~
cd /testbed; sed -n 90,330p gson/src/main/java/com/google/gson/Gson.java; echo =======; sed -n 640,1010p gson/src/main/java/com/google/gson/Gson.java; cat gson/src/test/java/com/google/gson/GsonTest.java
~~~

**Result 2**

~~~
exit code 0, 0.2s
 *
 * Gson gson = new Gson();
 * String json = gson.toJson(target, listType);
 * List&lt;String&gt; target2 = gson.fromJson(json, listType);
 * </pre></p>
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
      boolean complexMapKeySerializa
...[15887 characters omitted]...
ram classOfT the class of T
   * @return an object of type T from the string. Returns {@code null} if {@code json} is at EOF.
   * @throws JsonIOException if there was a problem reading from the Reader
   * @throws JsonSyntaxException if json is not a valid representation for an object of type
   * @since 1.2
   */
  public <T> T fromJson(Reader json, Class<T> classOfT) throws JsonSyntaxException, JsonIOException {
    JsonReader jsonReader = newJsonReader(json);
    Object object = fromJson(jsonReader, classOfT);
    assertFullConsumption(object, jsonReader);
    return Primitives.wrap(classOfT).cast(object);
  }

  /**
   * This method deserializes the Json read from the specified reader into an object of the
   * specified type. This method is useful if the specified object is a generic type. For
   * non-generic objects, use {@link #fromJson(Reader, Class)} instead. If you have the Json in a
   * String form instead of a {@link Reader}, use {@link #fromJson(String, Type)} instead.
   *
   * @param <T> the type of the desired object
   * @param json the reader producing Json from which the object is to be deserialized
   * @param typeOfT The specific genericized type of src. You can obtain this type by using the
   * {@link com.google.gson.reflect.TypeToken} class. For example, to get the type for
   * {@code Collection<Foo>}, you should use:
   * <pre>
   * Type typeOfT = new TypeToken&lt;Collection&lt;Foo&gt;&gt;(){}.getType();
   * </pre>
   * @return an object of type T from the json. Returns {@code null} if {@code json} is at EOF.
   * @throws JsonIOException if there was a problem reading from the Reader
   * @throws JsonSyntaxException if json is not a valid representation for an object of type
   * @since 1.2
   */
  @SuppressWarnings("unchecked")
  public <T> T fromJson(Reader json, Type typeOfT) throws JsonIOException, JsonSyntaxException {
    JsonReader jsonReader = newJsonReader(json);
    T object = (T) fromJson(jsonReader, typeOfT);
    assertFullConsumption(object, jsonReader);
    return object;
  }

  private static void assertFullConsumption(Object obj, JsonReader reader) {
    try {
      if (obj != null && reader.peek() != JsonToken.END_DOCUMENT) {
        throw new JsonIOException("JSON document was not fully consumed.");
      }
    } catch (MalformedJsonException e) {
      throw new JsonSyntaxException(e);
    } catch (IOException e) {
      throw new JsonIOException(e);
    }
  }

  /**
   * Reads the next JSON value from {@code reader} and convert it to an object
   * of type {@code typeOfT}. Returns {@code null}, if the {@code reader} is at EOF.
   * Since Type is not parameterized by T, this method is type unsafe and should be used carefully
   *
   * @throws JsonIOException if there was a problem writing to the Reader
   * @throws JsonSyntaxException if json is not a valid representation for an object of type
   */
  @SuppressWarnings("unchecked")
  public <T> T fromJson(JsonReader reader, Type typeOfT) throws JsonIOException, JsonSyntaxException {
    boolean isEmpty = true;
    boolean oldLenient = reader.isLenient();
    reader.setLenient(true);
    try {
      reader.peek();
      isEmpty = false;
      TypeToken<T> typeToken = (TypeToken<T>) TypeToken.get(typeOfT);
      TypeAdapter<T> typeAdapter = getAdapter(typeToken);
      T object = typeAdapter.read(reader);
      return object;
    } catch (EOFException e) {
      /*
       * For compatibility with JSON 1.5 and earlier, we return null for empty
       * documents instead of throwing.
       */
      if (isEmpty) {
        return null;
      }
      throw new JsonSyntaxException(e);
    } catch (IllegalStateException e) {
      throw new JsonSyntaxException(e);
    } catch (IOException e) {
      // TODO(inder): Figure out whether it is indeed right to rethrow this as JsonSyntaxException
      throw new JsonSyntaxException(e);
    } catch (AssertionError e) {
      AssertionError error = new AssertionError("AssertionError (GSON " + GsonBuildConfig.VERSION + "): " + e.getMessage());
      error.initCause(e);
      throw error;
    } finally {
      reader.setLenient(oldLenient);
    }
  }

  /**
   * This method deserializes the Json read from the specified parse tree into an object of the
   * specified type. It is not suitable to use if the specified class is a generic type since it
   * will not have the generic type information because of the Type Erasure feature of Java.
   * Therefore, this method should not be used if the desired type is a generic type. Note that
   * this method works fine if the any of the fields of the specified object are generics, just the
   * object itself should not be a generic type. For the cases when the object is of generic type,
   * invoke {@link #fromJson(JsonElement, Type)}.
   * @param <T> the type of the desired object
   * @param json the root of the parse tree of {@link JsonElement}s from which the object is to
   * be deserialized
   * @param classOfT The class of T
   * @return an object of type T from the json. Returns {@code null} if {@code json} is {@code null}
   * or if {@code json} is empty.
   * @throws JsonSyntaxException if json is not a valid representation for an object of type typeOfT
   * @since 1.3
   */
  public <T> T fromJson(JsonElement json, Class<T> classOfT) throws JsonSyntaxException {
    Object object = fromJson(json, (Type) classOfT);
    return Primitives.wrap(classOfT).cast(object);
  }

  /**
   * This method deserializes the Json read from the specified parse tree into an object of the
   * specified type. This method is useful if the specified object is a generic type. For
   * non-generic objects, use {@link #fromJson(JsonElement, Class)} instead.
   *
   * @param <T> the type of the desired object
   * @param json the root of the parse tree of {@link JsonElement}s from which the object is to
   * be deserialized
   * @param typeOfT The specific genericized type of src. You can obtain this type by using the
   * {@link com.google.gson.reflect.TypeToken} class. For example, to get the type for
   * {@code Collection<Foo>}, you should use:
   * <pre>
   * Type typeOfT = new TypeToken&lt;Collection&lt;Foo&gt;&gt;(){}.getType();
   * </pre>
   * @return an object of type T from the json. Returns {@code null} if {@code json} is {@code null}
   * or if {@code json} is empty.
   * @throws JsonSyntaxException if json is not a valid representation for an object of type typeOfT
   * @since 1.3
   */
  @SuppressWarnings("unchecked")
  public <T> T fromJson(JsonElement json, Type typeOfT) throws JsonSyntaxException {
    if (json == null) {
      return null;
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
import java.io.IOException;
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

    assertEquals(CUSTOM_EXCLUDER, gson.excluder());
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
}

~~~

**Assistant**

~~~
The writer drops both `htmlSafe` and `lenient`, while `newJsonReader` does apply `lenient`. I'll check the docs, the writer's behaviour and the sibling code.
~~~

#### 3. bash

~~~
cd /testbed; sed -n 670,810p gson/src/main/java/com/google/gson/Gson.java; echo ====; sed -n 410,430p gson/src/main/java/com/google/gson/GsonBuilder.java; grep -n -i "lenient\|htmlSafe" -B1 -A1 gson/src/main/java/com/google/gson/stream/JsonWriter.java; git log --oneline -S"newJsonReader" -- gson | cat; git log --oneline -S"newJsonWriter" -- gson | cat; head -30 CHANGELOG.md
~~~

**Result 3**

~~~
exit code 0, 0.6s
    }
  }

  /**
   * This method serializes the specified object, including those of generic types, into its
   * equivalent Json representation. This method must be used if the specified object is a generic
   * type. For non-generic objects, use {@link #toJson(Object, Appendable)} instead.
   *
   * @param src the object for which JSON representation is to be created
   * @param typeOfSrc The specific genericized type of src. You can obtain
   * this type by using the {@link com.google.gson.reflect.TypeToken} class. For example,
   * to get the type for {@code Collection<Foo>}, you should use:
   * <pre>
   * Type typeOfSrc = new TypeToken&lt;Collection&lt;Foo&gt;&gt;(){}.getType();
   * </pre>
   * @param writer Writer to which the Json representation of src needs to be written.
   * @throws JsonIOException if there was a problem writing to the writer
   * @since 1.2
   */
  public void toJson(Object src, Type typeOfSrc, Appendable writer) throws JsonIOException {
    try {
      JsonWriter jsonWriter = newJsonWriter(Streams.writerForAppendable(writer));
      toJson(src, typeOfSrc, jsonWriter);
    } catch (IOException e) {
      throw new JsonIOException(e);
    }
  }

  /**
   * Writes the JSON representation of {@code src} of type {@code typeOfSrc} to
   * {@code writer}.
   * @throws JsonIOException if there was a problem writing to the writer
   */
  @SuppressWarnings("unchecked")
  public void toJson(Object src, Type typeOfSrc, JsonWriter writer) throws JsonIOException {
    TypeAdapter<?> adapter = getAdapter(TypeToken.get(typeOfSrc));
    boolean oldLenient = writer.isLenient();
    writer.setLenient(true);
    boolean oldHtmlSafe = writer.isHtmlSafe();
    writer.setHtmlSafe(htmlSafe);
    boolean oldSerializeNulls = writer.getSerializeNulls();
    writer.setSerializeNulls(serializeNulls);
    try {
      ((TypeAdapter<Object>) adapter).write(writer, src);
    } catch (IOException e) {
      throw new JsonIOException(e);
    } catch (AssertionError e) {
      AssertionError error = new AssertionError("AssertionError (GSON " + GsonBuildConfig.VERSION + "): " + e.getMessage());
      error.initCause(e);
      throw error;
    } finally {
      writer.setLenient(oldLenient);
      writer.setHtmlSafe(oldHtmlSafe);
      writer.setSerializeNulls(oldSerializeNulls);
    }
  }

  /**
   * Converts a tree of {@link JsonElement}s into its equivalent JSON representation.
   *
   * @param jsonElement root of a tree of {@link JsonElement}s
   * @return JSON String representation of the tree
   * @since 1.4
   */
  public String toJson(JsonElement jsonElement) {
    StringWriter writer = new StringWriter();
    toJson(jsonElement, writer);
    return writer.toString();
  }

  /**
   * Writes out the equivalent JSON for a tree of {@link JsonElement}s.
   *
   * @param jsonElement root of a tree of {@link JsonElement}s
   * @param writer Writer to which the Json representation needs to be written
   * @throws JsonIOException if there was a problem writing to the writer
   * @since 1.4
   */
  public void toJson(JsonElement jsonElement, Appendable writer) throws JsonIOException {
    try {
      JsonWriter jsonWriter = newJsonWriter(Streams.writerForAppendable(writer));
      toJson(jsonElement, jsonWriter);
    } catch (IOException e) {
      throw new JsonIOException(e);
    }
  }

  /**
   * Returns a new JSON writer configured for the settings on this Gson instance.
   */
  public JsonWriter newJsonWriter(Writer writer) throws IOException {
    if (generateNonExecutableJson) {
      writer.write(JSON_NON_EXECUTABLE_PREFIX);
    }
    JsonWriter jsonWriter = new JsonWriter(writer);
    if (prettyPrinting) {
      jsonWriter.setIndent("  ");
    }
    jsonWriter.setSerializeNulls(serializeNulls);
    return jsonWriter;
  }

  /**
   * Returns a new JSON reader configured for the settings on this Gson instance.
   */
  public JsonReader newJsonReader(Reader reader) {
    JsonReader jsonReader = new JsonReader(reader);
    jsonReader.setLenient(lenient);
    return jsonReader;
  }

  /**
   * Writes the JSON for {@code jsonElement} to {@code writer}.
   * @throws JsonIOException if there was a problem writing to the writer
   */
  public void toJson(JsonElement jsonElement, JsonWriter writer) throws JsonIOException {
    boolean oldLenient = writer.isLenient();
    writer.setLenient(true);
    boolean oldHtmlSafe = writer.isHtmlSafe();
    writer.setHtmlSafe(htmlSafe);
    boolean oldSerializeNulls = writer.getSerializeNulls();
    writer.setSerializeNulls(serializeNulls);
    try {
      Streams.write(jsonElement, writer);
    } catch (IOException e) {
      throw new JsonIOException(e);
    } catch (AssertionError e) {
      AssertionError error = new AssertionError("AssertionError (GSON " + GsonBuildConfig.VERSION + "): " + e.getMessage());
      error.initCause(e);
      throw error;
    } finally {
      writer.setLenient(oldLenient);
      writer.setHtmlSafe(oldHtmlSafe);
      writer.setSerializeNulls(oldSerializeNulls);
    }
  }

  /**
   * This method deserializes the specified Json into an object of the specified class. It is not
   * suitable to use if the specified class is a generic type since it will not have the generic
   * type information because of the Type Erasure feature of Java. Therefore, this method should not
====
   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
   */
  public GsonBuilder setPrettyPrinting() {
    prettyPrinting = true;
    return this;
  }

  /**
   * By default, Gson is strict and only accepts JSON as specified by
   * <a href="http://www.ietf.org/rfc/rfc4627.txt">RFC 4627</a>. This option makes the parser
   * liberal in what it accepts.
   *
   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
   * @see JsonReader#setLenient(boolean)
   */
  public GsonBuilder setLenient() {
    lenient = true;
    return this;
  }

  /**
184-
185:  private boolean lenient;
186-
187:  private boolean htmlSafe;
188-
--
226-   * href="http://www.ietf.org/rfc/rfc7159.txt">RFC 7159</a>. Setting the writer
227:   * to lenient permits the following:
228-   * <ul>
--
234-   */
235:  public final void setLenient(boolean lenient) {
236:    this.lenient = lenient;
237-  }
--
241-   */
242:  public boolean isLenient() {
243:    return lenient;
244-  }
--
252-   */
253:  public final void setHtmlSafe(boolean htmlSafe) {
254:    this.htmlSafe = htmlSafe;
255-  }
--
260-   */
261:  public final boolean isHtmlSafe() {
262:    return htmlSafe;
263-  }
--
493-    writeDeferredName();
494:    if (!lenient && (Double.isNaN(value) || Double.isInfinite(value))) {
495-      throw new IllegalArgumentException("Numeric values must be finite, but was " + value);
--
527-    String string = value.toString();
528:    if (!lenient
529-        && (string.equals("-Infinity") || string.equals("Infinity") || string.equals("NaN"))) {
--
563-  private void string(String value) throws IOException {
564:    String[] replacements = htmlSafe ? HTML_SAFE_REPLACEMENT_CHARS : REPLACEMENT_CHARS;
565-    out.write('\"');
--
629-    case NONEMPTY_DOCUMENT:
630:      if (!lenient) {
631-        throw new IllegalStateException(
3360c93a Add setting for leniency on Gson instance.
bb7f0b6b Adopt JsonElementWriter in GSON. Add setSerializeNulls() to JsonWriter, so nulls can be skipped from serialization. This does not yet impact JsonElementWriter.
Change Log
==========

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
* Added new test cases (#1638).
* Fixed OSGi metadata generation to work on JavaSE < 9 (#1603).

## Version 2.8.6
_2019-10-04_  [GitHub Diff](https://github.com/google/gson/compare/gson-parent-2.8.5...gson-parent-2.8.6)
 * Added static methods `JsonParser.parseString` and `JsonParser.parseReader` and deprecated instance method `JsonParser.parse`
 * Java 9 module-info support

## Version 2.8.5
_2018-05-21_  [GitHub Diff](https://github.com/google/gson/compare/gson-parent-2.8.4...gson-parent-2.8.5)
 * Print Gson version while throwing AssertionError and IllegalArgumentException
 * Moved `utils.VersionUtils` class to `internal.JavaVersion`. This is a potential backward incompatible change from 2.8.4
 * Fixed issue https://github.com/google/gson/issues/1310 by supporting Debian Java 9


~~~

#### 4. bash

~~~
cd /testbed; grep -rn "new JsonWriter(" --include=*.java gson/src/main extras/src/main proto/src/main; grep -rln "setLenient()\|disableHtmlEscaping\|generateNonExecutableJson" --include=*.java */src/test; grep -n -i "lenient" UserGuide.md README.md; sed -n 330,420p gson/src/main/java/com/google/gson/stream/JsonWriter.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
gson/src/main/java/com/google/gson/JsonElement.java:314:      JsonWriter jsonWriter = new JsonWriter(stringWriter);
gson/src/main/java/com/google/gson/Gson.java:764:    JsonWriter jsonWriter = new JsonWriter(writer);
gson/src/main/java/com/google/gson/stream/JsonWriter.java:80: *     JsonWriter writer = new JsonWriter(new OutputStreamWriter(out, "UTF-8"));
gson/src/main/java/com/google/gson/TypeAdapter.java:141:    JsonWriter writer = new JsonWriter(out);
gson/src/test/java/com/google/gson/MixedStreamTest.java
gson/src/test/java/com/google/gson/functional/LeniencyTest.java
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java
gson/src/test/java/com/google/gson/functional/EscapingTest.java
gson/src/test/java/com/google/gson/functional/SecurityTest.java
  }

  /**
   * Closes the current scope by appending any necessary whitespace and the
   * given bracket.
   */
  private JsonWriter close(int empty, int nonempty, char closeBracket)
      throws IOException {
    int context = peek();
    if (context != nonempty && context != empty) {
      throw new IllegalStateException("Nesting problem.");
    }
    if (deferredName != null) {
      throw new IllegalStateException("Dangling name: " + deferredName);
    }

    stackSize--;
    if (context == nonempty) {
      newline();
    }
    out.write(closeBracket);
    return this;
  }

  private void push(int newTop) {
    if (stackSize == stack.length) {
      stack = Arrays.copyOf(stack, stackSize * 2);
    }
    stack[stackSize++] = newTop;
  }

  /**
   * Returns the value on the top of the stack.
   */
  private int peek() {
    if (stackSize == 0) {
      throw new IllegalStateException("JsonWriter is closed.");
    }
    return stack[stackSize - 1];
  }

  /**
   * Replace the value on the top of the stack with the given value.
   */
  private void replaceTop(int topOfStack) {
    stack[stackSize - 1] = topOfStack;
  }

  /**
   * Encodes the property name.
   *
   * @param name the name of the forthcoming value. May not be null.
   * @return this writer.
   */
  public JsonWriter name(String name) throws IOException {
    if (name == null) {
      throw new NullPointerException("name == null");
    }
    if (deferredName != null) {
      throw new IllegalStateException();
    }
    if (stackSize == 0) {
      throw new IllegalStateException("JsonWriter is closed.");
    }
    deferredName = name;
    return this;
  }

  private void writeDeferredName() throws IOException {
    if (deferredName != null) {
      beforeName();
      string(deferredName);
      deferredName = null;
    }
  }

  /**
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

~~~

**Assistant**

~~~
Tests first, in `GsonTest`: the issue's adapter flow, each setting at its default and customised, and the reader as the sibling.
~~~

#### 5. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonTest.java",
 "old": "  private static final class TestTypeAdapter extends",
 "new": "  /** The way Retrofit's GsonRequestBodyConverter writes a value. */\n  private static String writeWithAdapter(Gson gson, String value) throws IOException {\n    StringWriter writer = new StringWriter();\n    JsonWriter jsonWriter = gson.newJsonWriter(writer);\n    gson.getAdapter(String.class).write(jsonWriter, value);\n    jsonWriter.close();\n    return writer.toString();\n  }\n\n  public void testNewJsonWriter_AdapterOutputMatchesToJson() throws IOException {\n    String value = \"<a href='x'>&=</a>\";\n\n    Gson gson = new Gson();\n    assertEquals(\"\\\"\\\\u003ca href\\\\u003d\\\\u0027x\\\\u0027\\\\u003e\\\\u0026\\\\u003d\\\\u003c/a\\\\u003e\\\"\",\n        writeWithAdapter(gson, value));\n    assertEquals(gson.toJson(value), writeWithAdapter(gson, value));\n\n    gson = new GsonBuilder().disableHtmlEscaping().create();\n    assertEquals(\"\\\"\" + value + \"\\\"\", writeWithAdapter(gson, value));\n    assertEquals(gson.toJson(value), writeWithAdapter(gson, value));\n  }\n\n  public void testNewJsonWriter_Default() throws IOException {\n    StringWriter writer = new StringWriter();\n    JsonWriter jsonWriter = new Gson().newJsonWriter(writer);\n    assertTrue(jsonWriter.isHtmlSafe());\n    assertFalse(jsonWriter.isLenient());\n    assertFalse(jsonWriter.getSerializeNulls());\n\n    jsonWriter.beginObject();\n    jsonWriter.name(\"test\");\n    jsonWriter.nullValue();\n    jsonWriter.name(\"<test2\");\n    jsonWriter.value(true);\n    jsonWriter.endObject();\n\n    try {\n      // Additional top-level value\n      jsonWriter.value(1);\n      fail();\n    } catch (IllegalStateException expected) {\n      assertEquals(\"JSON must have only one top-level value.\", expected.getMessage());\n    }\n\n    jsonWriter.close();\n    assertEquals(\"{\\\"\\\\u003ctest2\\\":true}\", writer.toString());\n  }\n\n  public void testNewJsonWriter_Custom() throws IOException {\n    StringWriter writer = new StringWriter();\n    JsonWriter jsonWriter = new GsonBuilder()\n        .disableHtmlEscaping()\n        .generateNonExecutableJson()\n        .setPrettyPrinting()\n        .serializeNulls()\n        .setLenient()\n        .create()\n        .newJsonWriter(writer);\n    assertFalse(jsonWriter.isHtmlSafe());\n    assertTrue(jsonWriter.isLenient());\n    assertTrue(jsonWriter.getSerializeNulls());\n\n    jsonWriter.beginObject();\n    jsonWriter.name(\"test\");\n    jsonWriter.nullValue();\n    jsonWriter.name(\"<test2\");\n    jsonWriter.value(Double.NaN);\n    jsonWriter.endObject();\n\n    // Additional top-level value\n    jsonWriter.value(1);\n\n    jsonWriter.close();\n    assertEquals(\")]}'\\n{\\n  \\\"test\\\": null,\\n  \\\"<test2\\\": NaN\\n}1\", writer.toString());\n  }\n\n  public void testNewJsonReader_Default() throws IOException {\n    JsonReader jsonReader = new Gson().newJsonReader(new StringReader(\"test\"));\n    assertFalse(jsonReader.isLenient());\n    try {\n      jsonReader.nextString();\n      fail();\n    } catch (MalformedJsonException expected) {\n    }\n    jsonReader.close();\n  }\n\n  public void testNewJsonReader_Custom() throws IOException {\n    JsonReader jsonReader = new GsonBuilder().setLenient().create()\n        .newJsonReader(new StringReader(\"test\"));\n    assertTrue(jsonReader.isLenient());\n    assertEquals(\"test\", jsonReader.nextString());\n    jsonReader.close();\n  }\n\n  private static final class TestTypeAdapter extends"
}
~~~

**Result 5**

~~~
Edited gson/src/test/java/com/google/gson/GsonTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonTest.java",
 "old": "import java.io.IOException;\n",
 "new": "import com.google.gson.stream.MalformedJsonException;\nimport java.io.IOException;\nimport java.io.StringReader;\nimport java.io.StringWriter;\n"
}
~~~

**Result 6**

~~~
Edited gson/src/test/java/com/google/gson/GsonTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson -am -DfailIfNoTests=false -Dtest=GsonTest test 2>&1 | tail -50",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 14.9s
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:495)

[ERROR] com.google.gson.GsonTest.testNewJsonWriter_Custom -- Time elapsed: 0.001 s <<< FAILURE!
junit.framework.AssertionFailedError
	at junit.framework.Assert.fail(Assert.java:55)
	at junit.framework.Assert.assertTrue(Assert.java:22)
	at junit.framework.Assert.assertTrue(Assert.java:31)
	at junit.framework.TestCase.assertTrue(TestCase.java:200)
	at com.google.gson@2.8.9-SNAPSHOT/com.google.gson.GsonTest.testNewJsonWriter_Custom(GsonTest.java:141)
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
	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:316)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:240)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:214)
	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:155)
	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:385)
	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:162)
	at org.apache.maven.surefire.booter.ForkedBooter.run(ForkedBooter.java:507)
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:495)

[ERROR] Failures:
[ERROR]   GsonTest.testNewJsonWriter_AdapterOutputMatchesToJson:95 expected:<"[\u003ca href\u003d\u0027x\u0027\u003e\u0026\u003d\u003c/a\u003e]"> but was:<"[<a href='x'>&=</a>]">
[ERROR]   GsonTest.testNewJsonWriter_Custom:141
[ERROR]   GsonTest.testNewJsonWriter_Default:107
[ERROR] Tests run: 7, Failures: 3, Errors: 0, Skipped: 0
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
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :gson

~~~

**Assistant**

~~~
The three writer tests fail for the reason in the issue, and the reader tests already pass. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "    jsonWriter.setSerializeNulls(serializeNulls);\n    return jsonWriter;",
 "new": "    jsonWriter.setHtmlSafe(htmlSafe);\n    jsonWriter.setLenient(lenient);\n    jsonWriter.setSerializeNulls(serializeNulls);\n    return jsonWriter;"
}
~~~

**Result 8**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "   * Returns a new JSON writer configured for the settings on this Gson instance.\n   */",
 "new": "   * Returns a new JSON writer configured for the settings on this Gson instance.\n   *\n   * <p>The following settings are considered:\n   * <ul>\n   *   <li>{@link GsonBuilder#disableHtmlEscaping()}</li>\n   *   <li>{@link GsonBuilder#generateNonExecutableJson()}</li>\n   *   <li>{@link GsonBuilder#serializeNulls()}</li>\n   *   <li>{@link GsonBuilder#setLenient()}</li>\n   *   <li>{@link GsonBuilder#setPrettyPrinting()}</li>\n   * </ul>\n   */"
}
~~~

**Result 9**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/Gson.java",
 "old": "   * Returns a new JSON reader configured for the settings on this Gson instance.\n   */",
 "new": "   * Returns a new JSON reader configured for the settings on this Gson instance.\n   *\n   * <p>The following settings are considered:\n   * <ul>\n   *   <li>{@link GsonBuilder#setLenient()}</li>\n   * </ul>\n   */"
}
~~~

**Result 10**

~~~
Edited gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "   * liberal in what it accepts.\n   *\n   * @return a reference to this {@code GsonBuilder} object to fulfill the \"Builder\" pattern\n   * @see JsonReader#setLenient(boolean)\n   */",
 "new": "   * liberal in what it accepts. It also applies to writers created by\n   * {@link Gson#newJsonWriter(java.io.Writer)}.\n   *\n   * @return a reference to this {@code GsonBuilder} object to fulfill the \"Builder\" pattern\n   * @see JsonReader#setLenient(boolean)\n   * @see com.google.gson.stream.JsonWriter#setLenient(boolean)\n   */"
}
~~~

**Result 11**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl gson -am -DfailIfNoTests=false test 2>&1 | grep -E \"Tests run:.*(Fail|$)|ERROR|BUILD\" | tail -12; git status --short; git diff gson/src/main",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 17.0s
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s -- in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.google.gson.CommentsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1087, Failures: 0, Errors: 0, Skipped: 1
[INFO] BUILD SUCCESS
 M gson/src/main/java/com/google/gson/Gson.java
 M gson/src/main/java/com/google/gson/GsonBuilder.java
 M gson/src/test/java/com/google/gson/GsonTest.java
diff --git a/gson/src/main/java/com/google/gson/Gson.java b/gson/src/main/java/com/google/gson/Gson.java
index 1511bbb1..8e6df5b3 100644
--- a/gson/src/main/java/com/google/gson/Gson.java
+++ b/gson/src/main/java/com/google/gson/Gson.java
@@ -756,6 +756,15 @@ public final class Gson {

   /**
    * Returns a new JSON writer configured for the settings on this Gson instance.
+   *
+   * <p>The following settings are considered:
+   * <ul>
+   *   <li>{@link GsonBuilder#disableHtmlEscaping()}</li>
+   *   <li>{@link GsonBuilder#generateNonExecutableJson()}</li>
+   *   <li>{@link GsonBuilder#serializeNulls()}</li>
+   *   <li>{@link GsonBuilder#setLenient()}</li>
+   *   <li>{@link GsonBuilder#setPrettyPrinting()}</li>
+   * </ul>
    */
   public JsonWriter newJsonWriter(Writer writer) throws IOException {
     if (generateNonExecutableJson) {
@@ -765,12 +774,19 @@ public final class Gson {
     if (prettyPrinting) {
       jsonWriter.setIndent("  ");
     }
+    jsonWriter.setHtmlSafe(htmlSafe);
+    jsonWriter.setLenient(lenient);
     jsonWriter.setSerializeNulls(serializeNulls);
     return jsonWriter;
   }

   /**
    * Returns a new JSON reader configured for the settings on this Gson instance.
+   *
+   * <p>The following settings are considered:
+   * <ul>
+   *   <li>{@link GsonBuilder#setLenient()}</li>
+   * </ul>
    */
   public JsonReader newJsonReader(Reader reader) {
     JsonReader jsonReader = new JsonReader(reader);
diff --git a/gson/src/main/java/com/google/gson/GsonBuilder.java b/gson/src/main/java/com/google/gson/GsonBuilder.java
index 1874e7de..93d5db6d 100644
--- a/gson/src/main/java/com/google/gson/GsonBuilder.java
+++ b/gson/src/main/java/com/google/gson/GsonBuilder.java
@@ -417,10 +417,12 @@ public final class GsonBuilder {
   /**
    * By default, Gson is strict and only accepts JSON as specified by
    * <a href="http://www.ietf.org/rfc/rfc4627.txt">RFC 4627</a>. This option makes the parser
-   * liberal in what it accepts.
+   * liberal in what it accepts. It also applies to writers created by
+   * {@link Gson#newJsonWriter(java.io.Writer)}.
    *
    * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
    * @see JsonReader#setLenient(boolean)
+   * @see com.google.gson.stream.JsonWriter#setLenient(boolean)
    */
   public GsonBuilder setLenient() {
     lenient = true;

~~~

**Assistant**

~~~
The issue is fixed: `Gson.newJsonWriter` now applies all the writer settings from the `Gson` instance. The full `gson` module test suite passes.

**Cause:** `newJsonWriter` only passed on pretty printing, null serialization and the non-executable prefix. It ignored HTML escaping and leniency. `Gson.toJson(...)` hid this because it sets both itself. Code that writes through a `TypeAdapter` directly, as Retrofit's converter does, got unescaped output.

**Fix (`Gson.java`):** the new writer now also gets the instance's HTML-escaping and lenient settings, matching how `newJsonReader` already handles leniency. I also listed the settings each of these two methods applies in their Javadoc, and noted the writer effect on `GsonBuilder.setLenient()`.

**Tests (`GsonTest`):** these cover the Retrofit-style flow, which now gives the same output as `toJson` with escaping on and off. They also check the default and customised settings for both the writer and the reader. The three writer tests failed before the fix.

**Behaviour changes for callers:**
- **HTML escaping:** code using `newJsonWriter` with a default `Gson` will now see characters like `<`, `>`, `&`, `=` and `'` written as `\u003c` and so on. The JSON means the same, but the raw text differs. `disableHtmlEscaping()` turns this off.
- **Special floating-point values:** `serializeSpecialFloatingPointValues()` alone still doesn't let a writer from `newJsonWriter` output `NaN` or infinities. As before, the writer has to be lenient for that, but `GsonBuilder.setLenient()` now makes it so.
~~~

Session completed.
