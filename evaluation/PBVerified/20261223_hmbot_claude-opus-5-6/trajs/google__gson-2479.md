# google__gson-2479

Local evaluation result: resolved.

Submitted patch SHA-256: `6ff53ec547353f6eb87eca7b4727e027c4fb796822ad42b39f4f98369b1f33ff`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git status --short; git log --oneline | head -5; grep -n "" gson/src/main/java/com/google/gson/GsonBuilder.java | sed -n '17,110p;620,800p'; sed -n 270,300p gson/src/main/java/com/google/gson/Gson.java
~~~

**Result 1**

~~~
exit code 0, 0.4s
4dfae77a Bump com.github.siom79.japicmp:japicmp-maven-plugin (#2504)
e7cf5c45 Only create one `BoundField` instance per field in `ReflectiveTypeAdapterFactory` (#2440)
45acc4db Suppress serialization warnings. (#2502)
98077053 Bump com.github.siom79.japicmp:japicmp-maven-plugin (#2499)
08c514c0 Bump org.apache.maven.plugins:maven-shade-plugin from 3.5.0 to 3.5.1 (#2500)
17:package com.google.gson;
18:
19:import static com.google.gson.Gson.DEFAULT_COMPLEX_MAP_KEYS;
20:import static com.google.gson.Gson.DEFAULT_DATE_PATTERN;
21:import static com.google.gson.Gson.DEFAULT_ESCAPE_HTML;
22:import static com.google.gson.Gson.DEFAULT_FORMATTING_STYLE;
23:import static com.google.gson.Gson.DEFAULT_JSON_NON_EXECUTABLE;
24:import static com.google.gson.Gson.DEFAULT_NUMBER_TO_NUMBER_STRATEGY;
25:import static com.google.gson.Gson.DEFAULT_OBJECT_TO_NUMBER_STRATEGY;
26:import static com.google.gson.Gson.DEFAULT_SERIALIZE_NULLS;
27:import static com.google.gson.Gson.DEFAULT_SPECIALIZE_FLOAT_VALUES;
28:import static com.google.gson.Gson.DEFAULT_STRICTNESS;
29:import static com.google.gson.Gson.DEFAULT_USE_JDK_UNSAFE;
30:
31:import com.google.errorprone.annotations.CanIgnoreReturnValue;
32:import com.google.errorprone.annotations.InlineMe;
33:import com.google.gson.annotations.Since;
34:import com.google.gson.annotations.Until;
35:import com.google.gson.internal.$Gson$Preconditions;
36:import com.google.gson.internal.Excluder;
37:import com.google.gson.internal.bind.DefaultDateTypeAdapter;
38:import com.google.gson.internal.bind.TreeTypeAdapter;
39:import com.google.gson.internal.bind.TypeAdapters;
40:import com.google.gson.internal.sql.SqlTypesSupport;
41:import com.google.gson.reflect.TypeToken;
42:import com.google.gson.stream.JsonReader;
43:import com.google.gson.stream.JsonWriter;
44:import java.lang.reflect.Type;
45:import java.text.DateFormat;
46:import java.util.ArrayDeque;
47:import java.util.ArrayList;
48:import java.util.Collections;
49:import java.util.Date;
50:import java.util.HashMap;
51:import java.util.List;
52:import java.util.Map;
53:import java.util.Objects;
54:
55:/**
56: * <p>Use this builder to construct a {@link Gson} instance when you need to set configuration
57: * options other than the default. For {@link Gson} with default configuration, it is simpler to
58: * use {@code new Gson()}. {@code GsonBuilder} is best used by creating it, and then invoking its
59: * various configuration methods, and finally calling create.</p>
60: *
61: * <p>The following example shows how to use the {@code GsonBuilder} to construct a Gson instance:
62: *
63: * <pre>
64: * Gson gson = new GsonBuilder()
65: *     .registerTypeAdapter(Id.class, new IdTypeAdapter())
66: *     .enableComplexMapKeySerialization()
67: *     .serializeNulls()
68: *     .setDateFormat(DateFormat.LONG)
69: *     .setFieldNamingPolicy(FieldNamingPolicy.UPPER_CAMEL_CASE)
70: *     .setPrettyPrinting()
71: *     .setVersion(1.0)
72: *     .create();
73: * </pre>
74: *
75: * <p>Notes:
76: * <ul>
77: * <li>The order of invocation of configuration methods does not matter.</li>
78: * <li>The default serialization of {@link Date} and its subclasses in Gson does
79: *  not contain time-zone information. So, if you are using date/time instances,
80: *  use {@code GsonBuilder} and its {@code setDateFormat} methods.</li>
81: * <li>By default no explicit {@link Strictness} is set; some of the {@link Gson} methods
82: *  behave as if {@link Strictness#LEGACY_STRICT} was used whereas others behave as
83: *  if {@link Strictness#LENIENT} was used. Prefer explicitly setting a strictness
84: *  with {@link #setStrictness(Strictness)} to avoid this legacy behavior.
85: * </ul>
86: *
87: * @author Inderjeet Singh
88: * @author Joel Leitch
89: * @author Jesse Wilson
90: */
91:public final class GsonBuilder {
92:  private Excluder excluder = Excluder.DEFAULT;
93:  private LongSerializationPolicy longSerializationPolicy = LongSerializationPolicy.DEFAULT;
94:  private FieldNamingStrategy fieldNamingPolicy = FieldNamingPolicy.IDENTITY;
95:  private final Map<Type, InstanceCreator<?>> instanceCreators = new HashMap<>();
96:  private final List<TypeAdapterFactory> factories = new ArrayList<>();
97:  /** tree-style hierarchy factories. These come after factories for backwards compatibility. */
98:  private final List<TypeAdapterFactory> hierarchyFactories = new ArrayList<>();
99:  private boolean serializeNulls = DEFAULT_SERIALIZE_NULLS;
100:  private String datePattern = DEFAULT_DATE_PATTERN;
101:  private int dateStyle = DateFormat.DEFAULT;
102:  private int timeStyle = DateFormat.DEFAULT;
103:  private boolean complexMapKeySerialization = DEFAULT_COMPLEX_MAP_KEYS;
104:  private boolean serializeSpecialFloatingPointValues = DEFAULT_SPECIALIZE_FLOAT_VALUES;
105:  private boolean escapeHtmlChars = DEFAULT_ESCAPE_HTML;
106:  private FormattingStyle formattingStyle = DEFAULT_FORMATTING_STYLE;
107:  private boolean generateNonExecutableJson = DEFAULT_JSON_NON_EXECUTABLE;
108:  private Strictness strictness = DEFAULT_STRICTNESS;
109:  private boolean useJdkUnsafe = DEFAULT_USE_JDK_UNSAFE;
110:  private ToNumberStrategy objectToNumberStrategy = DEFAULT_OBJECT_TO_NUMBER_STRATEGY;
620:    return this;
621:  }
622:
623:  /**
624:   * Configures Gson to serialize {@code Date} objects according to the style value provided.
625:   * You can call this method or {@link #setDateFormat(String)} multiple times, but only the last
626:   * invocation will be used to decide the serialization format.
627:   *
628:   * <p>Note that this style value should be one of the predefined constants in the
629:   * {@code DateFormat} class. See the documentation in {@link java.text.DateFormat} for more
630:   * information on the valid style constants.</p>
631:   *
632:   * @param dateStyle the predefined date style that date objects will be serialized/deserialized
633:   * to/from
634:   * @param timeStyle the predefined style for the time portion of the date objects
635:   * @retu
...[658 characters omitted]...
ents
650:   * all the required interfaces for custom serialization with Gson. If a type adapter was
651:   * previously registered for the specified {@code type}, it is overwritten.
652:   *
653:   * <p>This registers the type specified and no other types: you must manually register related
654:   * types! For example, applications registering {@code boolean.class} should also register {@code
655:   * Boolean.class}.
656:   *
657:   * <p>{@link JsonSerializer} and {@link JsonDeserializer} are made "{@code null}-safe". This
658:   * means when trying to serialize {@code null}, Gson will write a JSON {@code null} and the
659:   * serializer is not called. Similarly when deserializing a JSON {@code null}, Gson will emit
660:   * {@code null} without calling the deserializer. If it is desired to handle {@code null} values,
661:   * a {@link TypeAdapter} should be used instead.
662:   *
663:   * @param type the type definition for the type adapter being registered
664:   * @param typeAdapter This object must implement at least one of the {@link TypeAdapter},
665:   * {@link InstanceCreator}, {@link JsonSerializer}, and a {@link JsonDeserializer} interfaces.
666:   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
667:   */
668:  @CanIgnoreReturnValue
669:  public GsonBuilder registerTypeAdapter(Type type, Object typeAdapter) {
670:    Objects.requireNonNull(type);
671:    $Gson$Preconditions.checkArgument(typeAdapter instanceof JsonSerializer<?>
672:        || typeAdapter instanceof JsonDeserializer<?>
673:        || typeAdapter instanceof InstanceCreator<?>
674:        || typeAdapter instanceof TypeAdapter<?>);
675:    if (typeAdapter instanceof InstanceCreator<?>) {
676:      instanceCreators.put(type, (InstanceCreator<?>) typeAdapter);
677:    }
678:    if (typeAdapter instanceof JsonSerializer<?> || typeAdapter instanceof JsonDeserializer<?>) {
679:      TypeToken<?> typeToken = TypeToken.get(type);
680:      factories.add(TreeTypeAdapter.newFactoryWithMatchRawType(typeToken, typeAdapter));
681:    }
682:    if (typeAdapter instanceof TypeAdapter<?>) {
683:      @SuppressWarnings({"unchecked", "rawtypes"})
684:      TypeAdapterFactory factory = TypeAdapters.newFactory(TypeToken.get(type), (TypeAdapter)typeAdapter);
685:      factories.add(factory);
686:    }
687:    return this;
688:  }
689:
690:  /**
691:   * Register a factory for type adapters. Registering a factory is useful when the type
692:   * adapter needs to be configured based on the type of the field being processed. Gson
693:   * is designed to handle a large number of factories, so you should consider registering
694:   * them to be at par with registering an individual type adapter.
695:   *
696:   * <p>The created Gson instance might only use the factory once to create an adapter for
697:   * a specific type and cache the result. It is not guaranteed that the factory will be used
698:   * again every time the type is serialized or deserialized.
699:   *
700:   * @since 2.1
701:   */
702:  @CanIgnoreReturnValue
703:  public GsonBuilder registerTypeAdapterFactory(TypeAdapterFactory factory) {
704:    Objects.requireNonNull(factory);
705:    factories.add(factory);
706:    return this;
707:  }
708:
709:  /**
710:   * Configures Gson for custom serialization or deserialization for an inheritance type hierarchy.
711:   * This method combines the registration of a {@link TypeAdapter}, {@link JsonSerializer} and
712:   * a {@link JsonDeserializer}. If a type adapter was previously registered for the specified
713:   * type hierarchy, it is overridden. If a type adapter is registered for a specific type in
714:   * the type hierarchy, it will be invoked instead of the one registered for the type hierarchy.
715:   *
716:   * @param baseType the class definition for the type adapter being registered for the base class
717:   *        or interface
718:   * @param typeAdapter This object must implement at least one of {@link TypeAdapter},
719:   *        {@link JsonSerializer} or {@link JsonDeserializer} interfaces.
720:   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
721:   * @since 1.7
722:   */
723:  @CanIgnoreReturnValue
724:  public GsonBuilder registerTypeHierarchyAdapter(Class<?> baseType, Object typeAdapter) {
725:    Objects.requireNonNull(baseType);
726:    $Gson$Preconditions.checkArgument(typeAdapter instanceof JsonSerializer<?>
727:        || typeAdapter instanceof JsonDeserializer<?>
728:        || typeAdapter instanceof TypeAdapter<?>);
729:    if (typeAdapter instanceof JsonDeserializer || typeAdapter instanceof JsonSerializer) {
730:      hierarchyFactories.add(TreeTypeAdapter.newTypeHierarchyFactory(baseType, typeAdapter));
731:    }
732:    if (typeAdapter instanceof TypeAdapter<?>) {
733:      @SuppressWarnings({"unchecked", "rawtypes"})
734:      TypeAdapterFactory factory = TypeAdapters.newTypeHierarchyFactory(baseType, (TypeAdapter)typeAdapter);
735:      factories.add(factory);
736:    }
737:    return this;
738:  }
739:
740:  /**
741:   * Section 6 of <a href="https://www.ietf.org/rfc/rfc8259.txt">JSON specification</a> disallows
742:   * special double values (NaN, Infinity, -Infinity). However,
743:   * <a href="http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf">Javascript
744:   * specification</a> (see section 4.3.20, 4.3.22, 4.3.23) allows these values as valid Javascript
745:   * values. Moreover, most JavaScript engines will accept these special values in JSON without
746:   * problem. So, at a practical level, it makes sense to accept these values as valid JSON even
747:   * though JSON specification disallows them.
748:   *
749:   * <p>Gson always accepts these special values during deserialization. However, it outputs
750:   * strictly compliant JSON. Hence, if it encounters a float value {@link Float#NaN},
751:   * {@link Float#POSITIVE_INFINITY}, {@link Float#NEGATIVE_INFINITY}, or a double value
752:   * {@link Double#NaN}, {@link Double#POSITIVE_INFINITY}, {@link Double#NEGATIVE_INFINITY}, it
753:   * will throw an {@link IllegalArgumentException}. This method provides a way to override the
754:   * default behavior when you know that the JSON receiver will be able to handle these special
755:   * values.
756:   *
757:   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
758:   * @since 1.3
759:   */
760:  @CanIgnoreReturnValue
761:  public GsonBuilder serializeSpecialFloatingPointValues() {
762:    this.serializeSpecialFloatingPointValues = true;
763:    return this;
764:  }
765:
766:  /**
767:   * Disables usage of JDK's {@code sun.misc.Unsafe}.
768:   *
769:   * <p>By default Gson uses {@code Unsafe} to create instances of classes which don't have
770:   * a no-args constructor. However, {@code Unsafe} might not be available for all Java
771:   * runtimes. For example Android does not provide {@code Unsafe}, or only with limited
772:   * functionality. Additionally {@code Unsafe} creates instances without executing any
773:   * constructor or initializer block, or performing initialization of field values. This can
774:   * lead to surprising and difficult to debug errors.
775:   * Therefore, to get reliable behavior regardless of which runtime is used, and to detect
776:   * classes which cannot be deserialized in an early stage of development, this method allows
777:   * disabling usage of {@code Unsafe}.
778:   *
779:   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
780:   * @since 2.9.0
781:   */
782:  @CanIgnoreReturnValue
783:  public GsonBuilder disableJdkUnsafe() {
784:    this.useJdkUnsafe = false;
785:    return this;
786:  }
787:
788:  /**
789:   * Adds a reflection access filter. A reflection access filter prevents Gson from using
790:   * reflection for the serialization and deserialization of certain classes. The logic in
791:   * the filter specifies which classes those are.
792:   *
793:   * <p>Filters will be invoked in reverse registration order, that is, the most recently
794:   * added filter will be invoked first.
795:   *
796:   * <p>By default Gson has no filters configured and will try to use reflection for
797:   * all classes for which no {@link TypeAdapter} has been registered, and for which no
798:   * built-in Gson {@code TypeAdapter} exists.
799:   *
800:   * <p>The created Gson instance might only use an access filter once for a class or its
      List<ReflectionAccessFilter> reflectionFilters) {
    this.excluder = excluder;
    this.fieldNamingStrategy = fieldNamingStrategy;
    this.instanceCreators = instanceCreators;
    this.constructorConstructor = new ConstructorConstructor(instanceCreators, useJdkUnsafe, reflectionFilters);
    this.serializeNulls = serializeNulls;
    this.complexMapKeySerialization = complexMapKeySerialization;
    this.generateNonExecutableJson = generateNonExecutableGson;
    this.htmlSafe = htmlSafe;
    this.formattingStyle = formattingStyle;
    this.strictness = strictness;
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
    this.reflectionFilters = reflectionFilters;

    List<TypeAdapterFactory> factories = new ArrayList<>();

    // built-in type adapters that cannot be overridden
    factories.add(TypeAdapters.JSON_ELEMENT_FACTORY);
    factories.add(ObjectTypeAdapter.getFactory(objectToNumberStrategy));

    // the excluder must precede all adapters that handle user-defined types
    factories.add(excluder);

~~~

#### 2. bash

~~~
cd /testbed; cat gson/src/test/java/com/google/gson/GsonBuilderTest.java; grep -rnE "registerType(Hierarchy)?Adapter\((Object|Json[A-Z]\w*)\.class|registerType(Hierarchy)?Adapter\(" --include=*.java . | grep -E "Object\.class|JsonElement|JsonArray|JsonNull|JsonPrim|Type\b,|type,"; grep -n "^## \|JsonElement\|registerType" Troubleshooting.md UserGuide.md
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

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.io.StringReader;
import java.io.StringWriter;
import java.lang.reflect.Field;
import java.lang.reflect.Modifier;
import java.lang.reflect.Type;
import org.junit.Test;

/**
 * Unit tests for {@link GsonBuilder}.
 *
 * @author Inderjeet Singh
 */
public class GsonBuilderTest {
  private static final TypeAdapter<Object> NULL_TYPE_ADAPTER = new TypeAdapter<Object>() {
    @Override public void write(JsonWriter out, Object value) {
      throw new AssertionError();
    }
    @Override public Object read(JsonReader in) {
      throw new AssertionError();
    }
  };

  @Test
  public void testCreatingMoreThanOnce() {
    GsonBuilder builder = new GsonBuilder();
    Gson gson = builder.create();
    assertThat(gson).isNotNull();
    assertThat(builder.create()).isNotNull();

    builder.setFieldNamingStrategy(new FieldNamingStrategy() {
      @Override public String translateName(Field f) {
        return "test";
      }
    });

    Gson otherGson = builder.create();
    assertThat(otherGson).isNotNull();
    // Should be different instances because builder has been modified in the meantime
    assertThat(gson).isNotSameInstanceAs(otherGson);
  }

  /**
   * Gson instances should not be affected by subsequent modification of GsonBuilder
   * which created them.
   */
  @Test
  public void testModificationAfterCreate() {
    GsonBuilder gsonBuilder = new GsonBuilder();
    Gson gson = gsonBuilder.create();

    // Modifications of `gsonBuilder` should not affect `gson` object
    gsonBuilder.registerTypeAdapter(CustomClass1.class, new TypeAdapter<CustomClass1>() {
      @Override public CustomClass1 read(JsonReader in) {
        throw new UnsupportedOperationException();
      }

      @Override public void write(JsonWriter out, CustomClass1 value) throws IOException {
        out.value("custom-adapter");
      }
    });
    gsonBuilder.registerTypeHierarchyAdapter(CustomClass2.class, new JsonSerializer<CustomClass2>() {
      @Override public JsonElement serialize(CustomClass2 src, Type typeOfSrc, JsonSerializationContext context) {
        return new JsonPrimitive("custom-hierarchy-adapter");
      }
    });
    gsonBuilder.registerTypeAdapter(CustomClass3.class, new InstanceCreator<CustomClass3>() {
      @Override public CustomClass3 createInstance(Type type) {
        return new CustomClass3("custom-instance");
      }
    });


    assertDefaultGson(gson);
    // New GsonBuilder created from `gson` should not have been affected by changes
    // to `gsonBuilder` either
    assertDefaultGson(gson.newBuilder().create());

    // New Gson instance from modified GsonBuilder should be affected by changes
    assertCustomGson(gsonBuilder.create());
  }

  private static void assertDefaultGson(Gson gson) {
    // Should use default reflective adapter
    String json1 = gson.toJson(new CustomClass1());
    assertThat(json1).isEqualTo("{}");

    // Should use default reflective adapter
    String json2 = gson.toJson(new CustomClass2());
    assertThat(json2).isEqualTo("{}");

    // Should use default instance creator
    CustomClass3 customClass3 = gson.fromJson("{}", CustomClass3.class);
    assertThat(customClass3.s).isEqualTo(CustomClass3.NO_ARG_CONSTRUCTOR_VALUE);
  }

  private static void assertCustomGson(Gson gson) {
    String json1 = gson.toJson(new CustomClass1());
    assertThat(json1).isEqualTo("\"custom-adapter\"");

    String json2 = gson.toJson(new CustomClass2());
    assertThat(json2).isEqualTo("\"custom-hierarchy-adapter\"");

    CustomClass3 customClass3 = gson.fromJson("{}", CustomClass3.class);
    assertThat(customClass3.s).isEqualTo("custom-instance");
  }

  static class CustomClass1 { }
  static class CustomClass2 { }
  static class CustomClass3 {
    static final String NO_ARG_CONSTRUCTOR_VALUE = "default instance";

    final String s;

    public CustomClass3(String s) {
      this.s = s;
    }

    public CustomClass3() {
      this(NO_ARG_CONSTRUCTOR_VALUE);
    }
  }

  @Test
  public void testExcludeFieldsWithModifiers() {
    Gson gson = new GsonBuilder()
        .excludeFieldsWithModifiers(Modifier.VOLATILE, Modifier.PRIVATE)
        .create();
    assertThat(gson.toJson(new HasModifiers())).isEqualTo("{\"d\":\"d\"}");
  }

  @SuppressWarnings("unused")
  static class HasModifiers {
    private String a = "a";
    volatile String b = "b";
    private volatile String c = "c";
    String d = "d";
  }

  @Test
  public void testTransientFieldExclusion() {
    Gson gson = new GsonBuilder()
        .excludeFieldsWithModifiers()
        .create();
    assertThat(gson.toJson(new HasTransients())).isEqualTo("{\"a\":\"a\"}");
  }

  static class HasTransients {
    transient String a = "a";
  }

  @Test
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

  @Test
  public void testDisableJdkUnsafe() {
    Gson gson = new GsonBuilder()
        .disableJdkUnsafe()
        .create();
    try {
      gson.fromJson("{}", ClassWithoutNoArgsConstructor.class);
      fail("Expected exception");
    } catch (JsonIOException expected) {
      assertThat(expected).hasMessageThat().isEqualTo(
          "Unable to create instance of class com.google.gson.GsonBuilderTest$ClassWithoutNoArgsConstructor; "
          + "usage of JDK Unsafe is disabled. Registering an InstanceCreator or a TypeAdapter for this type, "
          + "adding a no-args constructor, or enabling usage of JDK Unsafe may fix this problem.");
    }
  }

  private static class ClassWithoutNoArgsConstructor {
    @SuppressWarnings("unused")
    public ClassWithoutNoArgsConstructor(String s) {
    }
  }

  @Test
  public void testSetVersionInvalid() {
    GsonBuilder builder = new GsonBuilder();
    try {
      builder.setVersion(Double.NaN);
      fail();
    } catch (IllegalArgumentException e) {
      assertThat(e).hasMessageThat().isEqualTo("Invalid version: NaN");
    }

    try {
      builder.setVersion(-0.1);
      fail();
    } catch (IllegalArgumentException e) {
      assertThat(e).hasMessageThat().isEqualTo("Invalid version: -0.1");
    }
  }

  @Test
  public void testDefaultStrictness() throws IOException {
    GsonBuilder builder = new GsonBuilder();
    Gson gson = builder.create();
    assertThat(gson.newJsonReader(new StringReader("{}")).getStrictness()).isEqualTo(Strictness.LEGACY_STRICT);
    assertThat(gson.newJsonWriter(new StringWriter()).getStrictness()).isEqualTo(Strictness.LEGACY_STRICT);
  }

  @SuppressWarnings({"deprecation", "InlineMeInliner"}) // for GsonBuilder.setLenient
  @Test
  public void testSetLenient() throws IOException {
    GsonBuilder builder = new GsonBuilder();
    builder.setLenient();
    Gson gson = builder.create();
    assertThat(gson.newJsonReader(new StringReader("{}")).getStrictness()).isEqualTo(Strictness.LENIENT);
    assertThat(gson.newJsonWriter(new StringWriter()).getStrictness()).isEqualTo(Strictness.LENIENT);
  }

  @Test
  public void testSetStrictness() throws IOException {
    final Strictness STRICTNESS = Strictness.STRICT;
    GsonBuilder builder = new GsonBuilder();
    builder.setStrictness(STRICTNESS);
    Gson gson = builder.create();
    assertThat(gson.newJsonReader(new StringReader("{}")).getStrictness()).isEqualTo(STRICTNESS);
    assertThat(gson.newJsonWriter(new StringWriter()).getStrictness()).isEqualTo(STRICTNESS);
  }
}
./gson/src/main/java/com/google/gson/JsonDeserializer.java:25: * {@link GsonBuilder#registerTypeAdapter(Type, Object)}.</p>
./gson/src/main/java/com/google/gson/Gson.java:227:   *   {@link GsonBuilder#registerTypeAdapter(Type, Object)}. </li>
./gson/src/main/java/com/google/gson/Gson.java:642:   * {@link GsonBuilder#registerTypeAdapter(Type, Object)}, our stats factory will not count
./gson/src/main/java/com/google/gson/InstanceCreator.java:27: * {@link GsonBuilder#registerTypeAdapter(Type, Object)} method before Gson will be able to use
./gson/src/main/java/com/google/gson/InstanceCreator.java:76: * @see GsonBuilder#registerTypeAdapter(Type, Object)
./gson/src/main/java/com/google/gson/JsonSerializer.java:24: * this serializer through {@link com.google.gson.GsonBuilder#registerTypeAdapter(Type, Object)}.
./gson/src/main/java/com/google/gson/GsonBuilder.java:669:  public GsonBuilder registerTypeAdapter(Type type, Object typeAdapter) {
./gson/src/main/java/com/google/gson/GsonBuilder.java:724:  public GsonBuilder registerTypeHierarchyAdapter(Class<?> baseType, Object typeAdapter) {
./gson/src/test/java/com/google/gson/GsonBuilderTest.java:186:      new GsonBuilder().registerTypeAdapter(type, NULL_TYPE_ADAPTER);
./gson/src/test/java/com/google/gson/GsonTest.java:96:        .registerTypeAdapter(Object.class, new TestTypeAdapter())
./gson/src/test/java/com/google/gson/functional/MapTest.java:327:        .registerTypeAdapter(type, new JsonSerializer<Map<String, Long>>() {
./gson/src/test/java/com/google/gson/functional/InstanceCreatorTest.java:103:        .registerTypeAdapter(listOfStringType, listCreator)
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:111:        .registerTypeAdapter(ptIntegerType, new MyParameterizedTypeAdapter<Integer>())
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:112:        .registerTypeAdapter(ptStringType, new MyParameterizedTypeAdapter<String>())
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:129:        .registerTypeAdapter(ptStringType, new MyParameterizedTypeAdapter<String>())
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:130:        .registerTypeAdapter(ptStringType, new MyParameterizedTypeInstanceCreator<>(""))
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:131:        .registerTypeAdapter(ptIntegerType, new MyParameterizedTypeInstanceCreator<>(0))
Troubleshooting.md:8:## <a id="class-cast-exception"></a> `ClassCastException` when using deserialized object
Troubleshooting.md:22:## <a id="reflection-inaccessible"></a> `InaccessibleObjectException`: 'module ... does not "opens ..." to unnamed module'
Troubleshooting.md:36:## <a id="reflection-inaccessible-to-module-gson"></a> `InaccessibleObjectException`: 'module ... does not "opens ..." to module com.google.gson'
Troubleshooting.md:57:## <a id="android-app-random-names"></a> Android app not working in Release mode; random property names
Troubleshooting.md:65:## <a id="android-app-broken-after-app-update"></a> Android app unable to parse JSON after app update
Troubleshooting.md:77:## <a id="default-field-values-missing"></a> Default field values not present after deserialization
Troubleshooting.md:90:## <a id="anonymous-local-null"></a> `null` values for anonymous and local classes
Troubleshooting.md:103:## <a id="map-key-wrong-json"></a> Map keys having unexpected format in JSON
Troubleshooting.md:111:## <a id="malformed-json"></a> Parsing JSON fails with `MalformedJsonException`
Troubleshooting.md:136:## <a id="number-parsed-as-double"></a> Integral JSON number is parsed as `double`
Troubleshooting.md:144:## <a id="default-lenient"></a> Malformed JSON not rejected
Troubleshooting.md:157:## <a id="unexpected-json-structure"></a> `IllegalStateException`: "Expected ... but was ..."
Troubleshooting.md:185:## <a id="adapter-not-null-safe"></a> `IllegalStateException`: "Expected ... but was NULL"
Troubleshooting.md:210:## <a id="serialize-nulls"></a> Properties missing in JSON
Troubleshooting.md:220:## <a id="android-internal-fields"></a> JSON output changes for newer Android versions
Troubleshooting.md:234:## <a id="json-static-fields"></a> JSON output contains values of `static` fields
Troubleshooting.md:242:## <a id="no-such-method-error"></a> `NoSuchMethodError` when calling Gson methods
Troubleshooting.md:260:## <a id="duplicate-fields"></a> `IllegalArgumentException`: 'Class ... declares multiple JSON fields named '...''
Troubleshooting.md:274:## <a id="java-lang-class-unsupported"></a> `UnsupportedOperationException` when serializing or deserializing `java.lang.Class`
Troubleshooting.md:288:## <a id="type-token-raw"></a> `IllegalStateException`: 'TypeToken must be created with a type argument' <br> `RuntimeException`: 'Missing type parameter'
Troubleshooting.md:315:## <a id="r8-abstract-class"></a> `JsonIOException`: 'Abstract classes can't be instantiated!' (R8)
Troubleshooting.md:340:## <a id="typetoken-type-variable"></a> `IllegalArgumentException`: 'TypeToken type argument must not contain a type variable'
UserGuide.md:39:## Overview
UserGuide.md:45:## Goals for Gson
UserGuide.md:53:## Gson Performance and Scalability
UserGuide.md:65:## Gson Users
UserGuide.md:69:## Using Gson
UserGuide.md:75:## Using Gson with Gradle/Android
UserGuide.md:83:## Using Gson with Maven
UserGuide.md:402:gson.registerTypeAdapter(MyType2.class, new MyTypeAdapter());
UserGuide.md:403:gson.registerTypeAdapter(MyType.class, new MySerializer());
UserGuide.md:404:gson.registerTypeAdapter(MyType.class, new MyDeserializer());
UserGuide.md:405:gson.registerTypeAdapter(MyType.class, new MyInstanceCreator());
UserGuide.md:408:`registerTypeAdapter` call checks if the type adapter implements more than one of these interfaces and register it for all of them.
UserGuide.md:416:  public JsonElement serialize(DateTime src, Type typeOfSrc, JsonSerializationContext context) {
UserGuide.md:430:  public DateTime deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context)
UserGuide.md:539:NOTE: when serializing `null`s with Gson, it will add a `JsonNull` element to the `JsonElement` structure. Therefore, this object can be used in custom serialization/deserialization.
UserGuide.md:742:## Issues in Designing Gson
UserGuide.md:746:## Future Enhancements to Gson

~~~

#### 3. bash

~~~
cd /testbed; sed -n 60,135p gson/src/test/java/com/google/gson/GsonTest.java; grep -n "TestTypeAdapter" -A8 gson/src/test/java/com/google/gson/GsonTest.java | tail -12; grep -n "getRawType(Type" -A45 gson/src/main/java/com/google/gson/internal/\$Gson\$Types.java; sed -n 40,75p gson/src/main/java/com/google/gson/internal/bind/ObjectTypeAdapter.java; grep -n "JSON_ELEMENT_FACTORY" -B2 -A3 gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java
~~~

**Result 3**

~~~
exit code 0, 0.4s
  private static final ToNumberStrategy CUSTOM_NUMBER_TO_NUMBER_STRATEGY = ToNumberPolicy.LAZILY_PARSED_NUMBER;

  @Test
  public void testStrictnessDefault() {
    assertThat(new Gson().strictness).isNull();
  }

  @Test
  public void testOverridesDefaultExcluder() {
    Gson gson = new Gson(CUSTOM_EXCLUDER, CUSTOM_FIELD_NAMING_STRATEGY,
        new HashMap<Type, InstanceCreator<?>>(), true, false, true, false,
        FormattingStyle.PRETTY, Strictness.LENIENT, false, true,
        LongSerializationPolicy.DEFAULT, null, DateFormat.DEFAULT,
        DateFormat.DEFAULT, new ArrayList<TypeAdapterFactory>(),
        new ArrayList<TypeAdapterFactory>(), new ArrayList<TypeAdapterFactory>(),
        CUSTOM_OBJECT_TO_NUMBER_STRATEGY, CUSTOM_NUMBER_TO_NUMBER_STRATEGY,
        Collections.<ReflectionAccessFilter>emptyList());

    assertThat(gson.excluder).isEqualTo(CUSTOM_EXCLUDER);
    assertThat(gson.fieldNamingStrategy()).isEqualTo(CUSTOM_FIELD_NAMING_STRATEGY);
    assertThat(gson.serializeNulls()).isTrue();
    assertThat(gson.htmlSafe()).isFalse();
  }

  @Test
  public void testClonedTypeAdapterFactoryListsAreIndependent() {
    Gson original = new Gson(CUSTOM_EXCLUDER, CUSTOM_FIELD_NAMING_STRATEGY,
        new HashMap<Type, InstanceCreator<?>>(), true, false, true, false,
        FormattingStyle.PRETTY, Strictness.LENIENT, false, true,
        LongSerializationPolicy.DEFAULT, null, DateFormat.DEFAULT,
        DateFormat.DEFAULT, new ArrayList<TypeAdapterFactory>(),
        new ArrayList<TypeAdapterFactory>(), new ArrayList<TypeAdapterFactory>(),
        CUSTOM_OBJECT_TO_NUMBER_STRATEGY, CUSTOM_NUMBER_TO_NUMBER_STRATEGY,
        Collections.<ReflectionAccessFilter>emptyList());

    Gson clone = original.newBuilder()
        .registerTypeAdapter(Object.class, new TestTypeAdapter())
        .create();

    assertThat(clone.factories).hasSize(original.factories.size() + 1);
  }

  private static final class TestTypeAdapter extends TypeAdapter<Object> {
    @Override public void write(JsonWriter out, Object value) {
      // Test stub.
    }
    @Override public Object read(JsonReader in) { return null; }
  }

  @Test
  public void testGetAdapter_Null() {
    Gson gson = new Gson();
    NullPointerException e = assertThrows(NullPointerException.class, () -> gson.getAdapter((TypeToken<?>) null));
    assertThat(e).hasMessageThat().isEqualTo("type must not be null");
  }

  @Test
  public void testGetAdapter_Concurrency() {
    class DummyAdapter<T> extends TypeAdapter<T> {
      @Override public void write(JsonWriter out, T value) throws IOException {
        throw new AssertionError("not needed for this test");
      }

      @Override public T read(JsonReader in) throws IOException {
        throw new AssertionError("not needed for this test");
      }
    }

    final AtomicInteger adapterInstancesCreated = new AtomicInteger(0);
    final AtomicReference<TypeAdapter<?>> threadAdapter = new AtomicReference<>();
    final Class<?> requestedType = Number.class;

    Gson gson = new GsonBuilder()
        .registerTypeAdapterFactory(new TypeAdapterFactory() {
          private volatile boolean isFirstCall = true;

99-    assertThat(clone.factories).hasSize(original.factories.size() + 1);
100-  }
101-
102:  private static final class TestTypeAdapter extends TypeAdapter<Object> {
103-    @Override public void write(JsonWriter out, Object value) {
104-      // Test stub.
105-    }
106-    @Override public Object read(JsonReader in) { return null; }
107-  }
108-
109-  @Test
110-  public void testGetAdapter_Null() {
133:  public static Class<?> getRawType(Type type) {
134-    if (type instanceof Class<?>) {
135-      // type is a normal class.
136-      return (Class<?>) type;
137-
138-    } else if (type instanceof ParameterizedType) {
139-      ParameterizedType parameterizedType = (ParameterizedType) type;
140-
141-      // getRawType() returns Type instead of Class; that seems to be an API mistake,
142-      // see https://bugs.openjdk.org/browse/JDK-8250659
143-      Type rawType = parameterizedType.getRawType();
144-      checkArgument(rawType instanceof Class);
145-      return (Class<?>) rawType;
146-
147-    } else if (type instanceof GenericArrayType) {
148-      Type componentType = ((GenericArrayType)type).getGenericComponentType();
149-      return Array.newInstance(getRawType(componentType), 0).getClass();
150-
151-    } else if (type instanceof TypeVariable) {
152-      // we could use the variable's bounds, but that won't work if there are multiple.
153-      // having a raw type that's more general than necessary is okay
154-      return Object.class;
155-
156-    } else if (type instanceof WildcardType) {
157-      Type[] bounds = ((WildcardType) type).getUpperBounds();
158-      // Currently the JLS only permits one bound for wildcards so using first bound is safe
159-      assert bounds.length == 1;
160-      return getRawType(bounds[0]);
161-
162-    } else {
163-      String className = type == null ? "null" : type.getClass().getName();
164-      throw new IllegalArgumentException("Expected a Class, ParameterizedType, or "
165-          + "GenericArrayType, but <" + type + "> is of type " + className);
166-    }
167-  }
168-
169-  private static boolean equal(Object a, Object b) {
170-    return Objects.equals(a, b);
171-  }
172-
173-  /**
174-   * Returns true if {@code a} and {@code b} are equal.
175-   */
176-  public static boolean equals(Type a, Type b) {
177-    if (a == b) {
178-      // also handles (a == null && b == null)
public final class ObjectTypeAdapter extends TypeAdapter<Object> {
  /**
   * Gson default factory using {@link ToNumberPolicy#DOUBLE}.
   */
  private static final TypeAdapterFactory DOUBLE_FACTORY = newFactory(ToNumberPolicy.DOUBLE);

  private final Gson gson;
  private final ToNumberStrategy toNumberStrategy;

  private ObjectTypeAdapter(Gson gson, ToNumberStrategy toNumberStrategy) {
    this.gson = gson;
    this.toNumberStrategy = toNumberStrategy;
  }

  private static TypeAdapterFactory newFactory(final ToNumberStrategy toNumberStrategy) {
    return new TypeAdapterFactory() {
      @SuppressWarnings("unchecked")
      @Override public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> type) {
        if (type.getRawType() == Object.class) {
          return (TypeAdapter<T>) new ObjectTypeAdapter(gson, toNumberStrategy);
        }
        return null;
      }
    };
  }

  public static TypeAdapterFactory getFactory(ToNumberStrategy toNumberStrategy) {
    if (toNumberStrategy == ToNumberPolicy.DOUBLE) {
      return DOUBLE_FACTORY;
    } else {
      return newFactory(toNumberStrategy);
    }
  }

  /**
   * Tries to begin reading a JSON array or JSON object, returning {@code null} if
861-  };
862-
863:  public static final TypeAdapterFactory JSON_ELEMENT_FACTORY
864-      = newTypeHierarchyFactory(JsonElement.class, JSON_ELEMENT);
865-
866-  private static final class EnumTypeAdapter<T extends Enum<T>> extends TypeAdapter<T> {

~~~

#### 4. bash

~~~
cd /testbed; grep -rn -A1 "registerType\(Hierarchy\)\?Adapter($" --include=*.java . ; grep -rn "registerTypeHierarchyAdapter(" --include=*.java . | grep -v "/main/"; sed -n 335,375p Troubleshooting.md; sed -n 385,412p UserGuide.md
~~~

**Result 4**

~~~
exit code 0, 0.3s
./gson/src/test/java/com/google/gson/functional/ObjectTest.java:432:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/ObjectTest.java-433-        Parent.Child.class, new InstanceCreator<Parent.Child>() {
--
./gson/src/test/java/com/google/gson/functional/StreamingTypeAdaptersTest.java:182:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/StreamingTypeAdaptersTest.java-183-        Person.class, typeAdapter).create();
--
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java:62:    Gson gson = builder.registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java-63-        ClassWithCustomTypeConverter.class, new JsonSerializer<ClassWithCustomTypeConverter>() {
--
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java:78:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java-79-        ClassWithCustomTypeConverter.class, new JsonDeserializer<ClassWithCustomTypeConverter>() {
--
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java:120:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java-121-        BagOfPrimitives.class, new JsonSerializer<BagOfPrimitives>() {
--
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java:133:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java-134-        BagOfPrimitives.class, new JsonDeserializer<BagOfPrimitives>() {
--
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:72:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java-73-        expectedType, new MyParameterizedTypeInstanceCreator<>(bagDefaultInstance))
--
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:127:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java-128-        ptIntegerType, new MyParameterizedTypeAdapter<Integer>())
--
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java:160:    Gson gson = new GsonBuilder().registerTypeAdapter(
./gson/src/test/java/com/google/gson/functional/ParameterizedTypesTest.java-161-        expectedType, new MyParameterizedTypeInstanceCreator<>(bagDefaultInstance))
--
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:37:    gson = new GsonBuilder().registerTypeHierarchyAdapter(
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java-38-      GeneratedMessageV3.class, ProtoTypeAdapter.newBuilder()
--
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:54:            .registerTypeHierarchyAdapter(
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java-55-                GeneratedMessageV3.class, ProtoTypeAdapter.newBuilder()
./gson/src/test/java/com/google/gson/GsonBuilderTest.java:85:    gsonBuilder.registerTypeHierarchyAdapter(CustomClass2.class, new JsonSerializer<CustomClass2>() {
./gson/src/test/java/com/google/gson/GsonTest.java:443:    gsonBuilder.registerTypeHierarchyAdapter(CustomClass2.class, new JsonSerializer<CustomClass2>() {
./gson/src/test/java/com/google/gson/GsonTest.java:493:      .registerTypeHierarchyAdapter(CustomClass2.class, new JsonSerializer<CustomClass2>() {
./gson/src/test/java/com/google/gson/GsonTest.java:518:    gsonBuilder.registerTypeHierarchyAdapter(CustomClass2.class, new JsonSerializer<CustomClass2>() {
./gson/src/test/java/com/google/gson/GsonTypeAdapterTest.java:157:      builder.registerTypeHierarchyAdapter(Abstract.class, deserializer);
./gson/src/test/java/com/google/gson/functional/ObjectTest.java:384:        .registerTypeHierarchyAdapter(ClassWithNoFields.class,
./gson/src/test/java/com/google/gson/functional/EnumTest.java:138:        .registerTypeHierarchyAdapter(Roshambo.class, new MyEnumTypeAdapter())
./gson/src/test/java/com/google/gson/functional/CustomTypeAdaptersTest.java:433:        .registerTypeHierarchyAdapter(Date.class, new DateTypeAdapter())
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:84:        .registerTypeHierarchyAdapter(Foo.class, newTypeAdapter("type adapter"))
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:96:        .registerTypeHierarchyAdapter(Foo.class, newSerializer("serializer"))
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:97:        .registerTypeHierarchyAdapter(Foo.class, newDeserializer("deserializer"))
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:106:        .registerTypeHierarchyAdapter(Foo.class, newSerializer("serializer"))
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:107:        .registerTypeHierarchyAdapter(Foo.class, newDeserializer("deserializer"))
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:108:        .registerTypeHierarchyAdapter(Foo.class, newTypeAdapter("type adapter"))
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:117:        .registerTypeHierarchyAdapter(Foo.class, newSerializer("hierarchical"))
./gson/src/test/java/com/google/gson/functional/TypeAdapterPrecedenceTest.java:118:        .registerTypeHierarchyAdapter(Foo.class, newDeserializer("hierarchical"))
./gson/src/test/java/com/google/gson/functional/TypeHierarchyAdapterTest.java:62:        .registerTypeHierarchyAdapter(Employee.class, new EmployeeAdapter())
./gson/src/test/java/com/google/gson/functional/TypeHierarchyAdapterTest.java:123:        .registerTypeHierarchyAdapter(Employee.class, new EmployeeAdapter())
./gson/src/test/java/com/google/gson/functional/TypeHierarchyAdapterTest.java:124:        .registerTypeHierarchyAdapter(Manager.class, new ManagerAdapter())
./gson/src/test/java/com/google/gson/functional/TypeHierarchyAdapterTest.java:140:        .registerTypeHierarchyAdapter(Manager.class, new ManagerAdapter())
./gson/src/test/java/com/google/gson/functional/TypeHierarchyAdapterTest.java:141:        .registerTypeHierarchyAdapter(Employee.class, new EmployeeAdapter())
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:37:    gson = new GsonBuilder().registerTypeHierarchyAdapter(
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:47:            .registerTypeHierarchyAdapter(GeneratedMessageV3.class,
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:54:            .registerTypeHierarchyAdapter(
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:52:        .registerTypeHierarchyAdapter(GeneratedMessageV3.class, protoTypeAdapter.build())
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:55:        .registerTypeHierarchyAdapter(GeneratedMessageV3.class, protoTypeAdapter
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:60:        .registerTypeHierarchyAdapter(GeneratedMessageV3.class, protoTypeAdapter

For Android you can alternatively use the [`@Keep` annotation](https://developer.android.com/studio/write/annotations#keep) on the class or constructor you want to keep. That might be easier than having to maintain a custom R8 configuration.

Note that the latest Gson versions (> 2.10.1) specify a default R8 configuration. If your class is a top-level class or is `static`, has a no-args constructor and its fields are annotated with Gson's [`@SerializedName`](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/annotations/SerializedName.html), you might not have to perform any additional R8 configuration.

## <a id="typetoken-type-variable"></a> `IllegalArgumentException`: 'TypeToken type argument must not contain a type variable'

**Symptom:** An exception with the message 'TypeToken type argument must not contain a type variable' is thrown

**Reason:** This exception is thrown when you create an anonymous `TypeToken` subclass which captures a type variable, for example `new TypeToken<List<T>>() {}` (where `T` is a type variable). At compile time such code looks safe and you can use the type `List<T>` without any warnings. However, this code is not actually type-safe because at runtime due to [type erasure](https://dev.java/learn/generics/type-erasure/) only the upper bound of the type variable is available. For the previous example that would be `List<Object>`. When using such a `TypeToken` with any Gson methods performing deserialization this would lead to confusing and difficult to debug `ClassCastException`s. For serialization it can in some cases also lead to undesired results.

Note: Earlier version of Gson unfortunately did not prevent capturing type variables, which caused many users to unwittingly write type-unsafe code.

**Solution:**

- Use [`TypeToken.getParameterized(...)`](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/reflect/TypeToken.html#getParameterized(java.lang.reflect.Type,java.lang.reflect.Type...)), for example `TypeToken.getParameterized(List.class, elementType)` where `elementType` is a type you have to provide separately.
- For Kotlin users: Use [`reified` type parameters](https://kotlinlang.org/docs/inline-functions.html#reified-type-parameters), that means change `<T>` to `<reified T>`, if possible. If you have a chain of functions with type parameters you will probably have to make all of them `reified`.
- If you don't actually use Gson's `TypeToken` for any Gson method, use a general purpose 'type token' implementation provided by a different library instead, for example Guava's [`com.google.common.reflect.TypeToken`](https://javadoc.io/doc/com.google.guava/guava/latest/com/google/common/reflect/TypeToken.html).

For backward compatibility it is possible to restore Gson's old behavior of allowing `TypeToken` to capture type variables by setting the [system property](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/System.html#setProperty(java.lang.String,java.lang.String)) `gson.allowCapturingTypeVariables` to `"true"`, **however**:

- This does not solve any of the type-safety problems mentioned above; in the long term you should prefer one of the other solutions listed above. This system property might be removed in future Gson versions.
- You should only ever set the property to `"true"`, but never to any other value or manually clear it. Otherwise this might counteract any libraries you are using which might have deliberately set the system property because they rely on its behavior.

For many more, see the internal class [`TypeAdapters`](gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java).

You can also find source code for some commonly used classes such as JodaTime at [this page](https://sites.google.com/site/gson/gson-type-adapters-for-common-classes-1).

### Custom Serialization and Deserialization

Sometimes the default representation is not what you want. This is often the case when dealing with library classes (DateTime, etc.).
Gson allows you to register your own custom serializers and deserializers. This is done by defining two parts:

* JSON Serializers: Need to define custom serialization for an object
* JSON Deserializers: Needed to define custom deserialization for a type

* Instance Creators: Not needed if no-args constructor is available or a deserializer is registered

```java
GsonBuilder gson = new GsonBuilder();
gson.registerTypeAdapter(MyType2.class, new MyTypeAdapter());
gson.registerTypeAdapter(MyType.class, new MySerializer());
gson.registerTypeAdapter(MyType.class, new MyDeserializer());
gson.registerTypeAdapter(MyType.class, new MyInstanceCreator());
```

`registerTypeAdapter` call checks if the type adapter implements more than one of these interfaces and register it for all of them.

#### Writing a Serializer

Here is an example of how to write a custom serializer for JodaTime `DateTime` class.

~~~

**Solver note**

~~~
The built-in factories match on raw type, so I'll mirror that rule. One existing test registers an adapter for Object.class, which the issue forbids, so I'm switching it to a different type and writing the tests first.


~~~

#### 5. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonBuilderTest.java",
 "old": "  @Test\n  public void testDisableJdkUnsafe() {",
 "new": "  private static class CustomJsonElement<T> extends JsonElement {\n    @SuppressWarnings(\"deprecation\") // superclass constructor\n    CustomJsonElement() {\n    }\n\n    @Override public JsonElement deepCopy() {\n      return this;\n    }\n  }\n\n  private static final Class<?>[] JSON_ELEMENT_TYPES = {\n      JsonElement.class,\n      JsonArray.class,\n      JsonObject.class,\n      JsonPrimitive.class,\n      JsonNull.class,\n      CustomJsonElement.class,\n  };\n\n  /** One adapter for each of the supported kinds */\n  private static Object[] createAdapters() {\n    JsonSerializer<Object> serializer = (src, typeOfSrc, context) -> JsonNull.INSTANCE;\n    JsonDeserializer<Object> deserializer = (json, typeOfT, context) -> null;\n    return new Object[] {NULL_TYPE_ADAPTER, serializer, deserializer};\n  }\n\n  private static void assertRegisterTypeAdapterFails(Type type, Object adapter) {\n    GsonBuilder builder = new GsonBuilder();\n    IllegalArgumentException e = assertThrows(IllegalArgumentException.class,\n        () -> builder.registerTypeAdapter(type, adapter));\n    assertThat(e).hasMessageThat().isEqualTo(\"Cannot override built-in adapter for \" + type);\n  }\n\n  @Test\n  public void testRegisterTypeAdapterForObjectAndJsonElements() {\n    List<Type> types = new ArrayList<>(Arrays.asList(JSON_ELEMENT_TYPES));\n    types.add(Object.class);\n    types.add(TypeToken.getParameterized(CustomJsonElement.class, String.class).getType());\n\n    InstanceCreator<Object> instanceCreator = type -> null;\n    for (Type type : types) {\n      for (Object adapter : createAdapters()) {\n        assertRegisterTypeAdapterFails(type, adapter);\n      }\n      assertRegisterTypeAdapterFails(type, instanceCreator);\n    }\n  }\n\n  @Test\n  public void testRegisterTypeHierarchyAdapterJsonElements() {\n    for (Class<?> type : JSON_ELEMENT_TYPES) {\n      for (Object adapter : createAdapters()) {\n        GsonBuilder builder = new GsonBuilder();\n        IllegalArgumentException e = assertThrows(IllegalArgumentException.class,\n            () -> builder.registerTypeHierarchyAdapter(type, adapter));\n        assertThat(e).hasMessageThat().isEqualTo(\"Cannot override built-in adapter for \" + type);\n      }\n    }\n  }\n\n  /**\n   * Registering a hierarchy adapter for {@code Object} is allowed; it applies to subclasses\n   * which don't have a non-overridable built-in adapter.\n   */\n  @Test\n  public void testRegisterTypeHierarchyAdapterObject() {\n    JsonSerializer<Object> serializer = (src, typeOfSrc, context) -> new JsonPrimitive(\"custom\");\n    Gson gson = new GsonBuilder()\n        .registerTypeHierarchyAdapter(Object.class, serializer)\n        .create();\n    assertThat(gson.toJson(new CustomClass1())).isEqualTo(\"\\\"custom\\\"\");\n    assertThat(gson.toJson(new JsonArray())).isEqualTo(\"[]\");\n  }\n\n  /** Types which only contain {@code Object} or {@code JsonElement} can still be customized. */\n  @Test\n  public void testRegisterTypeAdapterForTypesContainingObjectAndJsonElement() {\n    Type[] types = {\n        Object[].class,\n        JsonElement[].class,\n        TypeToken.getParameterized(List.class, Object.class).getType(),\n        TypeToken.getParameterized(List.class, JsonElement.class).getType(),\n    };\n    JsonSerializer<Object> serializer = (src, typeOfSrc, context) -> new JsonPrimitive(\"custom\");\n    for (Type type : types) {\n      Gson gson = new GsonBuilder().registerTypeAdapter(type, serializer).create();\n      Object value = type instanceof Class ? new JsonElement[0] : new ArrayList<>();\n      assertThat(gson.toJson(value, type)).isEqualTo(\"\\\"custom\\\"\");\n    }\n  }\n\n  @Test\n  public void testDisableJdkUnsafe() {"
}
~~~

**Result 5**

~~~
Edited gson/src/test/java/com/google/gson/GsonBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonBuilderTest.java",
 "old": "import static org.junit.Assert.fail;\n\nimport com.google.gson.stream.JsonReader;",
 "new": "import static org.junit.Assert.assertThrows;\nimport static org.junit.Assert.fail;\n\nimport com.google.gson.reflect.TypeToken;\nimport com.google.gson.stream.JsonReader;"
}
~~~

**Result 6**

~~~
Edited gson/src/test/java/com/google/gson/GsonBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonBuilderTest.java",
 "old": "import java.lang.reflect.Type;\nimport org.junit.Test;",
 "new": "import java.lang.reflect.Type;\nimport java.util.ArrayList;\nimport java.util.Arrays;\nimport java.util.List;\nimport org.junit.Test;"
}
~~~

**Result 7**

~~~
Edited gson/src/test/java/com/google/gson/GsonBuilderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/GsonTest.java",
 "old": "        .registerTypeAdapter(Object.class, new TestTypeAdapter())",
 "new": "        .registerTypeAdapter(int.class, new TestTypeAdapter())"
}
~~~

**Result 8**

~~~
Edited gson/src/test/java/com/google/gson/GsonTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson -am test -DfailIfNoTests=false -Dtest='GsonBuilderTest,GsonTest' 2>&1 | tail -50",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 45.8s
	at org.junit.Assert.assertThrows(Assert.java:1028)
	at org.junit.Assert.assertThrows(Assert.java:981)
	at com.google.gson.GsonBuilderTest.testRegisterTypeHierarchyAdapterJsonElements(GsonBuilderTest.java:248)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:59)
	at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
	at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:56)
	at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
	at org.junit.runners.ParentRunner$3.evaluate(ParentRunner.java:306)
	at org.junit.runners.BlockJUnit4ClassRunner$1.evaluate(BlockJUnit4ClassRunner.java:100)
	at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:366)
	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:103)
	at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:63)
	at org.junit.runners.ParentRunner$4.run(ParentRunner.java:331)
	at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:79)
	at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:329)
	at org.junit.runners.ParentRunner.access$100(ParentRunner.java:66)
	at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:293)
	at org.junit.runners.ParentRunner$3.evaluate(ParentRunner.java:306)
	at org.junit.runners.ParentRunner.run(ParentRunner.java:413)
	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:316)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:240)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:214)
	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:155)
	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:385)
	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:162)
	at org.apache.maven.surefire.booter.ForkedBooter.run(ForkedBooter.java:507)
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:495)

[ERROR] Failures:
[ERROR]   GsonBuilderTest.testRegisterTypeAdapterForObjectAndJsonElements:237->assertRegisterTypeAdapterFails:223 expected java.lang.IllegalArgumentException to be thrown, but nothing was thrown
[ERROR]   GsonBuilderTest.testRegisterTypeHierarchyAdapterJsonElements:248 expected java.lang.IllegalArgumentException to be thrown, but nothing was thrown
[ERROR] Tests run: 27, Failures: 2, Errors: 0, Skipped: 0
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
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :gson

~~~

**Assistant**

~~~
The two new rejection tests fail for the issue's reason, and the tests for behaviour that must stay the same pass. Now the fix.
~~~

#### 10. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "        || typeAdapter instanceof InstanceCreator<?>\n        || typeAdapter instanceof TypeAdapter<?>);\n    if (",
 "new": "        || typeAdapter instanceof InstanceCreator<?>\n        || typeAdapter instanceof TypeAdapter<?>);\n\n    // Built-in adapters are selected based on the raw type, see also Gson constructor\n    Class<?> rawType = $Gson$Types.getRawType(type);\n    if (rawType == Object.class || JsonElement.class.isAssignableFrom(rawType)) {\n      throw new IllegalArgumentException(\"Cannot override built-in adapter for \" + type);\n    }\n\n    if ("
}
~~~

**Result 10**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "        || typeAdapter instanceof TypeAdapter<?>);\n    if (typeAdapter instanceof JsonDeserializer ||",
 "new": "        || typeAdapter instanceof TypeAdapter<?>);\n\n    // Unlike for registerTypeAdapter, Object is permitted here because the adapter still applies\n    // to subclasses of Object\n    if (JsonElement.class.isAssignableFrom(baseType)) {\n      throw new IllegalArgumentException(\"Cannot override built-in adapter for \" + baseType);\n    }\n\n    if (typeAdapter instanceof JsonDeserializer ||"
}
~~~

**Result 11**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "import com.google.gson.internal.$Gson$Preconditions;\n",
 "new": "import com.google.gson.internal.$Gson$Preconditions;\nimport com.google.gson.internal.$Gson$Types;\n"
}
~~~

**Result 12**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "   * a {@link TypeAdapter} should be used instead.\n   *\n   * @param type the type definition for the type adapter being registered\n   * @param typeAdapter This object must implement at least one of the {@link TypeAdapter},\n   * {@link InstanceCreator}, {@link JsonSerializer}, and a {@link JsonDeserializer} interfaces.\n   * @return a reference to this {@code GsonBuilder} object to fulfill the \"Builder\" pattern\n   */",
 "new": "   * a {@link TypeAdapter} should be used instead.\n   *\n   * <p>It is not possible to override the built-in adapters for {@link Object} and for\n   * {@link JsonElement} and its subclasses; trying to register an adapter for one of these types\n   * throws an {@link IllegalArgumentException}. For individual fields a custom adapter can be\n   * specified with {@link JsonAdapter @JsonAdapter} instead.\n   *\n   * @param type the type definition for the type adapter being registered\n   * @param typeAdapter This object must implement at least one of the {@link TypeAdapter},\n   * {@link InstanceCreator}, {@link JsonSerializer}, and a {@link JsonDeserializer} interfaces.\n   * @return a reference to this {@code GsonBuilder} object to fulfill the \"Builder\" pattern\n   * @throws IllegalArgumentException if {@code typeAdapter} does not implement any of the required\n   * interfaces, or if the built-in adapter for {@code type} cannot be overridden\n   */"
}
~~~

**Result 13**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "   * the type hierarchy, it will be invoked instead of the one registered for the type hierarchy.\n   *\n   * @param baseType the class definition for the type adapter being registered for the base class\n   *        or interface\n   * @param typeAdapter This object must implement at least one of {@link TypeAdapter},\n   *        {@link JsonSerializer} or {@link JsonDeserializer} interfaces.\n   * @return a reference to this {@code GsonBuilder} object to fulfill the \"Builder\" pattern\n",
 "new": "   * the type hierarchy, it will be invoked instead of the one registered for the type hierarchy.\n   *\n   * <p>It is not possible to override the built-in adapters for {@link JsonElement} and its\n   * subclasses; trying to register a hierarchy adapter for one of these types throws an\n   * {@link IllegalArgumentException}. A hierarchy adapter registered for a supertype, such as\n   * {@link Object}, is not used for {@code JsonElement}, its subclasses, or {@code Object} itself.\n   * For individual fields a custom adapter can be specified with {@link JsonAdapter @JsonAdapter}\n   * instead.\n   *\n   * @param baseType the class definition for the type adapter being registered for the base class\n   *        or interface\n   * @param typeAdapter This object must implement at least one of {@link TypeAdapter},\n   *        {@link JsonSerializer} or {@link JsonDeserializer} interfaces.\n   * @return a reference to this {@code GsonBuilder} object to fulfill the \"Builder\" pattern\n   * @throws IllegalArgumentException if {@code typeAdapter} does not implement any of the required\n   *         interfaces, or if {@code baseType} is {@link JsonElement} or a subclass of it\n"
}
~~~

**Result 14**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "import com.google.gson.annotations.Since;\n",
 "new": "import com.google.gson.annotations.JsonAdapter;\nimport com.google.gson.annotations.Since;\n"
}
~~~

**Result 15**

~~~
Edited gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "Troubleshooting.md",
 "old": "## <a id=\"typetoken-type-variable\"></a>",
 "new": "## <a id=\"cannot-override-built-in-adapter\"></a> `IllegalArgumentException`: 'Cannot override built-in adapter for ...'\n\n**Symptom:** An exception with the message 'Cannot override built-in adapter for ...' is thrown when registering an adapter with `GsonBuilder`\n\n**Reason:** Gson does not support overriding its built-in adapters for `Object` and for `JsonElement` (and subclasses). Earlier versions of Gson silently ignored adapters registered for these types.\n\n**Solution:** Remove the `registerTypeAdapter` or `registerTypeHierarchyAdapter` call. If you want to use a custom adapter for a field of one of these types, annotate the field with [`@JsonAdapter`](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/annotations/JsonAdapter.html). If you only want to change how JSON numbers are deserialized for `Object`, use [`GsonBuilder.setObjectToNumberStrategy(...)`](https://www.javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/GsonBuilder.html#setObjectToNumberStrategy(com.google.gson.ToNumberStrategy)).\n\n## <a id=\"typetoken-type-variable\"></a>"
}
~~~

**Result 16**

~~~
Edited Troubleshooting.md (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; ls; mvn -o -pl gson,extras,proto,metrics -am test 2>&1 | grep -E \"Tests run|ERROR|BUILD|SUCCESS|FAIL|WARN.*GsonBuilder\" | tail -30; git status --short; git diff -- gson/src/main",
 "timeout_s": 1200
}
~~~

**Result 17**

~~~
exit code 0, 66.1s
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
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.118 s -- in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.030 s -- in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.056 s -- in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.JsonObjectAsMapTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.google.gson.JsonArrayAsListTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.CommentsTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1317, Failures: 0, Errors: 0, Skipped: 19
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.432 s -- in com.google.gson.typeadapters.UtcDateTypeAdapterTest
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in com.google.gson.typeadapters.RuntimeTypeAdapterFactoryTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.google.gson.typeadapters.PostConstructAdapterFactoryTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in com.google.gson.graph.GraphAdapterBuilderTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s -- in com.google.gson.interceptors.InterceptorTest
[INFO] Tests run: 37, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.417 s -- in com.google.gson.protobuf.functional.ProtosWithAnnotationsTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.google.gson.protobuf.functional.ProtosWithComplexAndRepeatedFieldsTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.protobuf.functional.ProtosWithPrimitiveTypesTest
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[INFO] Gson Parent ........................................ SUCCESS [  0.611 s]
[INFO] Gson ............................................... SUCCESS [ 48.391 s]
[INFO] Gson Extras ........................................ SUCCESS [  4.455 s]
[INFO] Gson Metrics ....................................... SUCCESS [  3.043 s]
[INFO] Gson Protobuf Support .............................. SUCCESS [  5.983 s]
[INFO] BUILD SUCCESS
 M Troubleshooting.md
 M gson/src/main/java/com/google/gson/GsonBuilder.java
 M gson/src/test/java/com/google/gson/GsonBuilderTest.java
 M gson/src/test/java/com/google/gson/GsonTest.java
diff --git a/gson/src/main/java/com/google/gson/GsonBuilder.java b/gson/src/main/java/com/google/gson/GsonBuilder.java
index 68eb7d71..a624d4ff 100644
--- a/gson/src/main/java/com/google/gson/GsonBuilder.java
+++ b/gson/src/main/java/com/google/gson/GsonBuilder.java
@@ -30,9 +30,11 @@ import static com.google.gson.Gson.DEFAULT_USE_JDK_UNSAFE;

 import com.google.errorprone.annotations.CanIgnoreReturnValue;
 import com.google.errorprone.annotations.InlineMe;
+import com.google.gson.annotations.JsonAdapter;
 import com.google.gson.annotations.Since;
 import com.google.gson.annotations.Until;
 import com.google.gson.internal.$Gson$Preconditions;
+import com.google.gson.internal.$Gson$Types;
 import com.google.gson.internal.Excluder;
 import com.google.gson.internal.bind.DefaultDateTypeAdapter;
 import com.google.gson.internal.bind.TreeTypeAdapter;
@@ -660,10 +662,17 @@ public final class GsonBuilder {
    * {@code null} without calling the deserializer. If it is desired to handle {@code null} values,
    * a {@link TypeAdapter} should be used instead.
    *
+   * <p>It is not possible to override the built-in adapters for {@link Object} and for
+   * {@link JsonElement} and its subclasses; trying to register an adapter for one of these types
+   * throws an {@link IllegalArgumentException}. For individual fields a custom adapter can be
+   * specified with {@link JsonAdapter @JsonAdapter} instead.
+   *
    * @param type the type definition for the type adapter being registered
    * @param typeAdapter This object must implement at least one of the {@link TypeAdapter},
    * {@link InstanceCreator}, {@link JsonSerializer}, and a {@link JsonDeserializer} interfaces.
    * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
+   * @throws IllegalArgumentException if {@code typeAdapter} does not implement any of the required
+   * interfaces, or if the built-in adapter for {@code type} cannot be overridden
    */
   @CanIgnoreReturnValue
   public GsonBuilder registerTypeAdapter(Type type, Object typeAdapter) {
@@ -672,6 +681,13 @@ public final class GsonBuilder {
         || typeAdapter instanceof JsonDeserializer<?>
         || typeAdapter instanceof InstanceCreator<?>
         || typeAdapter instanceof TypeAdapter<?>);
+
+    // Built-in adapters are selected based on the raw type, see also Gson constructor
+    Class<?> rawType = $Gson$Types.getRawType(type);
+    if (rawType == Object.class || JsonElement.class.isAssignableFrom(rawType)) {
+      throw new IllegalArgumentException("Cannot override built-in adapter for " + type);
+    }
+
     if (typeAdapter instanceof InstanceCreator<?>) {
       instanceCreators.put(type, (InstanceCreator<?>) typeAdapter);
     }
@@ -713,11 +729,20 @@ public final class GsonBuilder {
    * type hierarchy, it is overridden. If a type adapter is registered for a specific type in
    * the type hierarchy, it will be invoked instead of the one registered for the type hierarchy.
    *
+   * <p>It is not possible to override the built-in adapters for {@link JsonElement} and its
+   * subclasses; trying to register a hierarchy adapter for one of these types throws an
+   * {@link IllegalArgumentException}. A hierarchy adapter registered for a supertype, such as
+   * {@link Object}, is not used for {@code JsonElement}, its subclasses, or {@code Object} itself.
+   * For individual fields a custom adapter can be specified with {@link JsonAdapter @JsonAdapter}
+   * instead.
+   *
    * @param baseType the class definition for the type adapter being registered for the base class
    *        or interface
    * @param typeAdapter This object must implement at least one of {@link TypeAdapter},
    *        {@link JsonSerializer} or {@link JsonDeserializer} interfaces.
    * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
+   * @throws IllegalArgumentException if {@code typeAdapter} does not implement any of the required
+   *         interfaces, or if {@code baseType} is {@link JsonElement} or a subclass of it
    * @since 1.7
    */
   @CanIgnoreReturnValue
@@ -726,6 +751,13 @@ public final class GsonBuilder {
     $Gson$Preconditions.checkArgument(typeAdapter instanceof JsonSerializer<?>
         || typeAdapter instanceof JsonDeserializer<?>
         || typeAdapter instanceof TypeAdapter<?>);
+
+    // Unlike for registerTypeAdapter, Object is permitted here because the adapter still applies
+    // to subclasses of Object
+    if (JsonElement.class.isAssignableFrom(baseType)) {
+      throw new IllegalArgumentException("Cannot override built-in adapter for " + baseType);
+    }
+
     if (typeAdapter instanceof JsonDeserializer || typeAdapter instanceof JsonSerializer) {
       hierarchyFactories.add(TreeTypeAdapter.newTypeHierarchyFactory(baseType, typeAdapter));
     }

~~~

**Assistant**

~~~
`GsonBuilder` now throws an `IllegalArgumentException` when you try to register an adapter for a type whose built-in adapter can't be replaced. The message is `Cannot override built-in adapter for <type>`. All `gson`, `extras`, `metrics` and `proto` tests pass, after one existing test was changed (see below).

**What is rejected**
- **`registerTypeAdapter`:** `Object`, `JsonElement` and any subclass of `JsonElement`. This covers every kind of adapter, including `InstanceCreator`. It checks the raw type, the same way Gson picks its built-in adapters, so a generic subclass of `JsonElement` is caught too.
- **`registerTypeHierarchyAdapter`:** `JsonElement` and its subclasses. `Object` is still allowed, as the issue asks, because such an adapter does apply to other classes.

Types that only contain these, such as `Object[]` or `List<JsonElement>`, can still be customized.

**Documentation:** the Javadoc of both methods describes the restriction and points to `@JsonAdapter` for individual fields. I also added an entry for the new exception to `Troubleshooting.md`.

**An existing test has to change:** `GsonTest.testClonedTypeAdapterFactoryListsAreIndependent` registered an adapter for `Object.class`, which this issue now forbids. I switched it to `int.class`, and it still checks the same thing. Test files are left out of the patch, so the original version of that test will fail until you make the same one-word change.

I also added tests to `GsonBuilderTest` for the rejected types and for what must keep working. They are left out of the patch as well.

**Compatibility:** code that registered adapters for these types used to have them silently ignored, and will now fail when the builder is configured. This may deserve a release note.
~~~

Session completed.
