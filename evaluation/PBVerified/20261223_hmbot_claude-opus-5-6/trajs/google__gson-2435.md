# google__gson-2435

Local evaluation result: resolved.

Submitted patch SHA-256: `af417d8639ce3bf09a5b81b430e830fb889b2afd75202b21ab149777c69cebd8`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; grep -rln "JsonAdapter\b\|getDelegateAdapter" --include=*.java --include=*.md . ; cat gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java; grep -n "getDelegateAdapter" -B75 -A25 gson/src/main/java/com/google/gson/Gson.java; grep -n "jsonAdapterFactory" -B5 -A5 gson/src/main/java/com/google/gson/Gson.java
~~~

**Result 1**

~~~
exit code 0, 0.5s
1e7625b9 fix: ParseBenchmark json property typo (#2473)
7b8ce2b9 Prevent `TypeToken` from capturing type variables (#2376)
db4a58a4 Revert "Bump org.codehaus.plexus:plexus-utils from 3.5.1 to 4.0.0 (#2468)" (#2469)
97d33f4a Bump org.codehaus.plexus:plexus-utils from 3.5.1 to 4.0.0 (#2468)
77b566ce Fix graal-native-image-test module causing failure for 'Check API compatibility' (#2467)
./gson/src/main/java/com/google/gson/Gson.java
./gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/bind/TreeTypeAdapter.java
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
./gson/src/main/java/com/google/gson/internal/Excluder.java
./gson/src/main/java/com/google/gson/annotations/JsonAdapter.java
./gson/src/test/java/com/google/gson/regression/JsonAdapterNullSafeTest.java
./gson/src/test/java/com/google/gson/functional/RuntimeTypeAdapterFactoryFunctionalTest.java
./gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java
./gson/src/test/java/com/google/gson/functional/DelegateTypeAdapterTest.java
./gson/src/test/java/com/google/gson/functional/Java17RecordTest.java
./gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java
./gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java
./graal-native-image-test/src/test/java/com/google/gson/native_test/ReflectionTest.java
./graal-native-image-test/src/test/java/com/google/gson/native_test/Java17RecordReflectionTest.java
./extras/src/main/java/com/google/gson/typeadapters/RuntimeTypeAdapterFactory.java
./extras/src/main/java/com/google/gson/typeadapters/PostConstructAdapterFactory.java
./extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java
./extras/src/main/java/com/google/gson/interceptors/InterceptorFactory.java
./shrinker-test/src/main/java/com/example/Main.java
./shrinker-test/src/main/java/com/example/ClassWithJsonAdapterAnnotation.java
./shrinker-test/src/main/java/com/example/ClassWithAdapter.java
./shrinker-test/src/main/java/com/example/GenericClasses.java
./shrinker-test/src/test/java/com/google/gson/it/ShrinkingIT.java
./CHANGELOG.md
/*
 * Copyright (C) 2014 Google Inc.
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

import com.google.gson.Gson;
import com.google.gson.JsonDeserializer;
import com.google.gson.JsonSerializer;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.annotations.JsonAdapter;
import com.google.gson.internal.ConstructorConstructor;
import com.google.gson.reflect.TypeToken;

/**
 * Given a type T, looks for the annotation {@link JsonAdapter} and uses an instance of the
 * specified class as the default type adapter.
 *
 * @since 2.3
 */
public final class JsonAdapterAnnotationTypeAdapterFactory implements TypeAdapterFactory {
  private final ConstructorConstructor constructorConstructor;

  public JsonAdapterAnnotationTypeAdapterFactory(ConstructorConstructor constructorConstructor) {
    this.constructorConstructor = constructorConstructor;
  }

  @SuppressWarnings("unchecked") // this is not safe; requires that user has specified correct adapter class for @JsonAdapter
  @Override
  public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> targetType) {
    Class<? super T> rawType = targetType.getRawType();
    JsonAdapter annotation = rawType.getAnnotation(JsonAdapter.class);
    if (annotation == null) {
      return null;
    }
    return (TypeAdapter<T>) getTypeAdapter(constructorConstructor, gson, targetType, annotation);
  }

  TypeAdapter<?> getTypeAdapter(ConstructorConstructor constructorConstructor, Gson gson,
      TypeToken<?> type, JsonAdapter annotation) {
    // TODO: The exception messages created by ConstructorConstructor are currently written in the context of
    // deserialization and for example suggest usage of TypeAdapter, which would not work for @JsonAdapter usage
    Object instance = constructorConstructor.get(TypeToken.get(annotation.value())).construct();

    TypeAdapter<?> typeAdapter;
    boolean nullSafe = annotation.nullSafe();
    if (instance instanceof TypeAdapter) {
      typeAdapter = (TypeAdapter<?>) instance;
    } else if (instance instanceof TypeAdapterFactory) {
      typeAdapter = ((TypeAdapterFactory) instance).create(gson, type);
    } else if (instance instanceof JsonSerializer || instance instanceof JsonDeserializer) {
      JsonSerializer<?> serializer = instance instanceof JsonSerializer
          ? (JsonSerializer<?>) instance
          : null;
      JsonDeserializer<?> deserializer = instance instanceof JsonDeserializer
          ? (JsonDeserializer<?>) instance
          : null;

      @SuppressWarnings({ "unchecked", "rawtypes" })
      TypeAdapter<?> tempAdapter = new TreeTypeAdapter(serializer, deserializer, gson, type, null, nullSafe);
      typeAdapter = tempAdapter;

      nullSafe = false;
    } else {
      throw new IllegalArgumentException("Invalid attempt to bind an instance of "
          + instance.getClass().getName() + " as a @JsonAdapter for " + type.toString()
          + ". @JsonAdapter value must be a TypeAdapter, TypeAdapterFactory,"
          + " JsonSerializer or JsonDeserializer.");
    }

    if (typeAdapter != null && nullSafe) {
      typeAdapter = typeAdapter.nullSafe();
    }

    return typeAdapter;
  }
}
533-   * an adapter for the same type this method may return different {@code TypeAdapter}
534-   * instances. However, that should normally not be an issue because {@code TypeAdapter}
535-   * implementations are supposed to be stateless.
536-   *
537-   * @throws IllegalArgumentException if this Gson instance cannot serialize and
538-   *     deserialize {@code type}.
539-   */
540-  public <T> TypeAdapter<T> getAdapter(TypeToken<T> type) {
541-    Objects.requireNonNull(type, "type must not be null");
542-    TypeAdapter<?> cached = typeTokenCache.get(type);
543-    if (cached != null) {
544-      @SuppressWarnings("unchecked")
545-      TypeAdapter<T> adapter = (TypeAdapter<T>) cached;
546-      return adapter;
547-    }
548-
549-    Map<TypeToken<?>, TypeAdapter<?>> threadCalls = threadLocalAdapterResults.get();
550-    boolean isInitialAdapterRequest = false;
551-    if (threadCalls == null) {
552-      threadCalls = new HashMap<>();
553-      threadLocalAdapterResults.set(threadCalls);
554-      isInitialAdapterRequest = true;
555-    } else {
556-      // the key and value type parameters always agree
557-      @SuppressWarnings("unchecked")
558-      TypeAdapter<T> ongoingCall = (TypeAdapter<T>) threadCalls.get(type);
559-      if (ongoingCall != null) {
560-        return ongoingCall;
561-      }
562-    }
563-
564-    TypeAdapter<T> candidate = null;
565-    try {
566-      FutureTypeAdapter<T> call = new FutureTypeAdapter<>();
567-      threadCalls.put(type, call);
568-
569-      for (TypeAdapterFactory factory : factories) {
570-        candidate = factory.create(this, type);
571-        if (candidate != null) {
572-          call.setDelegate(candidate);
573-          // Replace future adapter with actual adapter
574-          threadCalls.put(type, candidate);
575-          break;
576-        }
577-      }
578-    } finally {
579-      if (isInitialAdapterRequest) {
580-        threadLocalAdapterResults.remove();
581-      }
582-    }
583-
584-    if (candidate == null) {
585-      throw new IllegalArgumentException("GSON (" + GsonBuildConfig.VERSION + ") cannot handle " + type);
586-    }
587-
588-    if (isInitialAdapterRequest) {
589-      /*
590-       * Publish resolved adapters to all threads
591-       * Can only do this for the initial request because cyclic dependency TypeA -> TypeB -> TypeA
592-       * would otherwise publish adapter for TypeB which uses not yet resolved adapter for TypeA
593-       * See https://github.com/google/gson/issues/625
594-       */
595-      typeTokenCache.putAll(threadCalls);
596-    }
597-    return candidate;
598-  }
599-
600-  /**
601-   * This method is used to get an alternate type adapter for the specified type. This is used
602-   * to access a type adapter that is overridden by a {@link TypeAdapterFactory} that you
603-   * may have registered. This features is typically used when you want to register a type
604-   * adapter that does a little bit of work but then delegates further processing to the Gson
605-   * default type adapter. Here is an example:
606-   * <p>Let's say we want to write a type adapter that counts the number of objects being read
607-   *  from or written to JSON. We can achieve this by writing a type adapter factory that uses
608:   *  the <code>getDelegateAdapter</code> method:
609-   *  <pre> {@code
610-   *  class StatsTypeAdapterFactory implements TypeAdapterFactory {
611-   *    public int numReads = 0;
612-   *    public int numWrites = 0;
613-   *    public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {
614:   *      final TypeAdapter<T> delegate = gson.getDelegateAdapter(this, type);
615-   *      return new TypeAdapter<T>() {
616-   *        public void write(JsonWriter out, T value) throws IOException {
617-   *          ++numWrites;
618-   *          delegate.write(out, value);
619-   *        }
620-   *        public T read(JsonReader in) throws IOException {
621-   *          ++numReads;
622-   *          return delegate.read(in);
623-   *        }
624-   *      };
625-   *    }
626-   *  }
627-   *  } </pre>
628-   *  This factory can now be used like this:
629-   *  <pre> {@code
630-   *  StatsTypeAdapterFactory stats = new StatsTypeAdapterFactory();
631-   *  Gson gson = new GsonBuilder().registerTypeAdapterFactory(stats).create();
632-   *  // Call gson.toJson() and fromJson methods on objects
633-   *  System.out.println("Num JSON reads" + stats.numReads);
634-   *  System.out.println("Num JSON writes" + stats.numWrites);
635-   *  }</pre>
636-   *  Note that this call will skip all factories registered before {@code skipPast}. In case of
637-   *  multiple TypeAdapterFactories registered it is up to the caller of this function to insure
638-   *  that the order of registration does not prevent this method from reaching a factory they
639-   *  would expect to reply from this call.
640-   *  Note that since you can not override type adapter factories for String and Java primitive
641-   *  types, our stats factory will not count the number of String or primitives that will be
642-   *  read or written.
643-   * @param skipPast The type adapter factory that needs to be skipped while searching for
644-   *   a matching type adapter. In most cases, you should just pass <i>this</i> (the type adapter
645:   *   factory from where {@code getDelegateAdapter} method is being invoked).
646-   * @param type Type for which the delegate adapter is being searched for.
647-   *
648-   * @since 2.2
649-   */
650:  public <T> TypeAdapter<T> getDelegateAdapter(TypeAdapterFactory skipPast, TypeToken<T> type) {
651-    // Hack. If the skipPast factory isn't registered, assume the factory is being requested via
652-    // our @JsonAdapter annotation.
653-    if (!factories.contains(skipPast)) {
654-      skipPast = jsonAdapterFactory;
655-    }
656-
657-    boolean skipPastFound = false;
658-    for (TypeAdapterFactory factory : factories) {
659-      if (!skipPastFound) {
660-        if (factory == skipPast) {
661-          skipPastFound = true;
662-        }
663-        continue;
664-      }
665-
666-      TypeAdapter<T> candidate = factory.create(this, type);
667-      if (candidate != null) {
668-        return candidate;
669-      }
670-    }
671-    throw new IllegalArgumentException("GSON cannot serialize " + type);
672-  }
673-
674-  /**
675-   * Returns the type adapter for {@code type}.
179-  private final ThreadLocal<Map<TypeToken<?>, TypeAdapter<?>>> threadLocalAdapterResults = new ThreadLocal<>();
180-
181-  private final ConcurrentMap<TypeToken<?>, TypeAdapter<?>> typeTokenCache = new ConcurrentHashMap<>();
182-
183-  private final ConstructorConstructor constructorConstructor;
184:  private final JsonAdapterAnnotationTypeAdapterFactory jsonAdapterFactory;
185-
186-  final List<TypeAdapterFactory> factories;
187-
188-  final Excluder excluder;
189-  final FieldNamingStrategy fieldNamingStrategy;
--
346-    factories.add(TypeAdapters.CLASS_FACTORY);
347-
348-    // type adapters for composite and user-defined types
349-    factories.add(new CollectionTypeAdapterFactory(constructorConstructor));
350-    factories.add(new MapTypeAdapterFactory(constructorConstructor, complexMapKeySerialization));
351:    this.jsonAdapterFactory = new JsonAdapterAnnotationTypeAdapterFactory(constructorConstructor);
352:    factories.add(jsonAdapterFactory);
353-    factories.add(TypeAdapters.ENUM_FACTORY);
354-    factories.add(new ReflectiveTypeAdapterFactory(
355:        constructorConstructor, fieldNamingStrategy, excluder, jsonAdapterFactory, reflectionFilters));
356-
357-    this.factories = Collections.unmodifiableList(factories);
358-  }
359-
360-  /**
--
649-   */
650-  public <T> TypeAdapter<T> getDelegateAdapter(TypeAdapterFactory skipPast, TypeToken<T> type) {
651-    // Hack. If the skipPast factory isn't registered, assume the factory is being requested via
652-    // our @JsonAdapter annotation.
653-    if (!factories.contains(skipPast)) {
654:      skipPast = jsonAdapterFactory;
655-    }
656-
657-    boolean skipPastFound = false;
658-    for (TypeAdapterFactory factory : factories) {
659-      if (!skipPastFound) {

~~~

#### 2. bash

~~~
cd /testbed; cat gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java gson/src/main/java/com/google/gson/internal/bind/TreeTypeAdapter.java gson/src/main/java/com/google/gson/annotations/JsonAdapter.java | grep -v '^ \* \|^import'; ls gson/src/test/java/com/google/gson/functional gson/src/test/java/com/google/gson/internal/bind; git log --oneline -8 -- gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java
~~~

**Result 2**

~~~
exit code 0, 0.2s
/*
 *
 *
 *
 */

package com.google.gson.internal.bind;


/**
 */
public final class ReflectiveTypeAdapterFactory implements TypeAdapterFactory {
  private final ConstructorConstructor constructorConstructor;
  private final FieldNamingStrategy fieldNamingPolicy;
  private final Excluder excluder;
  private final JsonAdapterAnnotationTypeAdapterFactory jsonAdapterFactory;
  private final List<ReflectionAccessFilter> reflectionFilters;

  public ReflectiveTypeAdapterFactory(ConstructorConstructor constructorConstructor,
      FieldNamingStrategy fieldNamingPolicy, Excluder excluder,
      JsonAdapterAnnotationTypeAdapterFactory jsonAdapterFactory,
      List<ReflectionAccessFilter> reflectionFilters) {
    this.constructorConstructor = constructorConstructor;
    this.fieldNamingPolicy = fieldNamingPolicy;
    this.excluder = excluder;
    this.jsonAdapterFactory = jsonAdapterFactory;
    this.reflectionFilters = reflectionFilters;
  }

  private boolean includeField(Field f, boolean serialize) {
    return !excluder.excludeClass(f.getType(), serialize) && !excluder.excludeField(f, serialize);
  }

  /** first element holds the default name */
  @SuppressWarnings("MixedMutabilityReturnType")
  private List<String> getFieldNames(Field f) {
    SerializedName annotation = f.getAnnotation(SerializedName.class);
    if (annotation == null) {
      String name = fieldNamingPolicy.translateName(f);
      return Collections.singletonList(name);
    }

    String serializedName = annotation.value();
    String[] alternates = annotation.alternate();
    if (alternates.length == 0) {
      return Collections.singletonList(serializedName);
    }

    List<String> fieldNames = new ArrayList<>(alternates.length + 1);
    fieldNames.add(serializedName);
    Collections.addAll(fieldNames, alternates);
    return fieldNames;
  }

  @Override
  public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
    Class<? super T> raw = type.getRawType();

    if (!Object.class.isAssignableFrom(raw)) {
      return null; // it's a primitive!
    }

    FilterResult filterResult =
        ReflectionAccessFilterHelper.getFilterResult(reflectionFilters, raw);
    if (filterResult == FilterResult.BLOCK_ALL) {
      throw new JsonIOException(
          "ReflectionAccessFilter does not permit using reflection for " + raw
          + ". Register a TypeAdapter for this type or adjust the access filter.");
    }
    boolean blockInaccessible = filterResult == FilterResult.BLOCK_INACCESSIBLE;

    // If the type is actually a Java Record, we need to use the RecordAdapter instead. This will always be false
    // on JVMs that do not support records.
    if (ReflectionHelper.isRecord(raw)) {
      @SuppressWarnings("unchecked")
      TypeAdapter<T> adapter = (TypeAdapter<T>) new RecordAdapter<>(raw,
          getBoundFields(gson, type, raw, blockInaccessible, true), blockInaccessible);
      return adapter;
    }

    ObjectConstructor<T> constructor = constructorConstructor.get(type);
    return new FieldReflectionAdapter<>(constructor, getBoundFields(gson, type, raw, blockInaccessible, false));
  }

  private static <M extends AccessibleObject & Member> void checkAccessible(Object object, M member) {
    if (!ReflectionAccessFilterHelper.canAccess(member, Modifier.isStatic(member.getModifiers()) ? null : object)) {
      String memberDescription = ReflectionHelper.getAccessibleObjectDescription(member, true);
      throw new JsonIOException(memberDescription + " is not accessible and ReflectionAccessFilter does not"
          + " permit making it accessible. Register a TypeAdapter for the declaring type, adjust the"
          + " access filter or increase the visibility of the element and its declaring type.");
    }
  }

  private BoundField createBoundField(
      final Gson context, final Field field, final Method accessor, final String name,
      final TypeToken<?> fieldType, boolean serialize, boolean deserialize,
      final boolean blockInaccessible) {

    final boolean isPrimitive = Primitives.isPrimitive(fieldType.getRawType());

    int modifiers = field.getModifiers();
    final boolean isStaticFinalField = Modifier.isStatic(modifiers) && Modifier.isFinal(modifiers);

    JsonAdapter annotation = field.getAnnotation(JsonAdapter.class);
    TypeAdapter<?> mapped = null;
    if (annotation != null) {
      // This is not safe; requires that user has specified correct adapter class for @JsonAdapter
      mapped = jsonAdapterFactory.getTypeAdapter(
          constructorConstructor, context, fieldType, annotation);
    }
    final boolean jsonAdapterPresent = mapped != null;
    if (mapped == null) mapped = context.getAdapter(fieldType);

    @SuppressWarnings("unchecked")
    final TypeAdapter<Object> typeAdapter = (TypeAdapter<Object>) mapped;
    final TypeAdapter<Object> writeTypeAdapter;
    if (serialize) {
      writeTypeAdapter = jsonAdapterPresent ? typeAdapter
          : new TypeAdapterRuntimeTypeWrapper<>(context, typeAdapter, fieldType.getType());
    } else {
      // Will never actually be used, but we set it to avoid confusing nullness-analysis tools
      writeTypeAdapter = typeAdapter;
    }
    return new BoundField(name, field, serialize, deserialize) {
      @Override void write(JsonWriter writer, Object source)
          throws IOException, IllegalAccessException {
        if (!serialized) return;
        if (blockInaccessible) {
          if (accessor == null) {
            checkAccessible(source, field);
          } else {
            // Note: This check might actually be redundant because access check for canonical
            // constructor should have failed already
            checkAccessible(source, accessor);
          }
        }

        Object fieldValue;
        if (accessor != null) {
          try {
            fieldValue = accessor.invoke(source);
          } catch (InvocationTargetException e) {
            String accessorDescription = ReflectionHelper.getAccessible
...[13855 characters omitted]...
Java class, and that the order of the"
                + " RecordComponents is the same as the order of the canonical constructor parameters.");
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
      //  IllegalArgumentException should not be possible unless a bad adapter returns objects of the wrong type
      catch (InstantiationException | IllegalArgumentException e) {
        throw new RuntimeException(
            "Failed to invoke constructor '" + ReflectionHelper.constructorToString(constructor) + "'"
            + " with args " + Arrays.toString(accumulator), e);
      }
      catch (InvocationTargetException e) {
        // TODO: JsonParseException ?
        throw new RuntimeException(
            "Failed to invoke constructor '" + ReflectionHelper.constructorToString(constructor) + "'"
            + " with args " + Arrays.toString(accumulator), e.getCause());
      }
    }
  }
}
/*
 *
 *
 *
 */

package com.google.gson.internal.bind;


/**
 */
public final class TreeTypeAdapter<T> extends SerializationDelegatingTypeAdapter<T> {
  private final JsonSerializer<T> serializer;
  private final JsonDeserializer<T> deserializer;
  final Gson gson;
  private final TypeToken<T> typeToken;
  private final TypeAdapterFactory skipPast;
  private final GsonContextImpl context = new GsonContextImpl();
  private final boolean nullSafe;

  /** The delegate is lazily created because it may not be needed, and creating it may fail. */
  private volatile TypeAdapter<T> delegate;

  public TreeTypeAdapter(JsonSerializer<T> serializer, JsonDeserializer<T> deserializer,
      Gson gson, TypeToken<T> typeToken, TypeAdapterFactory skipPast, boolean nullSafe) {
    this.serializer = serializer;
    this.deserializer = deserializer;
    this.gson = gson;
    this.typeToken = typeToken;
    this.skipPast = skipPast;
    this.nullSafe = nullSafe;
  }

  public TreeTypeAdapter(JsonSerializer<T> serializer, JsonDeserializer<T> deserializer,
                         Gson gson, TypeToken<T> typeToken, TypeAdapterFactory skipPast) {
    this(serializer, deserializer, gson, typeToken, skipPast, true);
  }

  @Override public T read(JsonReader in) throws IOException {
    if (deserializer == null) {
      return delegate().read(in);
    }
    JsonElement value = Streams.parse(in);
    if (nullSafe && value.isJsonNull()) {
      return null;
    }
    return deserializer.deserialize(value, typeToken.getType(), context);
  }

  @Override public void write(JsonWriter out, T value) throws IOException {
    if (serializer == null) {
      delegate().write(out, value);
      return;
    }
    if (nullSafe && value == null) {
      out.nullValue();
      return;
    }
    JsonElement tree = serializer.serialize(value, typeToken.getType(), context);
    Streams.write(tree, out);
  }

  private TypeAdapter<T> delegate() {
    // A race might lead to `delegate` being assigned by multiple threads but the last assignment will stick
    TypeAdapter<T> d = delegate;
    return d != null
        ? d
        : (delegate = gson.getDelegateAdapter(skipPast, typeToken));
  }

  /**
   * Returns the type adapter which is used for serialization. Returns {@code this}
   * if this {@code TreeTypeAdapter} has a {@link #serializer}; otherwise returns
   * the delegate.
   */
  @Override public TypeAdapter<T> getSerializationDelegate() {
    return serializer != null ? this : delegate();
  }

  /**
   * Returns a new factory that will match each type against {@code exactType}.
   */
  public static TypeAdapterFactory newFactory(TypeToken<?> exactType, Object typeAdapter) {
    return new SingleTypeFactory(typeAdapter, exactType, false, null);
  }

  /**
   * Returns a new factory that will match each type and its raw type against
   * {@code exactType}.
   */
  public static TypeAdapterFactory newFactoryWithMatchRawType(
      TypeToken<?> exactType, Object typeAdapter) {
    // only bother matching raw types if exact type is a raw type
    boolean matchRawType = exactType.getType() == exactType.getRawType();
    return new SingleTypeFactory(typeAdapter, exactType, matchRawType, null);
  }

  /**
   * Returns a new factory that will match each type's raw type for assignability
   * to {@code hierarchyType}.
   */
  public static TypeAdapterFactory newTypeHierarchyFactory(
      Class<?> hierarchyType, Object typeAdapter) {
    return new SingleTypeFactory(typeAdapter, null, false, hierarchyType);
  }

  private static final class SingleTypeFactory implements TypeAdapterFactory {
    private final TypeToken<?> exactType;
    private final boolean matchRawType;
    private final Class<?> hierarchyType;
    private final JsonSerializer<?> serializer;
    private final JsonDeserializer<?> deserializer;

    SingleTypeFactory(Object typeAdapter, TypeToken<?> exactType, boolean matchRawType,
        Class<?> hierarchyType) {
      serializer = typeAdapter instanceof JsonSerializer
          ? (JsonSerializer<?>) typeAdapter
          : null;
      deserializer = typeAdapter instanceof JsonDeserializer
          ? (JsonDeserializer<?>) typeAdapter
          : null;
      $Gson$Preconditions.checkArgument(serializer != null || deserializer != null);
      this.exactType = exactType;
      this.matchRawType = matchRawType;
      this.hierarchyType = hierarchyType;
    }

    @SuppressWarnings("unchecked") // guarded by typeToken.equals() call
    @Override
    public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {
      boolean matches = exactType != null
          ? exactType.equals(type) || (matchRawType && exactType.getType() == type.getRawType())
          : hierarchyType.isAssignableFrom(type.getRawType());
      return matches
          ? new TreeTypeAdapter<>((JsonSerializer<T>) serializer,
              (JsonDeserializer<T>) deserializer, gson, type, this)
          : null;
    }
  }

  private final class GsonContextImpl implements JsonSerializationContext, JsonDeserializationContext {
    @Override public JsonElement serialize(Object src) {
      return gson.toJsonTree(src);
    }
    @Override public JsonElement serialize(Object src, Type typeOfSrc) {
      return gson.toJsonTree(src, typeOfSrc);
    }
    @Override
    @SuppressWarnings({"unchecked", "TypeParameterUnusedInFormals"})
    public <R> R deserialize(JsonElement json, Type typeOfT) throws JsonParseException {
      return gson.fromJson(json, typeOfT);
    }
  }
}
/*
 *
 *
 *
 */

package com.google.gson.annotations;


/**
 *
 *
 *
 *
 *
 *
 *
 *
 */
// Note that the above example is taken from AdaptAnnotationTest.
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.FIELD})
public @interface JsonAdapter {

  /** Either a {@link TypeAdapter} or {@link TypeAdapterFactory}, or one or both of {@link JsonDeserializer} or {@link JsonSerializer}. */
  Class<?> value();

  /** false, to be able to handle {@code null} values within the adapter, default value is true. */
  boolean nullSafe() default true;

}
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

gson/src/test/java/com/google/gson/internal/bind:
DefaultDateTypeAdapterTest.java
Java17ReflectiveTypeAdapterFactoryTest.java
JsonElementReaderTest.java
JsonTreeReaderTest.java
JsonTreeWriterTest.java
RecursiveTypesResolveTest.java
util
43396e45 Add ProGuard / R8 integration tests & add default ProGuard rules (#2397)
f7a164d9 Fail Maven build on compiler warnings; remove some warning suppressions (#2183)
46b97bf1 Fixed nullSafe usage. (#1555)
5412f214 Printing more debugging information to help track an invalid JsonAdapter. (#1068)
193349f4 made nullSafe wrapper of JsonAdapter optional
2df65502 Don't use ThreadLocals for @JsonAdapter factories and getDelegateAdapter().
943c6742 Removed ThreadLocal for activeJsonAdapterClasses
45511fdd Added support for JsonSerializer/JsonDeserializer for JsonAdapter annotation. JsonAdapter is cached per the type of the JsonAdapter class. Added a test to ensure JsonAdapter works on fields of parameterized types Keep track of registered JsonAdapters and JsonAdapterFactorys in ThreadLocal.

~~~

#### 3. bash

~~~
cd /testbed; cat gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java; sed -n 17,400p gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
/*
 * Copyright (C) 2014 Google Inc.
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

package com.google.gson.functional;

import static com.google.common.truth.Truth.assertThat;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.annotations.JsonAdapter;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.util.Arrays;
import java.util.List;
import org.junit.Test;

/**
 * Functional tests for the {@link com.google.gson.annotations.JsonAdapter} annotation on fields.
 */
public final class JsonAdapterAnnotationOnFieldsTest {
  @Test
  public void testClassAnnotationAdapterTakesPrecedenceOverDefault() {
    Gson gson = new Gson();
    String json = gson.toJson(new Computer(new User("Inderjeet Singh")));
    assertThat(json).isEqualTo("{\"user\":\"UserClassAnnotationAdapter\"}");
    Computer computer = gson.fromJson("{'user':'Inderjeet Singh'}", Computer.class);
    assertThat(computer.user.name).isEqualTo("UserClassAnnotationAdapter");
  }

  @Test
  public void testClassAnnotationAdapterFactoryTakesPrecedenceOverDefault() {
    Gson gson = new Gson();
    String json = gson.toJson(new Gizmo(new Part("Part")));
    assertThat(json).isEqualTo("{\"part\":\"GizmoPartTypeAdapterFactory\"}");
    Gizmo computer = gson.fromJson("{'part':'Part'}", Gizmo.class);
    assertThat(computer.part.name).isEqualTo("GizmoPartTypeAdapterFactory");
  }

  @Test
  public void testRegisteredTypeAdapterTakesPrecedenceOverClassAnnotationAdapter() {
    Gson gson = new GsonBuilder()
        .registerTypeAdapter(User.class, new RegisteredUserAdapter())
        .create();
    String json = gson.toJson(new Computer(new User("Inderjeet Singh")));
    assertThat(json).isEqualTo("{\"user\":\"RegisteredUserAdapter\"}");
    Computer computer = gson.fromJson("{'user':'Inderjeet Singh'}", Computer.class);
    assertThat(computer.user.name).isEqualTo("RegisteredUserAdapter");
  }

  @Test
  public void testFieldAnnotationTakesPrecedenceOverRegisteredTypeAdapter() {
    Gson gson = new GsonBuilder()
      .registerTypeAdapter(Part.class, new TypeAdapter<Part>() {
        @Override public void write(JsonWriter out, Part part) {
          throw new AssertionError();
        }
        @Override public Part read(JsonReader in) {
          throw new AssertionError();
        }
      }).create();
    String json = gson.toJson(new Gadget(new Part("screen")));
    assertThat(json).isEqualTo("{\"part\":\"PartJsonFieldAnnotationAdapter\"}");
    Gadget gadget = gson.fromJson("{'part':'screen'}", Gadget.class);
    assertThat(gadget.part.name).isEqualTo("PartJsonFieldAnnotationAdapter");
  }

  @Test
  public void testFieldAnnotationTakesPrecedenceOverClassAnnotation() {
    Gson gson = new Gson();
    String json = gson.toJson(new Computer2(new User("Inderjeet Singh")));
    assertThat(json).isEqualTo("{\"user\":\"UserFieldAnnotationAdapter\"}");
    Computer2 target = gson.fromJson("{'user':'Interjeet Singh'}", Computer2.class);
    assertThat(target.user.name).isEqualTo("UserFieldAnnotationAdapter");
  }

  private static final class Gadget {
    @JsonAdapter(PartJsonFieldAnnotationAdapter.class)
    final Part part;
    Gadget(Part part) {
      this.part = part;
    }
  }

  private static final class Gizmo {
    @JsonAdapter(GizmoPartTypeAdapterFactory.class)
    final Part part;
    Gizmo(Part part) {
      this.part = part;
    }
  }

  private static final class Part {
    final String name;
    public Part(String name) {
      this.name = name;
    }
  }

  private static class PartJsonFieldAnnotationAdapter extends TypeAdapter<Part> {
    @Override public void write(JsonWriter out, Part part) throws IOException {
      out.value("PartJsonFieldAnnotationAdapter");
    }
    @Override public Part read(JsonReader in) throws IOException {
      String unused = in.nextString();
      return new Part("PartJsonFieldAnnotationAdapter");
    }
  }

  private static class GizmoPartTypeAdapterFactory implements TypeAdapterFactory {
    @Override public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
      return new TypeAdapter<T>() {
        @Override public void write(JsonWriter out, T value) throws IOException {
          out.value("GizmoPartTypeAdapterFactory");
        }
        @SuppressWarnings("unchecked")
        @Override public T read(JsonReader in) throws IOException {
          String unused = in.nextString();
          return (T) new Part("GizmoPartTypeAdapterFactory");
        }
      };
    }
  }

  private static final class Computer {
    final User user;
    Computer(User user) {
      this.user = user;
    }
  }

  @JsonAdapter(UserClassAnnotationAdapter.class)
  private static class User {
    public final String name;
    private User(String name) {
      this.name = name;
    }
  }

  private static class UserClassAnnotationAdapter extends TypeAdapter<User> {
    @Override public void write(JsonWriter out, User user) throws IOException {
      out.value("UserClassAnnotationAdapter");
    }
    @Override public User read(JsonReader in) throws IOException {
      String unused = in.nextString();
      return new User("UserClassAnnotationAdapter");
    }
  }

  private static final class Computer2 {
    // overrides the JsonAdapter annotation of User with this
    @Jso
...[1739 characters omitted]...
tWithOptionalPart gadget = gson.fromJson(fromJson, GadgetWithOptionalPart.class);
    assertThat(gadget.part).isNull();

    String toJson = gson.toJson(gadget);
    assertThat(toJson).doesNotContain("PartJsonFieldAnnotationAdapter");
  }

  private static final class GadgetWithOptionalPart {
    @JsonAdapter(value = PartJsonFieldAnnotationAdapter.class)
    final Part part;

    private GadgetWithOptionalPart(Part part) {
      this.part = part;
    }
  }

  /** Regression test contributed through https://github.com/google/gson/issues/831 */
  @Test
  public void testNonPrimitiveFieldAnnotationTakesPrecedenceOverDefault() {
    Gson gson = new Gson();
    String json = gson.toJson(new GadgetWithOptionalPart(new Part("foo")));
    assertThat(json).isEqualTo("{\"part\":\"PartJsonFieldAnnotationAdapter\"}");
    GadgetWithOptionalPart gadget = gson.fromJson("{'part':'foo'}", GadgetWithOptionalPart.class);
    assertThat(gadget.part.name).isEqualTo("PartJsonFieldAnnotationAdapter");
  }

  /** Regression test contributed through https://github.com/google/gson/issues/831 */
  @Test
  public void testPrimitiveFieldAnnotationTakesPrecedenceOverDefault() {
    Gson gson = new Gson();
    String json = gson.toJson(new GadgetWithPrimitivePart(42));
    assertThat(json).isEqualTo("{\"part\":\"42\"}");
    GadgetWithPrimitivePart gadget = gson.fromJson(json, GadgetWithPrimitivePart.class);
    assertThat(gadget.part).isEqualTo(42);
  }

  private static final class GadgetWithPrimitivePart {
    @JsonAdapter(LongToStringTypeAdapterFactory.class)
    final long part;

    private GadgetWithPrimitivePart(long part) {
      this.part = part;
    }
  }

  private static final class LongToStringTypeAdapterFactory implements TypeAdapterFactory {
    static final TypeAdapter<Long> ADAPTER = new TypeAdapter<Long>() {
      @Override public void write(JsonWriter out, Long value) throws IOException {
        out.value(value.toString());
      }
      @Override public Long read(JsonReader in) throws IOException {
        return in.nextLong();
      }
    };
    @SuppressWarnings("unchecked")
    @Override public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
      Class<?> cls = type.getRawType();
      if (Long.class.isAssignableFrom(cls)) {
        return (TypeAdapter<T>) ADAPTER;
      } else if (long.class.isAssignableFrom(cls)) {
        return (TypeAdapter<T>) ADAPTER;
      }
      throw new IllegalStateException("Non-long field of type " + type
          + " annotated with @JsonAdapter(LongToStringTypeAdapterFactory.class)");
    }
  }

  @Test
  public void testFieldAnnotationWorksForParameterizedType() {
    Gson gson = new Gson();
    String json = gson.toJson(new Gizmo2(Arrays.asList(new Part("Part"))));
    assertThat(json).isEqualTo("{\"part\":\"GizmoPartTypeAdapterFactory\"}");
    Gizmo2 computer = gson.fromJson("{'part':'Part'}", Gizmo2.class);
    assertThat(computer.part.get(0).name).isEqualTo("GizmoPartTypeAdapterFactory");
  }

  private static final class Gizmo2 {
    @JsonAdapter(Gizmo2PartTypeAdapterFactory.class)
    List<Part> part;
    Gizmo2(List<Part> part) {
      this.part = part;
    }
  }

  private static class Gizmo2PartTypeAdapterFactory implements TypeAdapterFactory {
    @Override public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
      return new TypeAdapter<T>() {
        @Override public void write(JsonWriter out, T value) throws IOException {
          out.value("GizmoPartTypeAdapterFactory");
        }
        @SuppressWarnings("unchecked")
        @Override public T read(JsonReader in) throws IOException {
          String unused = in.nextString();
          return (T) Arrays.asList(new Part("GizmoPartTypeAdapterFactory"));
        }
      };
    }
  }
}
package com.google.gson.functional;

import static com.google.common.truth.Truth.assertThat;

import com.google.errorprone.annotations.Keep;
import com.google.gson.Gson;
import com.google.gson.JsonDeserializationContext;
import com.google.gson.JsonDeserializer;
import com.google.gson.JsonElement;
import com.google.gson.JsonParseException;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.gson.annotations.JsonAdapter;
import java.lang.reflect.Type;
import org.junit.Test;

/**
 * Functional tests for the {@link JsonAdapter} annotation on fields where the value is of
 * type {@link JsonSerializer} or {@link JsonDeserializer}.
 */
public final class JsonAdapterSerializerDeserializerTest {

  @Test
  public void testJsonSerializerDeserializerBasedJsonAdapterOnFields() {
    Gson gson = new Gson();
    String json = gson.toJson(new Computer(new User("Inderjeet Singh"), null, new User("Jesse Wilson")));
    assertThat(json).isEqualTo("{\"user1\":\"UserSerializer\",\"user3\":\"UserSerializerDeserializer\"}");
    Computer computer = gson.fromJson("{'user2':'Jesse Wilson','user3':'Jake Wharton'}", Computer.class);
    assertThat(computer.user2.name).isEqualTo("UserSerializer");
    assertThat(computer.user3.name).isEqualTo("UserSerializerDeserializer");
  }

  private static final class Computer {
    @JsonAdapter(UserSerializer.class)
    @Keep
    final User user1;
    @JsonAdapter(UserDeserializer.class)
    @Keep
    final User user2;
    @JsonAdapter(UserSerializerDeserializer.class)
    @Keep
    final User user3;
    Computer(User user1, User user2, User user3) {
      this.user1 = user1;
      this.user2 = user2;
      this.user3 = user3;
    }
  }

  private static final class User {
    public final String name;
    private User(String name) {
      this.name = name;
    }
  }

  private static final class UserSerializer implements JsonSerializer<User> {
    @Override
    public JsonElement serialize(User src, Type typeOfSrc, JsonSerializationContext context) {
      return new JsonPrimitive("UserSerializer");
    }
  }

  private static final class UserDeserializer implements JsonDeserializer<User> {
    @Override
    public User deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context)
        throws JsonParseException {
      return new User("UserSerializer");
    }
  }

  private static final class UserSerializerDeserializer implements JsonSerializer<User>, JsonDeserializer<User> {
    @Override
    public JsonElement serialize(User src, Type typeOfSrc, JsonSerializationContext context) {
      return new JsonPrimitive("UserSerializerDeserializer");
    }
    @Override
    public User deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context)
        throws JsonParseException {
      return new User("UserSerializerDeserializer");
    }
  }

  @Test
  public void testJsonSerializerDeserializerBasedJsonAdapterOnClass() {
    Gson gson = new Gson();
    String json = gson.toJson(new Computer2(new User2("Inderjeet Singh")));
    assertThat(json).isEqualTo("{\"user\":\"UserSerializerDeserializer2\"}");
    Computer2 computer = gson.fromJson("{'user':'Inderjeet Singh'}", Computer2.class);
    assertThat(computer.user.name).isEqualTo("UserSerializerDeserializer2");
  }

  private static final class Computer2 {
    final User2 user;
    Computer2(User2 user) {
      this.user = user;
    }
  }

  @JsonAdapter(UserSerializerDeserializer2.class)
  private static final class User2 {
    public final String name;
    private User2(String name) {
      this.name = name;
    }
  }

  private static final class UserSerializerDeserializer2 implements JsonSerializer<User2>, JsonDeserializer<User2> {
    @Override
    public JsonElement serialize(User2 src, Type typeOfSrc, JsonSerializationContext context) {
      return new JsonPrimitive("UserSerializerDeserializer2");
    }
    @Override
    public User2 deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context)
        throws JsonParseException {
      return new User2("UserSerializerDeserializer2");
    }
  }

  @Test
  public void testDifferentJsonAdaptersForGenericFieldsOfSameRawType() {
    Container c = new Container("Foo", 10);
    Gson gson = new Gson();
    String json = gson.toJson(c);
    assertThat(json).contains("\"a\":\"BaseStringAdapter\"");
    assertThat(json).contains("\"b\":\"BaseIntegerAdapter\"");
  }

  private static final class Container {
    @JsonAdapter(BaseStringAdapter.class)
    @Keep
    Base<String> a;
    @JsonAdapter(BaseIntegerAdapter.class)
    @Keep
    Base<Integer> b;
    Container(String a, int b) {
      this.a = new Base<>(a);
      this.b = new Base<>(b);
    }
  }

  private static final class Base<T> {
    @SuppressWarnings("unused")
    T value;
    Base(T value) {
      this.value = value;
    }
  }

  private static final class BaseStringAdapter implements JsonSerializer<Base<String>> {
    @Override public JsonElement serialize(Base<String> src, Type typeOfSrc, JsonSerializationContext context) {
      return new JsonPrimitive("BaseStringAdapter");
    }
  }

  private static final class BaseIntegerAdapter implements JsonSerializer<Base<Integer>> {
    @Override public JsonElement serialize(Base<Integer> src, Type typeOfSrc, JsonSerializationContext context) {
      return new JsonPrimitive("BaseIntegerAdapter");
    }
  }

  @Test
  public void testJsonAdapterNullSafe() {
    Gson gson = new Gson();
    String json = gson.toJson(new Computer3(null, null));
    assertThat(json).isEqualTo("{\"user1\":\"UserSerializerDeserializer\"}");
    Computer3 computer3 = gson.fromJson("{\"user1\":null, \"user2\":null}", Computer3.class);
    assertThat(computer3.user1.name).isEqualTo("UserSerializerDeserializer");
    assertThat(computer3.user2).isNull();
  }

  private static final class Computer3 {
    @JsonAdapter(value = UserSerializerDeserializer.class, nullSafe = false) final User user1;
    @JsonAdapter(value = UserSerializerDeserializer.class) final User user2;
    Computer3(User user1, User user2) {
      this.user1 = user1;
      this.user2 = user2;
    }
  }
}

~~~

#### 4. bash

~~~
cd /testbed; cat gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java; cat gson/src/test/java/com/google/gson/regression/JsonAdapterNullSafeTest.java; ls gson/src/test/java/com/google/gson/regression; head -30 CHANGELOG.md
~~~

**Result 4**

~~~
exit code 0, 0.2s
/*
 * Copyright (C) 2014 Google Inc.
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

package com.google.gson.functional;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.common.base.Splitter;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonDeserializationContext;
import com.google.gson.JsonDeserializer;
import com.google.gson.JsonElement;
import com.google.gson.JsonParseException;
import com.google.gson.JsonPrimitive;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.annotations.JsonAdapter;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.lang.reflect.Type;
import java.util.List;
import java.util.Locale;
import org.junit.Test;

/**
 * Functional tests for the {@link com.google.gson.annotations.JsonAdapter} annotation on classes.
 */
public final class JsonAdapterAnnotationOnClassesTest {

  @Test
  public void testJsonAdapterInvoked() {
    Gson gson = new Gson();
    String json = gson.toJson(new A("bar"));
    assertThat(json).isEqualTo("\"jsonAdapter\"");

   // Also invoke the JsonAdapter javadoc sample
    json = gson.toJson(new User("Inderjeet", "Singh"));
    assertThat(json).isEqualTo("{\"name\":\"Inderjeet Singh\"}");
    User user = gson.fromJson("{'name':'Joel Leitch'}", User.class);
    assertThat(user.firstName).isEqualTo("Joel");
    assertThat(user.lastName).isEqualTo("Leitch");

    json = gson.toJson(Foo.BAR);
    assertThat(json).isEqualTo("\"bar\"");
    Foo baz = gson.fromJson("\"baz\"", Foo.class);
    assertThat(baz).isEqualTo(Foo.BAZ);
  }

  @Test
  public void testJsonAdapterFactoryInvoked() {
    Gson gson = new Gson();
    String json = gson.toJson(new C("bar"));
    assertThat(json).isEqualTo("\"jsonAdapterFactory\"");
    C c = gson.fromJson("\"bar\"", C.class);
    assertThat(c.value).isEqualTo("jsonAdapterFactory");
  }

  @Test
  public void testRegisteredAdapterOverridesJsonAdapter() {
    TypeAdapter<A> typeAdapter = new TypeAdapter<A>() {
      @Override public void write(JsonWriter out, A value) throws IOException {
        out.value("registeredAdapter");
      }
      @Override public A read(JsonReader in) throws IOException {
        return new A(in.nextString());
      }
    };
    Gson gson = new GsonBuilder()
      .registerTypeAdapter(A.class, typeAdapter)
      .create();
    String json = gson.toJson(new A("abcd"));
    assertThat(json).isEqualTo("\"registeredAdapter\"");
  }

  /**
   * The serializer overrides field adapter, but for deserializer the fieldAdapter is used.
   */
  @Test
  public void testRegisteredSerializerOverridesJsonAdapter() {
    JsonSerializer<A> serializer = new JsonSerializer<A>() {
      @Override public JsonElement serialize(A src, Type typeOfSrc,
          JsonSerializationContext context) {
        return new JsonPrimitive("registeredSerializer");
      }
    };
    Gson gson = new GsonBuilder()
      .registerTypeAdapter(A.class, serializer)
      .create();
    String json = gson.toJson(new A("abcd"));
    assertThat(json).isEqualTo("\"registeredSerializer\"");
    A target = gson.fromJson("abcd", A.class);
    assertThat(target.value).isEqualTo("jsonAdapter");
  }

  /**
   * The deserializer overrides Json adapter, but for serializer the jsonAdapter is used.
   */
  @Test
  public void testRegisteredDeserializerOverridesJsonAdapter() {
    JsonDeserializer<A> deserializer = new JsonDeserializer<A>() {
      @Override public A deserialize(JsonElement json, Type typeOfT,
          JsonDeserializationContext context) throws JsonParseException {
        return new A("registeredDeserializer");
      }
    };
    Gson gson = new GsonBuilder()
      .registerTypeAdapter(A.class, deserializer)
      .create();
    String json = gson.toJson(new A("abcd"));
    assertThat(json).isEqualTo("\"jsonAdapter\"");
    A target = gson.fromJson("abcd", A.class);
    assertThat(target.value).isEqualTo("registeredDeserializer");
  }

  @Test
  public void testIncorrectTypeAdapterFails() {
    try {
      String json = new Gson().toJson(new ClassWithIncorrectJsonAdapter("bar"));
      fail(json);
    } catch (ClassCastException expected) {}
  }

  @Test
  public void testSuperclassTypeAdapterNotInvoked() {
    String json = new Gson().toJson(new B("bar"));
    assertThat(json).doesNotContain("jsonAdapter");
  }

  @Test
  public void testNullSafeObjectFromJson() {
    Gson gson = new Gson();
    NullableClass fromJson = gson.fromJson("null", NullableClass.class);
    assertThat(fromJson).isNull();
  }

  @JsonAdapter(A.JsonAdapter.class)
  private static class A {
    final String value;
    A(String value) {
      this.value = value;
    }
    static final class JsonAdapter extends TypeAdapter<A> {
      @Override public void write(JsonWriter out, A value) throws IOException {
        out.value("jsonAdapter");
      }
      @Override public A read(JsonReader in) throws IOException {
        in.nextString();
        return new A("jsonAdapter");
      }
    }
  }

  @JsonAdapter(C.JsonAdapterFactory.class)
  private static class C {
    final String value;
    C(String value) {
      this.value = value;
    }
    static final class JsonAdapterFactory implements TypeAdapterFactory {
      @Override public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
        return new TypeAdapter<T>() {
          @Override public void write(JsonWriter out, T value) throws IOException {
            out.value("jsonAdapterFactory");
          }
          @SuppressWarnings("unchecked")
          @Override public T read(JsonReader in) throws IOException {
            in.nextString();
            return (T) new C("jsonAdapterFactory");
          }
        };
      }
    }
  }

  private static final class B extends A {
    B(String value) {
      super(value);
    }
  }
  // Note that the type is NOT TypeAdapter<ClassWithIncorrectJsonAdapter> so this
  // should cause error
  @JsonAdapter(A.JsonAdapter.class)
  private static final class ClassWithIncorrectJsonAdapter {
    @SuppressWarnings("unused") final String value;
    ClassWithIncorrectJsonAdapter(String value) {
      this.value = value;
    }
  }

  // This class is used in JsonAdapter Javadoc as an example
  @JsonAdapter(UserJsonAdapter.class)
  private static class User {
    final String firstName, lastName;
    User(String firstName, String lastName) {
      this.firstName = firstName;
      this.lastName = lastName;
    }
  }
  private static class UserJsonAdapter extends TypeAdapter<User> {
    @Override public void write(JsonWriter out, User user) throws IOException {
      // implement write: combine firstName and lastName into name
      out.beginObject();
      out.name("name");
      out.value(user.firstName + " " + user.lastName);
      out.endObject();
      // implement the write method
    }
    @Override public User read(JsonReader in) throws IOException {
      // implement read: split name into firstName and lastName
      in.beginObject();
      in.nextName();
      List<String> nameParts = Splitter.on(" ").splitToList(in.nextString());
      in.endObject();
      return new User(nameParts.get(0), nameParts.get(1));
    }
  }

  @JsonAdapter(value = NullableClassJsonAdapter.class)
  private static class NullableClass {
  }

  private static class NullableClassJsonAdapter extends TypeAdapter<NullableClass> {
    @Override
    public void write(JsonWriter out, NullableClass value) throws IOException {
      out.value("nullable");
    }

    @Override
    public NullableClass read(JsonReader in) throws IOException {
      in.nextString();
      return new NullableClass();
    }
  }

  @JsonAdapter(FooJsonAdapter.class)
  private static enum Foo { BAR, BAZ }
  private static class FooJsonAdapter extends TypeAdapter<Foo> {
    @Override public void write(JsonWriter out, Foo value) throws IOException {
      out.value(value.name().toLowerCase(Locale.US));
    }

    @Override public Foo read(JsonReader in) throws IOException {
      return Foo.valueOf(in.nextString().toUpperCase(Locale.US));
    }
  }

  @Test
  public void testIncorrectJsonAdapterType() {
    try {
      new Gson().toJson(new D());
      fail();
    } catch (IllegalArgumentException expected) {}
  }
  @JsonAdapter(Integer.class)
  private static final class D {
    @SuppressWarnings("unused") final String value = "a";
  }
}
/*
 * Copyright (C) 2016 Google Inc.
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
package com.google.gson.regression;

import static com.google.common.truth.Truth.assertThat;

import com.google.gson.Gson;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.annotations.JsonAdapter;
import com.google.gson.reflect.TypeToken;
import org.junit.Test;

public class JsonAdapterNullSafeTest {
  private final Gson gson = new Gson();

  @Test
  public void testNullSafeBugSerialize() {
    Device device = new Device("ec57803e");
    String unused = gson.toJson(device);
  }

  @Test
  public void testNullSafeBugDeserialize() {
    Device device = gson.fromJson("{'id':'ec57803e2'}", Device.class);
    assertThat(device.id).isEqualTo("ec57803e2");
  }

  @JsonAdapter(Device.JsonAdapterFactory.class)
  private static final class Device {
    String id;
    Device(String id) {
      this.id = id;
    }

    static final class JsonAdapterFactory implements TypeAdapterFactory {
      // The recursiveCall in {@link Device.JsonAdapterFactory} is the source of this bug
      // because we use it to return a null type adapter on a recursive call.
      private static final ThreadLocal<Boolean> recursiveCall = new ThreadLocal<>();

      @Override public <T> TypeAdapter<T> create(final Gson gson, TypeToken<T> type) {
        if (type.getRawType() != Device.class || recursiveCall.get() != null) {
          recursiveCall.set(null); // clear for subsequent use
          return null;
        }
        recursiveCall.set(Boolean.TRUE);
        return gson.getDelegateAdapter(this, type);
      }
    }
  }
}
JsonAdapterNullSafeTest.java
OSGiTest.java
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

**Solver note**

~~~
Factories on fields are skipping every factory up to jsonAdapterFactory, and JsonSerializer/JsonDeserializer field adapters take the same path. I'm checking the remaining callers and docs before writing the tests.


~~~

#### 5. bash

~~~
cd /testbed; grep -rn "getDelegateAdapter(\|new TreeTypeAdapter\|JsonAdapterAnnotationTypeAdapterFactory(\|\.getTypeAdapter(" --include=*.java . ; sed -n 30,115p gson/src/main/java/com/google/gson/annotations/JsonAdapter.java; tail -45 gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java | head -5; grep -n "JsonAdapter" -A25 gson/src/test/java/com/google/gson/functional/Java17RecordTest.java | head -80; grep -rn "JsonAdapter" *.md | grep -v CHANGELOG
~~~

**Result 5**

~~~
exit code 1, 0.5s
./gson/src/main/java/com/google/gson/Gson.java:351:    this.jsonAdapterFactory = new JsonAdapterAnnotationTypeAdapterFactory(constructorConstructor);
./gson/src/main/java/com/google/gson/Gson.java:614:   *      final TypeAdapter<T> delegate = gson.getDelegateAdapter(this, type);
./gson/src/main/java/com/google/gson/Gson.java:650:  public <T> TypeAdapter<T> getDelegateAdapter(TypeAdapterFactory skipPast, TypeToken<T> type) {
./gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:37:  public JsonAdapterAnnotationTypeAdapterFactory(ConstructorConstructor constructorConstructor) {
./gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java:73:      TypeAdapter<?> tempAdapter = new TreeTypeAdapter(serializer, deserializer, gson, type, null, nullSafe);
./gson/src/main/java/com/google/gson/internal/bind/TreeTypeAdapter.java:97:        : (delegate = gson.getDelegateAdapter(skipPast, typeToken));
./gson/src/main/java/com/google/gson/internal/bind/TreeTypeAdapter.java:164:          ? new TreeTypeAdapter<>((JsonSerializer<T>) serializer,
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:158:      mapped = jsonAdapterFactory.getTypeAdapter(
./gson/src/main/java/com/google/gson/internal/Excluder.java:145:            : (delegate = gson.getDelegateAdapter(Excluder.this, type));
./gson/src/test/java/com/google/gson/regression/JsonAdapterNullSafeTest.java:60:        return gson.getDelegateAdapter(this, type);
./gson/src/test/java/com/google/gson/functional/RuntimeTypeAdapterFactoryFunctionalTest.java:47:   * work correctly for {@link Gson#getDelegateAdapter(TypeAdapterFactory, TypeToken)}.
./gson/src/test/java/com/google/gson/functional/RuntimeTypeAdapterFactoryFunctionalTest.java:161:        TypeAdapter<?> delegate = gson.getDelegateAdapter(this, TypeToken.get(entry.getValue()));
./gson/src/test/java/com/google/gson/functional/DelegateTypeAdapterTest.java:35: * Functional tests for {@link Gson#getDelegateAdapter(TypeAdapterFactory, TypeToken)} method.
./gson/src/test/java/com/google/gson/functional/DelegateTypeAdapterTest.java:80:      final TypeAdapter<T> delegate = gson.getDelegateAdapter(this, type);
./extras/src/main/java/com/google/gson/typeadapters/RuntimeTypeAdapterFactory.java:237:      TypeAdapter<?> delegate = gson.getDelegateAdapter(this, TypeToken.get(entry.getValue()));
./extras/src/main/java/com/google/gson/typeadapters/PostConstructAdapterFactory.java:40:                    TypeAdapter<T> delegate = gson.getDelegateAdapter(this, type);
./extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java:95:      final TypeAdapter<T> typeAdapter = gson.getDelegateAdapter(this, type);
./extras/src/main/java/com/google/gson/interceptors/InterceptorFactory.java:37:    TypeAdapter<T> delegate = gson.getDelegateAdapter(this, type);
 * An annotation that indicates the Gson {@link TypeAdapter} to use with a class
 * or field.
 *
 * <p>Here is an example of how this annotation is used:</p>
 * <pre>
 * &#64;JsonAdapter(UserJsonAdapter.class)
 * public class User {
 *   public final String firstName, lastName;
 *   private User(String firstName, String lastName) {
 *     this.firstName = firstName;
 *     this.lastName = lastName;
 *   }
 * }
 * public class UserJsonAdapter extends TypeAdapter&lt;User&gt; {
 *   &#64;Override public void write(JsonWriter out, User user) throws IOException {
 *     // implement write: combine firstName and lastName into name
 *     out.beginObject();
 *     out.name("name");
 *     out.value(user.firstName + " " + user.lastName);
 *     out.endObject();
 *     // implement the write method
 *   }
 *   &#64;Override public User read(JsonReader in) throws IOException {
 *     // implement read: split name into firstName and lastName
 *     in.beginObject();
 *     in.nextName();
 *     String[] nameParts = in.nextString().split(" ");
 *     in.endObject();
 *     return new User(nameParts[0], nameParts[1]);
 *   }
 * }
 * </pre>
 *
 * Since User class specified UserJsonAdapter.class in &#64;JsonAdapter annotation, it
 * will automatically be invoked to serialize/deserialize User instances.
 *
 * <p> Here is an example of how to apply this annotation to a field.
 * <pre>
 * private static final class Gadget {
 *   &#64;JsonAdapter(UserJsonAdapter2.class)
 *   final User user;
 *   Gadget(User user) {
 *     this.user = user;
 *   }
 * }
 * </pre>
 *
 * It's possible to specify different type adapters on a field, that
 * field's type, and in the {@link com.google.gson.GsonBuilder}. Field
 * annotations take precedence over {@code GsonBuilder}-registered type
 * adapters, which in turn take precedence over annotated types.
 *
 * <p>The class referenced by this annotation must be either a {@link
 * TypeAdapter} or a {@link TypeAdapterFactory}, or must implement one
 * or both of {@link JsonDeserializer} or {@link JsonSerializer}.
 * Using {@link TypeAdapterFactory} makes it possible to delegate
 * to the enclosing {@link Gson} instance.
 *
 * <p>{@code Gson} instances might cache the adapter they create for
 * a {@code @JsonAdapter} annotation. It is not guaranteed that a new
 * adapter is created every time the annotated class or field is serialized
 * or deserialized.
 *
 * @since 2.3
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 * @author Jesse Wilson
 */
// Note that the above example is taken from AdaptAnnotationTest.
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.FIELD})
public @interface JsonAdapter {

  /** Either a {@link TypeAdapter} or {@link TypeAdapterFactory}, or one or both of {@link JsonDeserializer} or {@link JsonSerializer}. */
  Class<?> value();

  /** false, to be able to handle {@code null} values within the adapter, default value is true. */
  boolean nullSafe() default true;

}
    @SuppressWarnings("unchecked")
    @Override public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
      Class<?> cls = type.getRawType();
      if (Long.class.isAssignableFrom(cls)) {
        return (TypeAdapter<T>) ADAPTER;
37:import com.google.gson.annotations.JsonAdapter;
38-import com.google.gson.annotations.SerializedName;
39-import com.google.gson.stream.JsonReader;
40-import com.google.gson.stream.JsonWriter;
41-import java.io.IOException;
42-import java.lang.reflect.Type;
43-import org.junit.Test;
44-import org.junit.runner.RunWith;
45-import org.junit.runners.JUnit4;
46-
47-@RunWith(JUnit4.class)
48-public final class Java17RecordTest {
49-  private final Gson gson = new Gson();
50-
51-  @Test
52-  public void testFirstNameIsChosenForSerialization() {
53-    RecordWithCustomNames target = new RecordWithCustomNames("v1", "v2");
54-    // Ensure name1 occurs exactly once, and name2 and name3 don't appear
55-    assertThat(gson.toJson(target)).isEqualTo("{\"name\":\"v1\",\"name1\":\"v2\"}");
56-  }
57-
58-  @Test
59-  public void testMultipleNamesDeserializedCorrectly() {
60-    assertThat(gson.fromJson("{'name':'v1'}", RecordWithCustomNames.class).a).isEqualTo("v1");
61-
62-    // Both name1 and name2 gets deserialized to b
--
355:  public void testJsonAdapterAnnotation() {
356-    record Adapter() implements JsonSerializer<String>, JsonDeserializer<String> {
357-      @Override public String deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context) {
358-        return "deserializer-" + json.getAsString();
359-      }
360-
361-      @Override public JsonElement serialize(String src, Type typeOfSrc, JsonSerializationContext context) {
362-        return new JsonPrimitive("serializer-" + src);
363-      }
364-    }
365-    record LocalRecord(
366:        @JsonAdapter(Adapter.class) String s
367-    ) {}
368-
369-    assertThat(gson.toJson(new LocalRecord("a"))).isEqualTo("{\"s\":\"serializer-a\"}");
370-    assertThat(gson.fromJson("{\"s\":\"a\"}", LocalRecord.class)).isEqualTo(new LocalRecord("deserializer-a"));
371-  }
372-
373-  @Test
374-  public void testClassReflectionFilter() {
375-    record Allowed(int a) {}
376-    record Blocked(int b) {}
377-
378-    Gson gson = new GsonBuilder()
379-        .addReflectionAccessFilter(c -> c == Allowed.class ? FilterResult.ALLOW : FilterResult.BLOCK_ALL)
380-        .create();
381-
382-    String json = gson.toJson(new Allowed(1));
383-    assertThat(json).isEqualTo("{\"a\":1}");
384-
385-    var exception = assertThrows(JsonIOException.class, () -> gson.toJson(new Blocked(1)));
386-    assertThat(exception).hasMessageThat()
387-        .isEqualTo("ReflectionAccessFilter does not permit using reflection for class " + Blocked.class.getName() +
388-            ". Register a TypeAdapter for this type or adjust the access filter.");
389-  }
390-
391-  @Test

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl gson test -Dtest='JsonAdapter*Test,DelegateTypeAdapterTest' -DfailIfNoTests=false) 2>&1 | tail -30; java -version 2>&1 | head -1",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 17.9s
 [proguard] ProGuard, version 7.2.2

real	0m17.279s
user	0m28.473s
sys	0m3.416s
openjdk version "11.0.28" 2025-07-15 LTS

~~~

**Assistant**

~~~
Baseline is green. Now the tests, before any source change.
~~~

#### 7. bash

~~~
cd /testbed; tail -22 gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java; echo ------; tail -14 gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java; echo -----; tail -12 gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java; grep -n "getAdapter\|^import" gson/src/test/java/com/google/gson/GsonTest.java
~~~

**Result 7**

~~~
exit code 0, 0.2s
    @JsonAdapter(Gizmo2PartTypeAdapterFactory.class)
    List<Part> part;
    Gizmo2(List<Part> part) {
      this.part = part;
    }
  }

  private static class Gizmo2PartTypeAdapterFactory implements TypeAdapterFactory {
    @Override public <T> TypeAdapter<T> create(Gson gson, final TypeToken<T> type) {
      return new TypeAdapter<T>() {
        @Override public void write(JsonWriter out, T value) throws IOException {
          out.value("GizmoPartTypeAdapterFactory");
        }
        @SuppressWarnings("unchecked")
        @Override public T read(JsonReader in) throws IOException {
          String unused = in.nextString();
          return (T) Arrays.asList(new Part("GizmoPartTypeAdapterFactory"));
        }
      };
    }
  }
}
------
  }

  @Test
  public void testIncorrectJsonAdapterType() {
    try {
      new Gson().toJson(new D());
      fail();
    } catch (IllegalArgumentException expected) {}
  }
  @JsonAdapter(Integer.class)
  private static final class D {
    @SuppressWarnings("unused") final String value = "a";
  }
}
-----
    assertThat(computer3.user2).isNull();
  }

  private static final class Computer3 {
    @JsonAdapter(value = UserSerializerDeserializer.class, nullSafe = false) final User user1;
    @JsonAdapter(value = UserSerializerDeserializer.class) final User user2;
    Computer3(User user1, User user2) {
      this.user1 = user1;
      this.user2 = user2;
    }
  }
}
19:import static com.google.common.truth.Truth.assertThat;
20:import static org.junit.Assert.assertThrows;
22:import com.google.gson.Gson.FutureTypeAdapter;
23:import com.google.gson.internal.Excluder;
24:import com.google.gson.reflect.TypeToken;
25:import com.google.gson.stream.JsonReader;
26:import com.google.gson.stream.JsonWriter;
27:import com.google.gson.stream.MalformedJsonException;
28:import java.io.IOException;
29:import java.io.StringReader;
30:import java.io.StringWriter;
31:import java.lang.reflect.Field;
32:import java.lang.reflect.Type;
33:import java.text.DateFormat;
34:import java.util.ArrayList;
35:import java.util.Collections;
36:import java.util.HashMap;
37:import java.util.concurrent.CountDownLatch;
38:import java.util.concurrent.atomic.AtomicInteger;
39:import java.util.concurrent.atomic.AtomicReference;
40:import org.junit.Test;
112:    NullPointerException e = assertThrows(NullPointerException.class, () -> gson.getAdapter((TypeToken<?>) null));
145:                  threadAdapter.set(gson.getAdapter(requestedType));
163:    TypeAdapter<?> adapter = gson.getAdapter(requestedType);
170:   * Verifies that two threads calling {@link Gson#getAdapter(TypeToken)} do not see the
225:            TypeAdapter<?> adapter = gson.getAdapter(CustomClass2.class);
243:            TypeAdapter<?> adapter = gson.getAdapter(CustomClass1.class);
258:        otherThreadAdapter.set(gson.getAdapter(CustomClass1.class));
265:    TypeAdapter<?> adapter = gson.getAdapter(CustomClass1.class);

~~~

#### 8. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java",
 "old": "          return (T) Arrays.asList(new Part(\"GizmoPartTypeAdapterFactory\"));\n        }\n      };\n    }\n  }\n}",
 "new": "          return (T) Arrays.asList(new Part(\"GizmoPartTypeAdapterFactory\"));\n        }\n      };\n    }\n  }\n\n  /** Example from https://github.com/google/gson/issues/1028 */\n  @Test\n  public void testFactoryOnMapFieldDelegatesToMapAdapter() {\n    Gson gson = new Gson();\n    Thing thing = new Thing();\n    assertThat(gson.toJson(thing)).isEqualTo(\"{}\");\n\n    thing.data.put(1, \"a\");\n    assertThat(gson.toJson(thing)).isEqualTo(\"{\\\"data\\\":{\\\"1\\\":\\\"a\\\"}}\");\n\n    Thing deserialized = gson.fromJson(\"{\\\"data\\\":{\\\"2\\\":\\\"b\\\"}}\", Thing.class);\n    assertThat(deserialized.data).containsExactly(2, \"b\");\n  }\n\n  private static final class Thing {\n    @JsonAdapter(NonEmptyMapAdapterFactory.class)\n    private final Map<Integer, String> data;\n\n    Thing() {\n      data = new HashMap<>();\n    }\n  }\n\n  private static class NonEmptyMapAdapterFactory implements TypeAdapterFactory {\n    @Override public <T> TypeAdapter<T> create(final Gson gson, final TypeToken<T> type) {\n      if (!Map.class.isAssignableFrom(type.getRawType())) {\n        return null;\n      }\n      final TypeAdapter<T> delegate = gson.getDelegateAdapter(this, type);\n\n      return new TypeAdapter<T>() {\n        @Override public void write(JsonWriter writer, T value) throws IOException {\n          Map<?, ?> map = (Map<?, ?>) value;\n          if (map == null || map.isEmpty()) {\n            writer.nullValue();\n          } else {\n            delegate.write(writer, value);\n          }\n        }\n        @SuppressWarnings(\"unchecked\")\n        @Override public T read(JsonReader reader) throws IOException {\n          T map = delegate.read(reader);\n          return map == null ? (T) new HashMap<Object, Object>() : map;\n        }\n      };\n    }\n  }\n\n  /** Wraps the JSON data of the delegate in <code>{\"custom\": ...}</code> */\n  private static class WrappingFactory implements TypeAdapterFactory {\n    @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {\n      // Only handle the types used by the tests, in case the factory is registered on a GsonBuilder\n      if (type.getRawType() != Part.class && type.getRawType() != User.class\n          && type.getRawType() != List.class && type.getRawType() != String.class\n          && type.getRawType() != int.class) {\n        return null;\n      }\n      return wrap(gson.getDelegateAdapter(this, type));\n    }\n\n    static <T> TypeAdapter<T> wrap(final TypeAdapter<T> delegate) {\n      return new TypeAdapter<T>() {\n        @Override public void write(JsonWriter out, T value) throws IOException {\n          out.beginObject();\n          out.name(\"custom\");\n          delegate.write(out, value);\n          out.endObject();\n        }\n        @Override public T read(JsonReader in) throws IOException {\n          in.beginObject();\n          assertThat(in.nextName()).isEqualTo(\"custom\");\n          T value = delegate.read(in);\n          in.endObject();\n          return value;\n        }\n      };\n    }\n  }\n\n  /** Same as {@link WrappingFactory}, but looks up the delegate when the adapter is used */\n  private static class DelayedWrappingFactory implements TypeAdapterFactory {\n    @Override public <T> TypeAdapter<T> create(final Gson gson, final TypeToken<T> type) {\n      final TypeAdapterFactory factory = this;\n      return new TypeAdapter<T>() {\n        private TypeAdapter<T> delegate() {\n          return WrappingFactory.wrap(gson.getDelegateAdapter(factory, type));\n        }\n        @Override public void write(JsonWriter out, T value) throws IOException {\n          delegate().write(out, value);\n        }\n        @Override public T read(JsonReader in) throws IOException {\n          return delegate().read(in);\n        }\n      };\n    }\n  }\n\n  private static class WithWrappedFields {\n    @JsonAdapter(WrappingFactory.class)\n    List<String> list;\n    @JsonAdapter(WrappingFactory.class)\n    String string;\n    @JsonAdapter(WrappingFactory.class)\n    int number;\n    @JsonAdapter(WrappingFactory.class)\n    Part part;\n  }\n\n  @Test\n  public void testFactoryDelegatesToBuiltInAdapters() {\n    Gson gson = new Gson();\n    WithWrappedFields value = new WithWrappedFields();\n    value.list = Arrays.asList(\"a\", \"b\");\n    value.string = \"s\";\n    value.number = 3;\n    value.part = new Part(\"p\");\n\n    String json = \"{\\\"list\\\":{\\\"custom\\\":[\\\"a\\\",\\\"b\\\"]},\\\"string\\\":{\\\"custom\\\":\\\"s\\\"},\"\n        + \"\\\"number\\\":{\\\"custom\\\":3},\\\"part\\\":{\\\"custom\\\":{\\\"name\\\":\\\"p\\\"}}}\";\n    assertThat(gson.toJson(value)).isEqualTo(json);\n\n    WithWrappedFields deserialized = gson.fromJson(json, WithWrappedFields.class);\n    assertThat(deserialized.list).containsExactly(\"a\", \"b\").inOrder();\n    assertThat(deserialized.string).isEqualTo(\"s\");\n    assertThat(deserialized.number).isEqualTo(3);\n    assertThat(deserialized.part.name).isEqualTo(\"p\");\n  }\n\n  private static class WithDelayedWrappedField {\n    @JsonAdapter(DelayedWrappingFactory.class)\n    List<String> f;\n  }\n\n  @Test\n  public void testFactoryDelegatesToBuiltInAdapters_Delayed() {\n    Gson gson = new Gson();\n    WithDelayedWrappedField value = new WithDelayedWrappedField();\n    value.f = Arrays.asList(\"a\");\n\n    String json = \"{\\\"f\\\":{\\\"custom\\\":[\\\"a\\\"]}}\";\n    assertThat(gson.toJson(value)).isEqualTo(json);\n    assertThat(gson.fromJson(json, WithDelayedWrappedField.class).f).containsExactly(\"a\");\n  }\n\n  private static class WithWrappedPart {\n    @JsonAdapter(WrappingFactory.class)\n    Part f;\n\n    WithWrappedPart(Part f) {\n      this.f = f;\n    }\n  }\n\n  @Test\n  public void testFactoryDelegatesToRegisteredAdapter() {\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapter(Part.class, new PartJsonFieldAnnotationAdapter())\n        .create();\n    assertThat(gson.toJson(new WithWrappedPart(new Part(\"p\"))))\n        .isEqualTo(\"{\\\"f\\\":{\\\"custom\\\":\\\"PartJsonFieldAnnotationAdapter\\\"}}\");\n    assertThat(gson.fromJson(\"{\\\"f\\\":{\\\"custom\\\":\\\"p\\\"}}\", WithWrappedPart.class).f.name)\n        .isEqualTo(\"PartJsonFieldAnnotationAdapter\");\n  }\n\n  private static class WithWrappedUser {\n    @JsonAdapter(WrappingFactory.class)\n    User f;\n  }\n\n  /** Factory on field should delegate to adapter specified by annotation on the class */\n  @Test\n  public void testFactoryDelegatesToClassAnnotationAdapter() {\n    Gson gson = new Gson();\n    WithWrappedUser value = new WithWrappedUser();\n    value.f = new User(\"u\");\n    assertThat(gson.toJson(value))\n        .isEqualTo(\"{\\\"f\\\":{\\\"custom\\\":\\\"UserClassAnnotationAdapter\\\"}}\");\n    assertThat(gson.fromJson(\"{\\\"f\\\":{\\\"custom\\\":\\\"u\\\"}}\", WithWrappedUser.class).f.name)\n        .isEqualTo(\"UserClassAnnotationAdapter\");\n  }\n\n  /** Field and class use separate instances of the same factory class; both should be applied */\n  @Test\n  public void testFactoryOnFieldAndClass() {\n    Gson gson = new Gson();\n    WithFactoryOnFieldAndClass value = new WithFactoryOnFieldAndClass();\n    value.f = new WrappedClass();\n    value.f.i = 1;\n\n    String json = \"{\\\"f\\\":{\\\"custom\\\":{\\\"custom\\\":{\\\"i\\\":1}}}}\";\n    assertThat(gson.toJson(value)).isEqualTo(json);\n    assertThat(gson.fromJson(json, WithFactoryOnFieldAndClass.class).f.i).isEqualTo(1);\n  }\n\n  private static class WithFactoryOnFieldAndClass {\n    @JsonAdapter(DelayedWrappingFactory.class)\n    WrappedClass f;\n  }\n\n  @JsonAdapter(DelayedWrappingFactory.class)\n  private static class WrappedClass {\n    int i;\n  }\n\n  /** Different instances of the same factory class, one of them registered; both should be applied */\n  @Test\n  public void testFactoryDelegates_SameFactoryClassRegistered() {\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapterFactory(new WrappingFactory())\n        .create();\n    String json = \"{\\\"f\\\":{\\\"custom\\\":{\\\"custom\\\":{\\\"name\\\":{\\\"custom\\\":\\\"p\\\"}}}}}\";\n    // String adapter can be overwritten as well\n    assertThat(gson.toJson(new WithWrappedPart(new Part(\"p\")))).isEqualTo(json);\n    assertThat(gson.fromJson(json, WithWrappedPart.class).f.name).isEqualTo(\"p\");\n  }\n\n  /** Same factory instance is registered and used for the annotation; must not recurse endlessly */\n  @Test\n  public void testFactoryDelegates_SameFactoryInstanceRegistered() {\n    final WrappingFactory factory = new WrappingFactory();\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapterFactory(factory)\n        .registerTypeAdapter(WrappingFactory.class, new InstanceCreator<WrappingFactory>() {\n          @Override public WrappingFactory createInstance(Type type) {\n            return factory;\n          }\n        })\n        .create();\n    String json = \"{\\\"f\\\":{\\\"custom\\\":{\\\"name\\\":{\\\"custom\\\":\\\"p\\\"}}}}\";\n    assertThat(gson.toJson(new WithWrappedPart(new Part(\"p\")))).isEqualTo(json);\n    assertThat(gson.fromJson(json, WithWrappedPart.class).f.name).isEqualTo(\"p\");\n  }\n\n  /** Field whose type is the declaring class, i.e. adapter for the field type is still being created */\n  @Test\n  public void testFactoryDelegatesForRecursiveType() {\n    Gson gson = new Gson();\n    Node node = new Node();\n    node.next = new Node();\n\n    String json = \"{\\\"next\\\":{\\\"custom\\\":{}}}\";\n    assertThat(gson.toJson(node)).isEqualTo(json);\n    Node deserialized = gson.fromJson(json, Node.class);\n    assertThat(deserialized.next).isNotNull();\n    assertThat(deserialized.next.next).isNull();\n  }\n\n  private static class Node {\n    @JsonAdapter(DelayedWrappingFactory.class)\n    Node next;\n  }\n}"
}
~~~

**Result 8**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java",
 "old": "import com.google.gson.GsonBuilder;\nimport com.google.gson.TypeAdapter;",
 "new": "import com.google.gson.GsonBuilder;\nimport com.google.gson.InstanceCreator;\nimport com.google.gson.TypeAdapter;"
}
~~~

**Result 9**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java",
 "old": "import java.io.IOException;\nimport java.util.Arrays;\nimport java.util.List;",
 "new": "import java.io.IOException;\nimport java.lang.reflect.Type;\nimport java.util.Arrays;\nimport java.util.HashMap;\nimport java.util.List;\nimport java.util.Map;"
}
~~~

**Result 10**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java",
 "old": "  @JsonAdapter(Integer.class)\n  private static final class D {\n    @SuppressWarnings(\"unused\") final String value = \"a\";\n  }\n}",
 "new": "  @JsonAdapter(Integer.class)\n  private static final class D {\n    @SuppressWarnings(\"unused\") final String value = \"a\";\n  }\n\n  /** Wraps the JSON data of the delegate in <code>{\"custom\": ...}</code> */\n  private static class WrappingFactory implements TypeAdapterFactory {\n    @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {\n      if (type.getRawType() != Wrapped.class) {\n        return null;\n      }\n      return wrap(gson.getDelegateAdapter(this, type));\n    }\n\n    static <T> TypeAdapter<T> wrap(final TypeAdapter<T> delegate) {\n      return new TypeAdapter<T>() {\n        @Override public void write(JsonWriter out, T value) throws IOException {\n          out.beginObject();\n          out.name(\"custom\");\n          delegate.write(out, value);\n          out.endObject();\n        }\n        @Override public T read(JsonReader in) throws IOException {\n          in.beginObject();\n          assertThat(in.nextName()).isEqualTo(\"custom\");\n          T value = delegate.read(in);\n          in.endObject();\n          return value;\n        }\n      };\n    }\n  }\n\n  @JsonAdapter(WrappingFactory.class)\n  private static class Wrapped {\n    String f;\n\n    Wrapped(String f) {\n      this.f = f;\n    }\n  }\n\n  private static void assertWrapped(Gson gson, String json) {\n    assertThat(gson.toJson(new Wrapped(\"a\"))).isEqualTo(json);\n    assertThat(gson.fromJson(json, Wrapped.class).f).isEqualTo(\"a\");\n  }\n\n  @Test\n  public void testDelegatingFactory() {\n    assertWrapped(new Gson(), \"{\\\"custom\\\":{\\\"f\\\":\\\"a\\\"}}\");\n  }\n\n  @JsonAdapter(DelayedWrappingFactory.class)\n  private static class DelayedWrapped {\n    String f;\n\n    DelayedWrapped(String f) {\n      this.f = f;\n    }\n  }\n\n  /** Looks up the delegate when the adapter is used, instead of in {@code create} */\n  private static class DelayedWrappingFactory implements TypeAdapterFactory {\n    @Override public <T> TypeAdapter<T> create(final Gson gson, final TypeToken<T> type) {\n      final TypeAdapterFactory factory = this;\n      return new TypeAdapter<T>() {\n        private TypeAdapter<T> delegate() {\n          return WrappingFactory.wrap(gson.getDelegateAdapter(factory, type));\n        }\n        @Override public void write(JsonWriter out, T value) throws IOException {\n          delegate().write(out, value);\n        }\n        @Override public T read(JsonReader in) throws IOException {\n          return delegate().read(in);\n        }\n      };\n    }\n  }\n\n  @Test\n  public void testDelegatingFactory_Delayed() {\n    Gson gson = new Gson();\n    String json = \"{\\\"custom\\\":{\\\"f\\\":\\\"a\\\"}}\";\n    assertThat(gson.toJson(new DelayedWrapped(\"a\"))).isEqualTo(json);\n    assertThat(gson.fromJson(json, DelayedWrapped.class).f).isEqualTo(\"a\");\n  }\n\n  /** Different instances of the same factory class, one of them registered; both should be applied */\n  @Test\n  public void testDelegatingFactory_SameFactoryClassRegistered() {\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapterFactory(new WrappingFactory())\n        .create();\n    assertWrapped(gson, \"{\\\"custom\\\":{\\\"custom\\\":{\\\"f\\\":\\\"a\\\"}}}\");\n  }\n\n  /** Same factory instance is registered and used for the annotation; must not recurse endlessly */\n  @Test\n  public void testDelegatingFactory_SameFactoryInstanceRegistered() {\n    final WrappingFactory factory = new WrappingFactory();\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapterFactory(factory)\n        .registerTypeAdapter(WrappingFactory.class, new InstanceCreator<WrappingFactory>() {\n          @Override public WrappingFactory createInstance(Type type) {\n            return factory;\n          }\n        })\n        .create();\n    assertWrapped(gson, \"{\\\"custom\\\":{\\\"f\\\":\\\"a\\\"}}\");\n  }\n\n  /** The same type can be wrapped by the class annotation while being used for a generic type */\n  @Test\n  public void testDelegatingFactory_GenericClass() {\n    Gson gson = new Gson();\n    Type stringType = new TypeToken<GenericWrapped<String>>() {}.getType();\n    Type intType = new TypeToken<GenericWrapped<Integer>>() {}.getType();\n    // Use delegates only after adapters for both types have been created\n    TypeAdapter<?> stringAdapter = gson.getAdapter(TypeToken.get(stringType));\n    TypeAdapter<?> intAdapter = gson.getAdapter(TypeToken.get(intType));\n    assertThat(stringAdapter).isNotSameInstanceAs(intAdapter);\n\n    GenericWrapped<String> s = gson.fromJson(\"{\\\"custom\\\":{\\\"t\\\":\\\"1\\\"}}\", stringType);\n    assertThat(s.t).isEqualTo(\"1\");\n    GenericWrapped<Integer> i = gson.fromJson(\"{\\\"custom\\\":{\\\"t\\\":1}}\", intType);\n    assertThat(i.t).isEqualTo(1);\n    assertThat(gson.toJson(i, intType)).isEqualTo(\"{\\\"custom\\\":{\\\"t\\\":1}}\");\n  }\n\n  @JsonAdapter(DelayedWrappingFactory.class)\n  private static class GenericWrapped<T> {\n    T t;\n  }\n}"
}
~~~

**Result 11**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java",
 "old": "import com.google.gson.GsonBuilder;\n",
 "new": "import com.google.gson.GsonBuilder;\nimport com.google.gson.InstanceCreator;\n"
}
~~~

**Result 12**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java",
 "old": "    Computer3(User user1, User user2) {\n      this.user1 = user1;\n      this.user2 = user2;\n    }\n  }\n}",
 "new": "    Computer3(User user1, User user2) {\n      this.user1 = user1;\n      this.user2 = user2;\n    }\n  }\n\n  private static final class ListSerializer implements JsonSerializer<List<Integer>> {\n    @Override\n    public JsonElement serialize(List<Integer> src, Type typeOfSrc, JsonSerializationContext context) {\n      return new JsonPrimitive(\"custom\");\n    }\n  }\n\n  private static final class ListDeserializer implements JsonDeserializer<List<Integer>> {\n    @Override\n    public List<Integer> deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context) {\n      return Arrays.asList(-1);\n    }\n  }\n\n  private static final class WithListSerializer {\n    @JsonAdapter(ListSerializer.class)\n    List<Integer> f = Arrays.asList(1);\n  }\n\n  private static final class WithListDeserializer {\n    @JsonAdapter(ListDeserializer.class)\n    List<Integer> f = Arrays.asList(1);\n  }\n\n  /** If only serializer is specified, the regular adapter should be used for deserialization */\n  @Test\n  public void testSerializerOnFieldDelegatesDeserialization() {\n    Gson gson = new Gson();\n    assertThat(gson.toJson(new WithListSerializer())).isEqualTo(\"{\\\"f\\\":\\\"custom\\\"}\");\n    assertThat(gson.fromJson(\"{\\\"f\\\":[2,3]}\", WithListSerializer.class).f)\n        .containsExactly(2, 3).inOrder();\n  }\n\n  /** If only deserializer is specified, the regular adapter should be used for serialization */\n  @Test\n  public void testDeserializerOnFieldDelegatesSerialization() {\n    Gson gson = new Gson();\n    assertThat(gson.toJson(new WithListDeserializer())).isEqualTo(\"{\\\"f\\\":[1]}\");\n    assertThat(gson.fromJson(\"{\\\"f\\\":[2,3]}\", WithListDeserializer.class).f).containsExactly(-1);\n  }\n\n  @Test\n  public void testDeserializerOnFieldDelegatesToRegisteredAdapter() {\n    Gson gson = new GsonBuilder()\n        .registerTypeAdapter(User.class, new UserSerializer())\n        .create();\n    assertThat(gson.toJson(new WithUserDeserializer())).isEqualTo(\"{\\\"f\\\":\\\"UserSerializer\\\"}\");\n  }\n\n  private static final class WithUserDeserializer {\n    @JsonAdapter(UserDeserializer.class)\n    @Keep\n    final User f = new User(\"a\");\n  }\n\n  /** Delegate for class annotation must not be the adapter for the annotation itself */\n  @Test\n  public void testSerializerOrDeserializerOnClassDelegates() {\n    Gson gson = new Gson();\n    assertThat(gson.toJson(new WithSerializerOnClass())).isEqualTo(\"\\\"custom\\\"\");\n    assertThat(gson.fromJson(\"{\\\"i\\\":2}\", WithSerializerOnClass.class).i).isEqualTo(2);\n\n    assertThat(gson.toJson(new WithDeserializerOnClass())).isEqualTo(\"{\\\"i\\\":1}\");\n    assertThat(gson.fromJson(\"{\\\"i\\\":2}\", WithDeserializerOnClass.class).i).isEqualTo(-1);\n  }\n\n  @JsonAdapter(WithSerializerOnClass.Serializer.class)\n  private static final class WithSerializerOnClass {\n    int i = 1;\n\n    static final class Serializer implements JsonSerializer<WithSerializerOnClass> {\n      @Override\n      public JsonElement serialize(WithSerializerOnClass src, Type typeOfSrc, JsonSerializationContext context) {\n        return new JsonPrimitive(\"custom\");\n      }\n    }\n  }\n\n  @JsonAdapter(WithDeserializerOnClass.Deserializer.class)\n  private static final class WithDeserializerOnClass {\n    int i = 1;\n\n    static final class Deserializer implements JsonDeserializer<WithDeserializerOnClass> {\n      @Override\n      public WithDeserializerOnClass deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context) {\n        WithDeserializerOnClass result = new WithDeserializerOnClass();\n        result.i = -1;\n        return result;\n      }\n    }\n  }\n}"
}
~~~

**Result 13**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java",
 "old": "import java.lang.reflect.Type;\n",
 "new": "import java.lang.reflect.Type;\nimport java.util.Arrays;\nimport java.util.List;\n"
}
~~~

**Result 14**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java",
 "old": "import com.google.gson.Gson;\n",
 "new": "import com.google.gson.Gson;\nimport com.google.gson.GsonBuilder;\n"
}
~~~

**Result 15**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson test -Dtest='JsonAdapter*Test,DelegateTypeAdapterTest' -DfailIfNoTests=false 2>&1 | grep -v \"^\\sat\\|^$\" | cut -c1-260 | head -70",
 "timeout_s": 600
}
~~~

**Result 16**

~~~
exit code 0, 38.4s
 [proguard] ProGuard, version 7.2.2
[ERROR] Tests run: 14, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 0.126 s <<< FAILURE! -- in com.google.gson.functional.JsonAdapterAnnotationOnClassesTest
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnClassesTest.testDelegatingFactory_SameFactoryInstanceRegistered -- Time elapsed: 0.076 s <<< ERROR!
java.lang.StackOverflowError
[ERROR] Tests run: 19, Failures: 6, Errors: 1, Skipped: 0, Time elapsed: 0.133 s <<< FAILURE! -- in com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest.testFactoryOnFieldAndClass -- Time elapsed: 0.077 s <<< FAILURE!
value of: toJson(...)
expected: {"f":{"custom":{"custom":{"i":1}}}}
but was : {"f":{"custom":{"i":1}}}
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest.testFactoryDelegatesToBuiltInAdapters_Delayed -- Time elapsed: 0.003 s <<< FAILURE!
value of: toJson(...)
expected: {"f":{"custom":["a"]}}
but was : {"f":{"custom":{}}}
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest.testFactoryDelegates_SameFactoryClassRegistered -- Time elapsed: 0.006 s <<< FAILURE!
value of: toJson(...)
expected: {"f":{"custom":{"custom":{"name":{"custom":"p"}}}}}
but was : {"f":{"custom":{"name":{"custom":"p"}}}}
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest.testFactoryDelegatesToClassAnnotationAdapter -- Time elapsed: 0.001 s <<< FAILURE!
value of: toJson(...)
expected: {"f":{"custom":"UserClassAnnotationAdapter"}}
but was : {"f":{"custom":{"name":"u"}}}
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest.testFactoryDelegatesToBuiltInAdapters -- Time elapsed: 0.007 s <<< ERROR!
com.google.gson.JsonIOException:
Failed making field 'java.lang.String#value' accessible; either increase its visibility or write a custom TypeAdapter for its declaring type.
See https://github.com/google/gson/blob/main/Troubleshooting.md#reflection-inaccessible
Caused by: java.lang.reflect.InaccessibleObjectException: Unable to make field private final byte[] java.lang.String.value accessible: module java.base does not "opens java.lang" to unnamed module @22e357dc
	... 42 more
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest.testFactoryDelegatesToRegisteredAdapter -- Time elapsed: 0.005 s <<< FAILURE!
value of: toJson(...)
expected: {"f":{"custom":"PartJsonFieldAnnotationAdapter"}}
but was : {"f":{"custom":{"name":"p"}}}
[ERROR] com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest.testFactoryOnMapFieldDelegatesToMapAdapter -- Time elapsed: 0.005 s <<< FAILURE!
value of: toJson(...)
expected: {"data":{"1":"a"}}
but was : {"data":{}}
[ERROR] Tests run: 8, Failures: 2, Errors: 1, Skipped: 0, Time elapsed: 0.025 s <<< FAILURE! -- in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[ERROR] com.google.gson.functional.JsonAdapterSerializerDeserializerTest.testDeserializerOnFieldDelegatesToRegisteredAdapter -- Time elapsed: 0.009 s <<< FAILURE!
value of: toJson(...)
expected: {"f":"UserSerializer"}
but was : {"f":{"name":"a"}}
[ERROR] com.google.gson.functional.JsonAdapterSerializerDeserializerTest.testDeserializerOnFieldDelegatesSerialization -- Time elapsed: 0.004 s <<< FAILURE!
value of: toJson(...)
expected: {"f":[1]}
but was : {"f":{}}
[ERROR] com.google.gson.functional.JsonAdapterSerializerDeserializerTest.testSerializerOnFieldDelegatesDeserialization -- Time elapsed: 0.001 s <<< ERROR!
com.google.gson.JsonSyntaxException:
java.lang.IllegalStateException: Expected BEGIN_OBJECT but was BEGIN_ARRAY at line 1 column 7 path $.f
See https://github.com/google/gson/blob/main/Troubleshooting.md#unexpected-json-structure
Caused by: java.lang.IllegalStateException: Expected BEGIN_OBJECT but was BEGIN_ARRAY at line 1 column 7 path $.f
See https://github.com/google/gson/blob/main/Troubleshooting.md#unexpected-json-structure
	... 37 more
[ERROR] Failures:
[ERROR]   JsonAdapterAnnotationOnFieldsTest.testFactoryDelegatesToBuiltInAdapters_Delayed:461 value of: toJson(...)
expected: {"f":{"custom":["a"]}}
but was : {"f":{"custom":{}}}
[ERROR]   JsonAdapterAnnotationOnFieldsTest.testFactoryDelegatesToClassAnnotationAdapter:497 value of: toJson(...)
expected: {"f":{"custom":"UserClassAnnotationAdapter"}}
but was : {"f":{"custom":{"name":"u"}}}
[ERROR]   JsonAdapterAnnotationOnFieldsTest.testFactoryDelegatesToRegisteredAdapter:480 value of: toJson(...)
expected: {"f":{"custom":"PartJsonFieldAnnotationAdapter"}}
but was : {"f":{"custom":{"name":"p"}}}
[ERROR]   JsonAdapterAnnotationOnFieldsTest.testFactoryDelegates_SameFactoryClassRegistered:533 value of: toJson(...)
expected: {"f":{"custom":{"custom":{"name":{"custom":"p"}}}}}
but was : {"f":{"custom":{"name":{"custom":"p"}}}}
[ERROR]   JsonAdapterAnnotationOnFieldsTest.testFactoryOnFieldAndClass:511 value of: toJson(...)
expected: {"f":{"custom":{"custom":{"i":1}}}}
but was : {"f":{"custom":{"i":1}}}
[ERROR]   JsonAdapterAnnotationOnFieldsTest.testFactoryOnMapFieldDelegatesToMapAdapter:329 value of: toJson(...)
expected: {"data":{"1":"a"}}
but was : {"data":{}}

~~~

**Solver note**

~~~
The failures all trace back to the issue's cause, and the behaviour-preserving tests pass. Next I'll make `getDelegateAdapter` skip `jsonAdapterFactory` only when the factory comes from the class annotation.


~~~

#### 17. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java",
 "old": "  private final ConstructorConstructor constructorConstructor;\n\n  public JsonAdapterAnnotationTypeAdapterFactory(ConstructorConstructor constructorConstructor) {\n    this.constructorConstructor = constructorConstructor;\n  }\n\n  @SuppressWarnings(\"unchecked\") // this is not safe; requires that user has specified correct adapter class for @JsonAdapter\n  @Override\n  public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> targetType) {\n    Class<? super T> rawType = targetType.getRawType();\n    JsonAdapter annotation = rawType.getAnnotation(JsonAdapter.class);\n    if (annotation == null) {\n      return null;\n    }\n    return (TypeAdapter<T>) getTypeAdapter(constructorConstructor, gson, targetType, annotation);\n  }\n\n  TypeAdapter<?> getTypeAdapter(ConstructorConstructor constructorConstructor, Gson gson,\n      TypeToken<?> type, JsonAdapter annotation) {\n    // TODO: The exception messages created by ConstructorConstructor are currently written in the context of\n    // deserialization and for example suggest usage of TypeAdapter, which would not work for @JsonAdapter usage\n    Object instance = constructorConstructor.get(TypeToken.get(annotation.value())).construct();\n\n    TypeAdapter<?> typeAdapter;\n    boolean nullSafe = annotation.nullSafe();\n    if (instance instanceof TypeAdapter) {\n      typeAdapter = (TypeAdapter<?>) instance;\n    } else if (instance instanceof TypeAdapterFactory) {\n      typeAdapter = ((TypeAdapterFactory) instance).create(gson, type);\n    } else if",
 "new": "  /**\n   * Factory which only acts as {@code skipPast} argument for {@link Gson#getDelegateAdapter},\n   * for annotations which don't specify a {@link TypeAdapterFactory}.\n   */\n  private static class DummyTypeAdapterFactory implements TypeAdapterFactory {\n    @Override\n    public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {\n      throw new AssertionError(\"Factory should not be used\");\n    }\n  }\n\n  /** {@code skipPast} for a {@link TreeTypeAdapter} created for {@code @JsonAdapter} on a class. */\n  private static final TypeAdapterFactory TREE_TYPE_CLASS_DUMMY_FACTORY = new DummyTypeAdapterFactory();\n\n  /** {@code skipPast} for a {@link TreeTypeAdapter} created for {@code @JsonAdapter} on a field. */\n  private static final TypeAdapterFactory TREE_TYPE_FIELD_DUMMY_FACTORY = new DummyTypeAdapterFactory();\n\n  private final ConstructorConstructor constructorConstructor;\n\n  /**\n   * For a class annotated with {@code @JsonAdapter}, where the annotation specifies a\n   * {@link TypeAdapterFactory}, stores the factory instance. Always using the same instance for a\n   * class allows {@link #isClassJsonAdapterFactory} to recognize it.\n   */\n  private final ConcurrentMap<Class<?>, TypeAdapterFactory> classFactories = new ConcurrentHashMap<>();\n\n  public JsonAdapterAnnotationTypeAdapterFactory(ConstructorConstructor constructorConstructor) {\n    this.constructorConstructor = constructorConstructor;\n  }\n\n  @SuppressWarnings(\"unchecked\") // this is not safe; requires that user has specified correct adapter class for @JsonAdapter\n  @Override\n  public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> targetType) {\n    Class<? super T> rawType = targetType.getRawType();\n    JsonAdapter annotation = rawType.getAnnotation(JsonAdapter.class);\n    if (annotation == null) {\n      return null;\n    }\n    return (TypeAdapter<T>) getTypeAdapter(constructorConstructor, gson, targetType, annotation, true);\n  }\n\n  private static Object createInstance(ConstructorConstructor constructorConstructor, JsonAdapter annotation) {\n    // TODO: The exception messages created by ConstructorConstructor are currently written in the context of\n    // deserialization and for example suggest usage of TypeAdapter, which would not work for @JsonAdapter usage\n    return constructorConstructor.get(TypeToken.get(annotation.value())).construct();\n  }\n\n  /**\n   * Stores the factory for the annotated class, unless there is already one. Returns the\n   * factory which should be used for the class.\n   */\n  private TypeAdapterFactory storeClassFactory(Class<?> rawType, TypeAdapterFactory factory) {\n    // Multiple threads might concurrently create a factory; all of them have to use the same one\n    TypeAdapterFactory existing = classFactories.putIfAbsent(rawType, factory);\n    return existing != null ? existing : factory;\n  }\n\n  /**\n   * Returns whether {@code factory} is the factory used for a {@code @JsonAdapter} annotation\n   * placed on the class of {@code type} (as opposed to an annotation placed on a field).\n   */\n  public boolean isClassJsonAdapterFactory(TypeToken<?> type, TypeAdapterFactory factory) {\n    if (factory == TREE_TYPE_CLASS_DUMMY_FACTORY) {\n      return true;\n    }\n\n    // Uses raw type to match behavior of `create`\n    Class<?> rawType = type.getRawType();\n    TypeAdapterFactory classFactory = classFactories.get(rawType);\n    if (classFactory == null) {\n      // The adapter for the class might not have been requested yet; the result must not depend on that.\n      // This matters when an InstanceCreator provides a factory which is also registered on the GsonBuilder.\n      JsonAdapter annotation = rawType.getAnnotation(JsonAdapter.class);\n      if (annotation == null || !annotation.value().isInstance(factory)) {\n        return false;\n      }\n      Object instance = createInstance(constructorConstructor, annotation);\n      // Same precedence as in `getTypeAdapter`\n      if (instance instanceof TypeAdapter || !(instance instanceof TypeAdapterFactory)) {\n        return false;\n      }\n      classFactory = storeClassFactory(rawType, (TypeAdapterFactory) instance);\n    }\n    return classFactory == factory;\n  }\n\n  TypeAdapter<?> getTypeAdapter(ConstructorConstructor constructorConstructor, Gson gson,\n      TypeToken<?> type, JsonAdapter annotation, boolean isClassAnnotation) {\n    Object instance = createInstance(constructorConstructor, annotation);\n\n    TypeAdapter<?> typeAdapter;\n    boolean nullSafe = annotation.nullSafe();\n    if (instance instanceof TypeAdapter) {\n      typeAdapter = (TypeAdapter<?>) instance;\n    } else if (instance instanceof TypeAdapterFactory) {\n      TypeAdapterFactory factory = (TypeAdapterFactory) instance;\n      if (isClassAnnotation) {\n        factory = storeClassFactory(type.getRawType(), factory);\n      }\n      typeAdapter = factory.create(gson, type);\n    } else if"
}
~~~

**Result 17**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java",
 "old": "      @SuppressWarnings({ \"unchecked\", \"rawtypes\" })\n      TypeAdapter<?> tempAdapter = new TreeTypeAdapter(serializer, deserializer, gson, type, null, nullSafe);",
 "new": "      // Allows Gson.getDelegateAdapter to differentiate between annotation on class and on field\n      TypeAdapterFactory skipPast = isClassAnnotation\n          ? TREE_TYPE_CLASS_DUMMY_FACTORY\n          : TREE_TYPE_FIELD_DUMMY_FACTORY;\n      @SuppressWarnings({ \"unchecked\", \"rawtypes\" })\n      TypeAdapter<?> tempAdapter = new TreeTypeAdapter(serializer, deserializer, gson, type, skipPast, nullSafe);"
}
~~~

**Result 18**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java",
 "old": "import com.google.gson.reflect.TypeToken;\n",
 "new": "import com.google.gson.reflect.TypeToken;\nimport java.util.concurrent.ConcurrentHashMap;\nimport java.util.concurrent.ConcurrentMap;\n"
}
~~~

**Result 19**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java",
 "old": "          constructorConstructor, context, fieldType, annotation);",
 "new": "          constructorConstructor, context, fieldType, annotation, false);"
}
~~~

**Result 20**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/Gson.java",
 "old": "    // Hack. If the skipPast factory isn't registered, assume the factory is being requested via\n    // our @JsonAdapter annotation.\n    if (!factories.contains(skipPast)) {\n      skipPast = jsonAdapterFactory;\n    }\n",
 "new": "    Objects.requireNonNull(skipPast, \"skipPast must not be null\");\n    Objects.requireNonNull(type, \"type must not be null\");\n\n    // The factory specified by @JsonAdapter on a class is not registered itself; it is used by jsonAdapterFactory\n    if (jsonAdapterFactory.isClassJsonAdapterFactory(type, skipPast)) {\n      skipPast = jsonAdapterFactory;\n    }\n"
}
~~~

**Result 21**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/Gson.java",
 "old": "        return candidate;\n      }\n    }\n    throw new IllegalArgumentException(\"GSON cannot serialize \" + type);\n  }",
 "new": "        return candidate;\n      }\n    }\n\n    if (skipPastFound) {\n      throw new IllegalArgumentException(\"GSON cannot serialize \" + type);\n    }\n    // skipPast is not registered, so it is probably a factory specified by @JsonAdapter on a field. That\n    // takes precedence over all registered factories, therefore none of them must be skipped.\n    return getAdapter(type);\n  }"
}
~~~

**Result 22**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/Gson.java",
 "old": "   *  read or written.\n   * @param skipPast The",
 "new": "   *  read or written.\n   *  <p>If {@code skipPast} is a factory which has been specified by a\n   *  {@link com.google.gson.annotations.JsonAdapter @JsonAdapter} annotation on the class of\n   *  {@code type}, the adapter which would be used without that annotation is returned, ignoring any\n   *  factories registered on the {@code GsonBuilder}. If {@code skipPast} is neither such a factory\n   *  nor registered, for example because it has been specified by a {@code @JsonAdapter} annotation\n   *  on a field, no factory is skipped and the result is the same as for {@link #getAdapter(TypeToken)}.\n   * @param skipPast The"
}
~~~

**Result 23**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/annotations/JsonAdapter.java",
 "old": " * to the enclosing {@link Gson} instance.\n *",
 "new": " * to the enclosing {@link Gson} instance, see {@link Gson#getDelegateAdapter}.\n *"
}
~~~

**Result 24**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/annotations/JsonAdapter.java (1 replacement(s)).
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson,extras -am test -DfailIfNoTests=false 2>&1 | grep -v \"^\\sat\\|^$\" | cut -c1-260 | head -60; grep -h -o 'tests=\"[0-9]*\" errors=\"[0-9]*\" skipped=\"[0-9]*\" failures=\"[0-9]*\"' gson/target/surefire-reports/*.xml extras/target/surefire-reports/*.xml | awk -F'\"' '{t+=$2;e+=$4;s+=$6;f+=$8}END{print t,e,s,f}'; git status --short",
 "timeout_s": 1200
}
~~~

**Result 25**

~~~
exit code 0, 57.5s
 [proguard] ProGuard, version 7.2.2
1345 0 19 0
 M gson/src/main/java/com/google/gson/Gson.java
 M gson/src/main/java/com/google/gson/annotations/JsonAdapter.java
 M gson/src/main/java/com/google/gson/internal/bind/JsonAdapterAnnotationTypeAdapterFactory.java
 M gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java
 M gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java
 M gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnFieldsTest.java
 M gson/src/test/java/com/google/gson/functional/JsonAdapterSerializerDeserializerTest.java

~~~

**Assistant**

~~~
`getDelegateAdapter()` now works from a `TypeAdapterFactory` used through `@JsonAdapter` on a field. The issue's `Thing` / `NonEmptyMapAdapterFactory` example delegates to the map adapter and writes `{"data":{"1":"a"}}`. All `gson` and `extras` tests pass, including the new ones. I didn't run the GraalVM or shrinker test modules.

**Cause:** any unregistered `skipPast` factory was treated as if it came from `@JsonAdapter` on a class. That skipped everything before the internal annotation factory, including the map, collection, string and user-registered adapters.

**Fix:**
- **Annotation on a class:** the lookup still skips past the annotation factory, as before. To recognise this case, Gson now keeps one factory instance per annotated class (in `JsonAdapterAnnotationTypeAdapterFactory`).
- **Annotation on a field, or any other unregistered factory:** nothing is skipped, so you get the same result as `getAdapter(type)`. This includes user-registered adapters and an annotation on the field type's own class.
- **`JsonSerializer` or `JsonDeserializer` on a field:** this had the same bug when only one of the two was given. For example, a deserializer-only annotation on a `List` field wrote `{}` instead of the list. It's fixed by the same rule.
- **Same factory instance registered and used in a class annotation:** this used to overflow the stack and no longer does.

I also updated the Javadoc for `getDelegateAdapter` and `JsonAdapter`.

**Behaviour changes to know about:**
- A `null` `skipPast` now throws a `NullPointerException` with a clear message; before, it was silently treated as a class annotation.
- A factory that is neither registered nor used in an annotation, such as one called by hand from another factory, now gets the full `getAdapter` lookup. If a registered factory calls it for the same type, that could recurse.
- `@JsonAdapter` factories on classes are now reused within a `Gson` instance instead of being created for each adapter.

I added tests to the three existing `JsonAdapter…Test` files. They cover the issue's example, other built-in types, late delegate lookup, registered and class-level adapters, serializer-only and deserializer-only annotations, and recursive and generic types.
~~~

Session completed.
