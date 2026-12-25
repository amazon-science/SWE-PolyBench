# google__gson-2701

Local evaluation result: resolved.

Submitted patch SHA-256: `d30f51a42be71edcfef31f19c6df609cd94fbdfda17a01ada477b481f088a8c7`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short && cat proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java && find proto -type f | grep -v target/ && cat proto/pom.xml
~~~

**Result 1**

~~~
exit code 0, 0.3s
99cc4cb1 Migrate all tests to Truth & use `assertThrows` (#2687)
7573bf51 Bump the maven group with 14 updates (#2696)
1fee1e28 Bump the github-actions group with 2 updates (#2695)
3e599c8f Rename Maven integration test modules (#2691)
ce2129ea Add `@CheckReturnValue` to our packages. (#2693)
/*
 * Copyright (C) 2010 Google Inc.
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

package com.google.gson.protobuf;

import static java.util.Objects.requireNonNull;

import com.google.common.base.CaseFormat;
import com.google.common.collect.MapMaker;
import com.google.errorprone.annotations.CanIgnoreReturnValue;
import com.google.gson.JsonArray;
import com.google.gson.JsonDeserializationContext;
import com.google.gson.JsonDeserializer;
import com.google.gson.JsonElement;
import com.google.gson.JsonObject;
import com.google.gson.JsonParseException;
import com.google.gson.JsonSerializationContext;
import com.google.gson.JsonSerializer;
import com.google.protobuf.DescriptorProtos.EnumValueOptions;
import com.google.protobuf.DescriptorProtos.FieldOptions;
import com.google.protobuf.Descriptors.Descriptor;
import com.google.protobuf.Descriptors.EnumDescriptor;
import com.google.protobuf.Descriptors.EnumValueDescriptor;
import com.google.protobuf.Descriptors.FieldDescriptor;
import com.google.protobuf.DynamicMessage;
import com.google.protobuf.Extension;
import com.google.protobuf.Message;
import java.lang.reflect.Field;
import java.lang.reflect.Method;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentMap;

/**
 * GSON type adapter for protocol buffers that knows how to serialize enums either by using their
 * values or their names, and also supports custom proto field names.
 *
 * <p>You can specify which case representation is used for the proto fields when writing/reading
 * the JSON payload by calling {@link Builder#setFieldNameSerializationFormat(CaseFormat,
 * CaseFormat)}.
 *
 * <p>An example of default serialization/deserialization using custom proto field names is shown
 * below:
 *
 * <pre>
 * message MyMessage {
 *   // Will be serialized as 'osBuildID' instead of the default 'osBuildId'.
 *   string os_build_id = 1 [(serialized_name) = "osBuildID"];
 * }
 * </pre>
 *
 * @author Inderjeet Singh
 * @author Emmanuel Cron
 * @author Stanley Wang
 */
public class ProtoTypeAdapter implements JsonSerializer<Message>, JsonDeserializer<Message> {
  /** Determines how enum <u>values</u> should be serialized. */
  public enum EnumSerialization {
    /**
     * Serializes and deserializes enum values using their <b>number</b>. When this is used, custom
     * value names set on enums are ignored.
     */
    NUMBER,
    /** Serializes and deserializes enum values using their <b>name</b>. */
    NAME;
  }

  /** Builder for {@link ProtoTypeAdapter}s. */
  public static class Builder {
    private final Set<Extension<FieldOptions, String>> serializedNameExtensions;
    private final Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions;
    private EnumSerialization enumSerialization;
    private CaseFormat protoFormat;
    private CaseFormat jsonFormat;

    private Builder(
        EnumSerialization enumSerialization,
        CaseFormat fromFieldNameFormat,
        CaseFormat toFieldNameFormat) {
      this.serializedNameExtensions = new HashSet<>();
      this.serializedEnumValueExtensions = new HashSet<>();
      setEnumSerialization(enumSerialization);
      setFieldNameSerializationFormat(fromFieldNameFormat, toFieldNameFormat);
    }

    @CanIgnoreReturnValue
    public Builder setEnumSerialization(EnumSerialization enumSerialization) {
      this.enumSerialization = requireNonNull(enumSerialization);
      return this;
    }

    /**
     * Sets the field names serialization format. The first parameter defines how to read the format
     * of the proto field names you are converting to JSON. The second parameter defines which
     * format to use when serializing them.
     *
     * <p>For example, if you use the following parameters: {@link CaseFormat#LOWER_UNDERSCORE},
     * {@link CaseFormat#LOWER_CAMEL}, the following conversion will occur:
     *
     * <pre>{@code
     * PROTO     <->  JSON
     * my_field       myField
     * foo            foo
     * n__id_ct       nIdCt
     * }</pre>
     */
    @CanIgnoreReturnValue
    public Builder setFieldNameSerializationFormat(
        CaseFormat fromFieldNameFormat, CaseFormat toFieldNameFormat) {
      this.protoFormat = fromFieldNameFormat;
      this.jsonFormat = toFieldNameFormat;
      return this;
    }

    /**
     * Adds a field proto annotation that, when set, overrides the default field name
     * serialization/deserialization. For example, if you add the '{@code serialized_name}'
     * annotation and you define a field in your proto like the one below:
     *
     * <pre>
     * string client_app_id = 1 [(serialized_name) = "appId"];
     * </pre>
     *
     * ...the adapter will serialize the field using '{@code appId}' instead of the default ' {@code
     * clientAppId}'. This lets you customize the name serialization of any proto field.
     */
    @CanIgnoreReturnValue
    public Builder addSerializedNameExtension(
        Extension<FieldOptions, String> serializedNameExtension) {
      serializedNameExtensions.add(requireNonNull(serializedNameExtension));

...[4869 characters omitted]...
lass, "getDefaultInstance").invoke(null);

      Descriptor protoDescriptor =
          (Descriptor) getCachedMethod(protoClass, "getDescriptor").invoke(null);
      // Call setters on all of the available fields
      for (FieldDescriptor fieldDescriptor : protoDescriptor.getFields()) {
        String jsonFieldName =
            getCustSerializedName(fieldDescriptor.getOptions(), fieldDescriptor.getName());

        JsonElement jsonElement = jsonObject.get(jsonFieldName);
        if (jsonElement != null && !jsonElement.isJsonNull()) {
          // Do not reuse jsonFieldName here, it might have a custom value
          Object fieldValue;
          if (fieldDescriptor.getType() == ENUM_TYPE) {
            if (jsonElement.isJsonArray()) {
              // Handling array
              Collection<EnumValueDescriptor> enumCollection =
                  new ArrayList<>(jsonElement.getAsJsonArray().size());
              for (JsonElement element : jsonElement.getAsJsonArray()) {
                enumCollection.add(
                    findValueByNameAndExtension(fieldDescriptor.getEnumType(), element));
              }
              fieldValue = enumCollection;
            } else {
              // No array, just a plain value
              fieldValue = findValueByNameAndExtension(fieldDescriptor.getEnumType(), jsonElement);
            }
            protoBuilder.setField(fieldDescriptor, fieldValue);
          } else if (fieldDescriptor.isRepeated()) {
            // If the type is an array, then we have to grab the type from the class.
            // protobuf java field names are always lower camel case
            String protoArrayFieldName =
                protoFormat.to(CaseFormat.LOWER_CAMEL, fieldDescriptor.getName()) + "_";
            Field protoArrayField = protoClass.getDeclaredField(protoArrayFieldName);
            Type protoArrayFieldType = protoArrayField.getGenericType();
            fieldValue = context.deserialize(jsonElement, protoArrayFieldType);
            protoBuilder.setField(fieldDescriptor, fieldValue);
          } else {
            Object field = defaultInstance.getField(fieldDescriptor);
            fieldValue = context.deserialize(jsonElement, field.getClass());
            protoBuilder.setField(fieldDescriptor, fieldValue);
          }
        }
      }
      return protoBuilder.build();
    } catch (Exception e) {
      throw new JsonParseException("Error while parsing proto", e);
    }
  }

  /**
   * Retrieves the custom field name from the given options, and if not found, returns the specified
   * default name.
   */
  private String getCustSerializedName(FieldOptions options, String defaultName) {
    for (Extension<FieldOptions, String> extension : serializedNameExtensions) {
      if (options.hasExtension(extension)) {
        return options.getExtension(extension);
      }
    }
    return protoFormat.to(jsonFormat, defaultName);
  }

  /**
   * Retrieves the custom enum value name from the given options, and if not found, returns the
   * specified default value.
   */
  private String getCustSerializedEnumValue(EnumValueOptions options, String defaultValue) {
    for (Extension<EnumValueOptions, String> extension : serializedEnumValueExtensions) {
      if (options.hasExtension(extension)) {
        return options.getExtension(extension);
      }
    }
    return defaultValue;
  }

  /**
   * Returns the enum value to use for serialization, depending on the value of {@link
   * EnumSerialization} that was given to this adapter.
   */
  private Object getEnumValue(EnumValueDescriptor enumDesc) {
    if (enumSerialization == EnumSerialization.NAME) {
      return getCustSerializedEnumValue(enumDesc.getOptions(), enumDesc.getName());
    } else {
      return enumDesc.getNumber();
    }
  }

  /**
   * Finds an enum value in the given {@link EnumDescriptor} that matches the given JSON element,
   * either by name if the current adapter is using {@link EnumSerialization#NAME}, otherwise by
   * number. If matching by name, it uses the extension value if it is defined, otherwise it uses
   * its default value.
   *
   * @throws IllegalArgumentException if a matching name/number was not found
   */
  private EnumValueDescriptor findValueByNameAndExtension(
      EnumDescriptor desc, JsonElement jsonElement) {
    if (enumSerialization == EnumSerialization.NAME) {
      // With enum name
      for (EnumValueDescriptor enumDesc : desc.getValues()) {
        String enumValue = getCustSerializedEnumValue(enumDesc.getOptions(), enumDesc.getName());
        if (enumValue.equals(jsonElement.getAsString())) {
          return enumDesc;
        }
      }
      throw new IllegalArgumentException(
          String.format("Unrecognized enum name: %s", jsonElement.getAsString()));
    } else {
      // With enum value
      EnumValueDescriptor fieldValue = desc.findValueByNumber(jsonElement.getAsInt());
      if (fieldValue == null) {
        throw new IllegalArgumentException(
            String.format("Unrecognized enum value: %d", jsonElement.getAsInt()));
      }
      return fieldValue;
    }
  }

  private static Method getCachedMethod(
      Class<?> clazz, String methodName, Class<?>... methodParamTypes)
      throws NoSuchMethodException {
    ConcurrentMap<Class<?>, Method> mapOfMethods = mapOfMapOfMethods.get(methodName);
    if (mapOfMethods == null) {
      mapOfMethods = new MapMaker().makeMap();
      ConcurrentMap<Class<?>, Method> previous =
          mapOfMapOfMethods.putIfAbsent(methodName, mapOfMethods);
      mapOfMethods = previous == null ? mapOfMethods : previous;
    }

    Method method = mapOfMethods.get(clazz);
    if (method == null) {
      method = clazz.getMethod(methodName, methodParamTypes);
      mapOfMethods.putIfAbsent(clazz, method);
      // NB: it doesn't matter which method we return in the event of a race.
    }
    return method;
  }
}
proto/README.md
proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java
proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java
proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java
proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java
proto/src/test/proto/annotations.proto
proto/src/test/proto/bag.proto
proto/.gitignore
proto/pom.xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
  Copyright 2011 Google LLC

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
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson-parent</artifactId>
    <version>2.11.1-SNAPSHOT</version>
  </parent>

  <artifactId>proto</artifactId>
  <name>Gson Protobuf Support</name>
  <description>Gson support for Protobufs</description>

  <properties>
    <!-- Make the build reproducible, see root `pom.xml` -->
    <!-- This is duplicated here because that is recommended by `artifact:check-buildplan` -->
    <project.build.outputTimestamp>2024-05-19T18:54:10Z</project.build.outputTimestamp>

    <protobufVersion>4.27.0</protobufVersion>

    <!-- Overwrite property from parent; this module is currently not deployed -->
    <gson.isInternalModule>true</gson.isInternalModule>
  </properties>

  <licenses>
    <license>
      <name>Apache-2.0</name>
      <url>https://www.apache.org/licenses/LICENSE-2.0.txt</url>
    </license>
  </licenses>

  <dependencies>
    <dependency>
      <groupId>com.google.code.gson</groupId>
      <artifactId>gson</artifactId>
      <version>${project.parent.version}</version>
    </dependency>

    <dependency>
      <groupId>com.google.protobuf</groupId>
      <artifactId>protobuf-java</artifactId>
      <version>${protobufVersion}</version>
    </dependency>

    <dependency>
      <groupId>com.google.guava</groupId>
      <artifactId>guava</artifactId>
      <version>33.2.1-jre</version>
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
    <finalName>gson-proto</finalName>
    <!-- Setup based on https://quarkus.io/guides/grpc-getting-started#generating-java-files-from-proto-with-protobuf-maven-plugin -->
    <extensions>
      <extension>
        <groupId>kr.motd.maven</groupId>
        <artifactId>os-maven-plugin</artifactId>
        <version>1.7.1</version>
      </extension>
    </extensions>

    <plugins>
      <plugin>
        <groupId>org.xolstice.maven.plugins</groupId>
        <artifactId>protobuf-maven-plugin</artifactId>
        <version>0.6.1</version>
        <configuration>
          <protocArtifact>com.google.protobuf:protoc:${protobufVersion}:exe:${os.detected.classifier}</protocArtifact>
        </configuration>
        <executions>
          <execution>
            <goals>
              <goal>test-compile</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>

  <developers>
    <developer>
      <name>Inderjeet Singh</name>
      <organization>Google Inc.</organization>
    </developer>
  </developers>
</project>

~~~

#### 2. bash

~~~
cd /testbed && cat proto/src/test/proto/*.proto; cat proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotations*Test.java; git log --oneline -- proto | head -20; grep -rn "addSerializedNameExtension\|ProtoTypeAdapter" --include=*.md --include=*.java . | grep -v "^./proto/src/main" | head -30
~~~

**Result 2**

~~~
exit code 0, 0.3s
//
// Copyright (C) 2010 Google Inc.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

syntax = "proto2";

package google.gson.protobuf.generated;
option java_package = "com.google.gson.protobuf.generated";

import "google/protobuf/descriptor.proto";

extend google.protobuf.FieldOptions {
  // Indicates a field name that overrides the default for serialization
  optional string serialized_name = 92066888;
}

extend google.protobuf.EnumValueOptions {
  // Indicates a field value that overrides the default for serialization
  optional string serialized_value = 92066888;
}
//
// Copyright (C) 2010 Google Inc.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
//

syntax = "proto2";

package google.gson.protobuf.generated;
option java_package = "com.google.gson.protobuf.generated";

import "annotations.proto";

message SimpleProto {
  optional string msg = 1;
  optional int32 count = 2;
}

message ProtoWithDifferentCaseFormat {
  repeated string name_that_tests_case_format = 1;
  optional string another_field = 2;
}

message ProtoWithRepeatedFields {
  repeated int64 numbers = 1;
  repeated SimpleProto simples = 2;
  optional string name = 3;
}

// -- A more complex message with annotations and nested protos

message OuterMessage {
  optional int32 month = 1;
  optional int32 year = 2;
  optional int64 long_timestamp = 3 [(serialized_name) = "timeStamp"];
  optional string country_code_5f55 = 4;
}

message ProtoWithAnnotations {
  optional string id = 1;
  optional OuterMessage outer_message = 2 [(serialized_name) = "expiration_date"];

  message InnerMessage {
    optional int32 n__id_ct = 1;

    enum Type {
      UNKNOWN = 0;
      TEXT = 1 [(serialized_value) = "text/plain"];
      IMAGE = 2 [(serialized_value) = "image/png"];
    }
    optional Type content = 2;

    message Data {
      optional string data = 1;
      optional int32 width = 2;
      optional int32 height = 3;
    }
    repeated Data data = 3 [(serialized_name) = "$binary_data$"];
  }
  optional InnerMessage inner_message_1 = 3;
  optional InnerMessage inner_message_2 = 4;
}/*
 * Copyright (C) 2010 Google Inc.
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
package com.google.gson.protobuf.functional;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.assertThrows;

import com.google.common.base.CaseFormat;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.JsonParseException;
import com.google.gson.protobuf.ProtoTypeAdapter;
import com.google.gson.protobuf.ProtoTypeAdapter.EnumSerialization;
import com.google.gson.protobuf.generated.Annotations;
import com.google.gson.protobuf.generated.Bag.OuterMessage;
import com.google.gson.protobuf.generated.Bag.ProtoWithAnnotations;
import com.google.gson.protobuf.generated.Bag.ProtoWithAnnotations.InnerMessage;
import com.google.protobuf.GeneratedMessage;
import org.junit.Before;
import org.junit.Test;

/**
 * Functional tests for protocol buffers using annotations for field names and enum values.
 *
 * @author Emmanuel Cron
 */
public class ProtosWithAnnotationsTest {
  private Gson gson;
  private Gson gsonWithEnumNumbers;
  private Gson gsonWithLowerHyphen;

  @Before
  public void setUp() throws Exception {
    ProtoTypeAdapter.Builder protoTypeAdapter =
        ProtoTypeAdapter.newBuilder()
            .setEnumSerialization(EnumSerialization.NAME)
            .addSerializedNameExtension(Annotations.serializedName)
            .addSerializedEnumValueExtension(Annotations.serializedValue);
    gson =
        new GsonBuilder()
            .registerTypeHierarchyAdapter(GeneratedMessage.class, protoTypeAdapter.build())
            .create();
    gsonWithEnumNumbers =
        new GsonBuilder()
            .registerTypeHierarchyAdapter(
                GeneratedMessage.class,
                protoTypeAdapter.setEnumSerialization(EnumSerialization.NUMBER).build())
            .create();
    gsonWithLowerHyphen =
        new GsonBuilder()
            .registerTypeHierarchyAdapter(
                GeneratedMessage.class,
                protoTypeAdapter
                    .setFieldNameSerializationFormat(
                        CaseFormat.LOWER_UNDERSCORE, CaseFormat.LOWER_HYPHEN)
                    .build())
            .create();
  }

  @Test
  public void testProtoWithAnnotations_deserialize() {
    String json =
        String.format(
            "{  %n"
                + "   \"id\":\"41e5e7fd6065d101b97018a465ffff01\",%n"
                + "   \"expiration_date\":{  %n"
                + "      \"month\":\"12\",%n"
                + "      \"year\":\"2017\",%n"
                + "      \"timeStamp\":\"9864653135687\",%n"
                + "      \"countryCode5f55\":\"en_US\"%n"
                + "   },%n"
                // Don't define innerMessage1
                + "   \"innerMessage2\":{  %n"
                // Set a number as a string; it should work
                + "      \"nIdCt\":\"98798465\",%n"
                + "      \"content\":\"text/plain\",%n"
                + "      \"$binary_data$\":[  %n"
                + "         {  %n"
                + "            \"data\":\"OFIN8e9fhwoeh8((⁹8efywoih\",%n"
                // Don't define width
                + "            \"height\":665%n"
                + "         },%n"
                + "         {  %n"
                // Define as an int; it should work
                + "            \"data\":65,%n"
                + "            \"width\":-56684%n"
                // Don't define height
                + "         }%n"
                + "      ]%n"
                + "   },%n"
                // Define a bunch of non recognizable data
                + "   \"non_existing\":\"foobar\",%n"
                + "   \"stillNot\":{  %n"
                + "      \"bunch\":\"of_useless data\"%n"
                + "   }%n"
                + "}");
    ProtoWithAnnotations proto = gson.fromJson(json, ProtoWithAnnotations.class);
    assertThat(proto.getId()).isEqualTo("41e5e7fd6065d101b97018a465ffff01");
    assertThat(proto.getOuterMessage())
        .isEqualTo(
            OuterMessage.newBuilder()
                .setMonth(12)
                .setYear(2017)
                .setLongTimestamp(9864653135687L)
                .setCountryCode5F55("en_US")
                .build());
    assertThat(proto.hasInnerMessage1()).isFalse();
    assertThat(proto.getInnerMessage2())
        .isEqualTo(
            InnerMessage.newBuilder()
                .setNIdCt(98798465)
                .setContent(InnerMessage.Type.TEXT)
                .addData(
                    InnerMessage.Data.newBuilder()
                        .setData("OFIN8e9fhwoeh8((⁹8efywoih")
                        .setHeight(665))
                .addData(InnerMessage.Data.newBuilder().setData("65").setWidth(-56684))
                .build());

    String rebuilt = gson.toJson(proto);
    assertThat(rebuilt)
        .isEqualTo(
            "{"
                + "\"id\":\"41e5e7fd6065d101b97018a465ffff01\","
                + "\"expiration_date\":{"
                + "\"month\":12,"
                + "\"year\":2017,"
                + "\"timeStamp\":9864653135687,"
                + "\"countryCode5f55\":\"en_US\""
                + "},"
                + "\"innerMessage2\":{"
                + "\"nIdCt\":98798465,"
                + "\"content\":\"text/plain\","
                + "\"$binary_data$\":["
                + "{"
                + "\"data\":\"OFIN8e9fhwoeh8((⁹8efywoih\","
                + "\"height\":665"
                + "},"
                + "{"
                + "\"data\":\"65\","
                + "\"width\":-56684"
                + "}]}}");
  }

  @Test
  public void testProtoWithAnnotations_deserializeUnknownEnumValue() {
    String json = String.format("{  %n" + "   \"content\":\"UNKNOWN\"%n" + "}");
    InnerMessage proto = gson.fromJson(json, InnerMessage.class);
    assertThat(proto.getContent()).isEqualTo(InnerMessage.Type.UNKNOWN);
  }

  @Test
  public void testProtoWithAnnotations_deserializeUnrecognizedEnumValue() {
    String json = String.format("{  %n" + "   \"content\":\"UNRECOGNIZED\"%n" + "}");
    var e = assertThrows(JsonParseException.class, () -> gson.fromJson(json, InnerMessage.class));
    assertThat(e).hasMessageThat().isEqualTo("Error while parsing proto");
    assertThat(e).hasCauseThat().hasMessageThat().isEqualTo("Unrecognized enum name: UNRECOGNIZED");
  }

  @Test
  public void testProtoWithAnnotations_deserializeWithEnumNumbers() {
    String json = String.format("{  %n" + "   \"content\":\"0\"%n" + "}");
    InnerMessage proto = gsonWithEnumNumbers.fromJson(json, InnerMessage.class);
    assertThat(proto.getContent()).isEqualTo(InnerMessage.Type.UNKNOWN);
    String rebuilt = gsonWithEnumNumbers.toJson(proto);
    assertThat(rebuilt).isEqualTo("{\"content\":0}");

    json = String.format("{  %n" + "   \"content\":\"2\"%n" + "}");
    proto = gsonWithEnumNumbers.fromJson(json, InnerMessage.class);
    assertThat(proto.getContent()).isEqualTo(InnerMessage.Type.IMAGE);
    rebuilt = gsonWithEnumNumbers.toJson(proto);
    assertThat(rebuilt).isEqualTo("{\"content\":2}");
  }

  @Test
  public void testProtoWithAnnotations_deserializeUnrecognizedEnumNumber() {
    String json = String.format("{  %n" + "   \"content\":\"99\"%n" + "}");
    var e =
        assertThrows(
            JsonParseException.class, () -> gsonWithEnumNumbers.fromJson(json, InnerMessage.class));
    assertThat(e).hasMessageThat().isEqualTo("Error while parsing proto");
    assertThat(e).hasCauseThat().hasMessageThat().isEqualTo("Unrecognized enum value: 99");
  }

  @Test
  public void testProtoWithAnnotations_serialize() {
    ProtoWithAnnotations proto =
        ProtoWithAnnotations.newBuilder()
            .setId("09f3j20839h032y0329hf30932h0nffn")
            .setOuterMessage(
                OuterMessage.newBuilder()
                    .setMonth(14)
                    .setYear(6650)
                    .setLongTimestamp(468406876880768L))
            .setInnerMessage1(
                InnerMessage.newBuilder()
                    .setNIdCt(12)
                    .setContent(InnerMessage.Type.IMAGE)
                    .addData(InnerMessage.Data.newBuilder().setData("data$$").setWidth(200))
                    .addData(InnerMessage.Data.newBuilder().setHeight(56)))
            .build();

    String json = gsonWithLowerHyphen.toJson(proto);
    assertThat(json)
        .isEqualTo(
            "{\"id\":\"09f3j20839h032y0329hf30932h0nffn\","
                + "\"expiration_date\":{"
                + "\"month\":14,"
                + "\"year\":6650,"
                + "\"timeStamp\":468406876880768"
                + "},"
                // This field should be using hyphens
                + "\"inner-message-1\":{"
                + "\"n--id-ct\":12,"
                + "\"content\":2,"
                + "\"$binary_data$\":["
                + "{"
                + "\"data\":\"data$$\","
                + "\"width\":200"
                + "},"
                + "{"
                + "\"height\":56"
                + "}]"
                + "}"
                + "}");

    ProtoWithAnnotations rebuilt = gsonWithLowerHyphen.fromJson(json, ProtoWithAnnotations.class);
    assertThat(rebuilt).isEqualTo(proto);
  }
}
99cc4cb1 Migrate all tests to Truth & use `assertThrows` (#2687)
7573bf51 Bump the maven group with 14 updates (#2696)
6ebbc9d9 Add JPMS module test (#2685)
4f12c00e [maven-release-plugin] prepare for next development iteration
828a97be [maven-release-plugin] prepare release gson-parent-2.11.0
b153ca18 [maven-release-plugin] rollback the release of gson-parent-2.11.0
0e3d2aab [maven-release-plugin] prepare for next development iteration
545b802d [maven-release-plugin] prepare release gson-parent-2.11.0
18b08922 Bump the maven group with 11 updates (#2660)
d32aca16 Update to proto 4.26.1. (#2662)
abeb7ee1 Bump com.google.protobuf:protobuf-java from 3.25.2 to 3.25.3 (#2620)
51cce39e Bump com.google.protobuf:protobuf-java from 3.25.1 to 3.25.2 (#2596)
51878082 Enable additional Error Prone checks & fix violations (#2561)
c645db55 Bump com.google.guava:guava from 32.1.3-jre to 33.0.0-jre
4197bb65 Add CI build using JDK 21 (#2552)
b7c3e1d0 Make Maven build reproducible (#2543)
2c94c757 Formats codebase (#2531)
1bba75c8 Bump com.google.guava:guava from 32.1.2-jre to 32.1.3-jre (#2508)
55de17b9 Bump com.google.guava:guava from 32.1.1-jre to 32.1.2-jre (#2461)
3d33a862 Bump com.google.guava:guava from 32.0.1-jre to 32.1.1-jre (#2444)
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:22:import com.google.gson.protobuf.ProtoTypeAdapter;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:23:import com.google.gson.protobuf.ProtoTypeAdapter.EnumSerialization;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithPrimitiveTypesTest.java:38:                ProtoTypeAdapter.newBuilder()
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:24:import com.google.gson.protobuf.ProtoTypeAdapter;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:25:import com.google.gson.protobuf.ProtoTypeAdapter.EnumSerialization;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:48:                ProtoTypeAdapter.newBuilder()
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithComplexAndRepeatedFieldsTest.java:56:                ProtoTypeAdapter.newBuilder()
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:25:import com.google.gson.protobuf.ProtoTypeAdapter;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:26:import com.google.gson.protobuf.ProtoTypeAdapter.EnumSerialization;
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:47:    ProtoTypeAdapter.Builder protoTypeAdapter =
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:48:        ProtoTypeAdapter.newBuilder()
./proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsTest.java:50:            .addSerializedNameExtension(Annotations.serializedName)

~~~

#### 3. view

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "start": 125,
 "end": 350
}
~~~

**Result 3**

~~~
proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java, lines 125-350 of 407
125	    public Builder setFieldNameSerializationFormat(
126	        CaseFormat fromFieldNameFormat, CaseFormat toFieldNameFormat) {
127	      this.protoFormat = fromFieldNameFormat;
128	      this.jsonFormat = toFieldNameFormat;
129	      return this;
130	    }
131
132	    /**
133	     * Adds a field proto annotation that, when set, overrides the default field name
134	     * serialization/deserialization. For example, if you add the '{@code serialized_name}'
135	     * annotation and you define a field in your proto like the one below:
136	     *
137	     * <pre>
138	     * string client_app_id = 1 [(serialized_name) = "appId"];
139	     * </pre>
140	     *
141	     * ...the adapter will serialize the field using '{@code appId}' instead of the default ' {@code
142	     * clientAppId}'. This lets you customize the name serialization of any proto field.
143	     */
144	    @CanIgnoreReturnValue
145	    public Builder addSerializedNameExtension(
146	        Extension<FieldOptions, String> serializedNameExtension) {
147	      serializedNameExtensions.add(requireNonNull(serializedNameExtension));
148	      return this;
149	    }
150
151	    /**
152	     * Adds an enum value proto annotation that, when set, overrides the default <b>enum</b> value
153	     * serialization/deserialization of this adapter. For example, if you add the ' {@code
154	     * serialized_value}' annotation and you define an enum in your proto like the one below:
155	     *
156	     * <pre>
157	     * enum MyEnum {
158	     *   UNKNOWN = 0;
159	     *   CLIENT_APP_ID = 1 [(serialized_value) = "APP_ID"];
160	     *   TWO = 2 [(serialized_value) = "2"];
161	     * }
162	     * </pre>
163	     *
164	     * ...the adapter will serialize the value {@code CLIENT_APP_ID} as "{@code APP_ID}" and the
165	     * value {@code TWO} as "{@code 2}". This works for both serialization and deserialization.
166	     *
167	     * <p>Note that you need to set the enum serialization of this adapter to {@link
168	     * EnumSerialization#NAME}, otherwise these annotations will be ignored.
169	     */
170	    @CanIgnoreReturnValue
171	    public Builder addSerializedEnumValueExtension(
172	        Extension<EnumValueOptions, String> serializedEnumValueExtension) {
173	      serializedEnumValueExtensions.add(requireNonNull(serializedEnumValueExtension));
174	      return this;
175	    }
176
177	    public ProtoTypeAdapter build() {
178	      return new ProtoTypeAdapter(
179	          enumSerialization,
180	          protoFormat,
181	          jsonFormat,
182	          serializedNameExtensions,
183	          serializedEnumValueExtensions);
184	    }
185	  }
186
187	  /**
188	   * Creates a new {@link ProtoTypeAdapter} builder, defaulting enum serialization to {@link
189	   * EnumSerialization#NAME} and converting field serialization from {@link
190	   * CaseFormat#LOWER_UNDERSCORE} to {@link CaseFormat#LOWER_CAMEL}.
191	   */
192	  public static Builder newBuilder() {
193	    return new Builder(EnumSerialization.NAME, CaseFormat.LOWER_UNDERSCORE, CaseFormat.LOWER_CAMEL);
194	  }
195
196	  private static final FieldDescriptor.Type ENUM_TYPE = FieldDescriptor.Type.ENUM;
197
198	  private static final ConcurrentMap<String, ConcurrentMap<Class<?>, Method>> mapOfMapOfMethods =
199	      new MapMaker().makeMap();
200
201	  private final EnumSerialization enumSerialization;
202	  private final CaseFormat protoFormat;
203	  private final CaseFormat jsonFormat;
204	  private final Set<Extension<FieldOptions, String>> serializedNameExtensions;
205	  private final Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions;
206
207	  private ProtoTypeAdapter(
208	      EnumSerialization enumSerialization,
209	      CaseFormat protoFormat,
210	      CaseFormat jsonFormat,
211	      Set<Extension<FieldOptions, String>> serializedNameExtensions,
212	      Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions) {
213	    this.enumSerialization = enumSerialization;
214	    this.protoFormat = protoFormat;
215	    this.jsonFormat = jsonFormat;
216	    this.serializedNameExtensions = serializedNameExtensions;
217	    this.serializedEnumValueExtensions = serializedEnumValueExtensions;
218	  }
219
220	  @Override
221	  public JsonElement serialize(Message src, Type typeOfSrc, JsonSerializationContext context) {
222	    JsonObject ret = new JsonObject();
223	    final Map<FieldDescriptor, Object> fields = src.getAllFields();
224
225	    for (Map.Entry<FieldDescriptor, Object> fieldPair : fields.entrySet()) {
226	      final FieldDescriptor desc = fieldPair.getKey();
227	      String name = getCustSerializedName(desc.getOptions(), desc.getName());
228
229	      if (desc.getType() == ENUM_TYPE) {
230	        // Enum collections are also returned as ENUM_TYPE
231	        if (fieldPair.getValue() instanceof Collection) {
232	          // Build the array to avoid infinite loop
233	          JsonArray array = new JsonArray();
234	          @SuppressWarnings("unchecked")
235	          Collection<EnumValueDescriptor> enumDescs =
236	              (Collection<EnumValueDescriptor>) fieldPair.getValue();
237	          for (EnumValueDescriptor enumDesc : enumDescs) {
238	            array.add(context.serialize(getEnumValue(enumDesc)));
239	            ret.add(name, array);
240	          }
241	        } else {
242	          EnumValueDescriptor enumDesc = ((EnumValueDescriptor) fieldPair.getValue());
243	          ret.add(name, context.serialize(getEnumValue(enumDesc)));
244	        }
245	      } else {
246	        ret.add(name, context.serialize(fieldPair.getValue()));
247	      }
248	    }
249	    return ret;
250	  }
251
252	  @Override
253	  public Message deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context)
254	      throws JsonParseException {
255	    try {
256	      JsonObject jsonObject = json.getAsJsonObject();
257	      @SuppressWarnings("unchecked")
258	      Class<? extends Message> protoClass = (Class<? extends Message>) typeOfT;
259
260	      if (DynamicMessage.class.isAssignableFrom(protoClass)) {
261	        throw new IllegalStateException("only generated messages are supported");
262	      }
263
264	      // Invoke the ProtoClass.newBuilder() method
265	      Message.Builder protoBuilder =
266	          (Message.Builder) getCachedMethod(protoClass, "newBuilder").invoke(null);
267
268	      Message defaultInstance =
269	          (Message) getCachedMethod(protoClass, "getDefaultInstance").invoke(null);
270
271	      Descriptor protoDescriptor =
272	          (Descriptor) getCachedMethod(protoClass, "getDescriptor").invoke(null);
273	      // Call setters on all of the available fields
274	      for (FieldDescriptor fieldDescriptor : protoDescriptor.getFields()) {
275	        String jsonFieldName =
276	            getCustSerializedName(fieldDescriptor.getOptions(), fieldDescriptor.getName());
277
278	        JsonElement jsonElement = jsonObject.get(jsonFieldName);
279	        if (jsonElement != null && !jsonElement.isJsonNull()) {
280	          // Do not reuse jsonFieldName here, it might have a custom value
281	          Object fieldValue;
282	          if (fieldDescriptor.getType() == ENUM_TYPE) {
283	            if (jsonElement.isJsonArray()) {
284	              // Handling array
285	              Collection<EnumValueDescriptor> enumCollection =
286	                  new ArrayList<>(jsonElement.getAsJsonArray().size());
287	              for (JsonElement element : jsonElement.getAsJsonArray()) {
288	                enumCollection.add(
289	                    findValueByNameAndExtension(fieldDescriptor.getEnumType(), element));
290	              }
291	              fieldValue = enumCollection;
292	            } else {
293	              // No array, just a plain value
294	              fieldValue = findValueByNameAndExtension(fieldDescriptor.getEnumType(), jsonElement);
295	            }
296	            protoBuilder.setField(fieldDescriptor, fieldValue);
297	          } else if (fieldDescriptor.isRepeated()) {
298	            // If the type is an array, then we have to grab the type from the class.
299	            // protobuf java field names are always lower camel case
300	            String protoArrayFieldName =
301	                protoFormat.to(CaseFormat.LOWER_CAMEL, fieldDescriptor.getName()) + "_";
302	            Field protoArrayField = protoClass.getDeclaredField(protoArrayFieldName);
303	            Type protoArrayFieldType = protoArrayField.getGenericType();
304	            fieldValue = context.deserialize(jsonElement, protoArrayFieldType);
305	            protoBuilder.setField(fieldDescriptor, fieldValue);
306	          } else {
307	            Object field = defaultInstance.getField(fieldDescriptor);
308	            fieldValue = context.deserialize(jsonElement, field.getClass());
309	            protoBuilder.setField(fieldDescriptor, fieldValue);
310	          }
311	        }
312	      }
313	      return protoBuilder.build();
314	    } catch (Exception e) {
315	      throw new JsonParseException("Error while parsing proto", e);
316	    }
317	  }
318
319	  /**
320	   * Retrieves the custom field name from the given options, and if not found, returns the specified
321	   * default name.
322	   */
323	  private String getCustSerializedName(FieldOptions options, String defaultName) {
324	    for (Extension<FieldOptions, String> extension : serializedNameExtensions) {
325	      if (options.hasExtension(extension)) {
326	        return options.getExtension(extension);
327	      }
328	    }
329	    return protoFormat.to(jsonFormat, defaultName);
330	  }
331
332	  /**
333	   * Retrieves the custom enum value name from the given options, and if not found, returns the
334	   * specified default value.
335	   */
336	  private String getCustSerializedEnumValue(EnumValueOptions options, String defaultValue) {
337	    for (Extension<EnumValueOptions, String> extension : serializedEnumValueExtensions) {
338	      if (options.hasExtension(extension)) {
339	        return options.getExtension(extension);
340	      }
341	    }
342	    return defaultValue;
343	  }
344
345	  /**
346	   * Returns the enum value to use for serialization, depending on the value of {@link
347	   * EnumSerialization} that was given to this adapter.
348	   */
349	  private Object getEnumValue(EnumValueDescriptor enumDesc) {
350	    if (enumSerialization == EnumSerialization.NAME) {
~~~

#### 4. bash

~~~
{
 "command": "cd /testbed && ls proto proto/target; cat proto/README.md; ls ~/.m2/repository/com/google/protobuf ~/.m2/repository/com/google/protobuf/*; ls proto/target/generated-test-sources/protobuf 2>&1; (mvn -o -q -pl proto -am test -DfailIfNoTests=false -Dtest='Protos*' 2>&1 | tail -30)",
 "timeout_s": 600
}
~~~

**Result 4**

~~~
exit code 0, 12.0s
proto:
README.md
pom.xml
src
target

proto/target:
classes
generated-sources
generated-test-sources
gson-proto.jar
maven-archiver
maven-status
protoc-dependencies
protoc-plugins
reports
spotless-index
test-classes
# proto

This Maven module contains the source code for a JSON serializer and deserializer for
[Protocol Buffers (protobuf)](https://developers.google.com/protocol-buffers/docs/javatutorial)
messages.

The artifacts created by this module are currently not deployed to Maven Central.
/root/.m2/repository/com/google/protobuf:
protobuf-bom
protobuf-java
protobuf-parent
protoc

/root/.m2/repository/com/google/protobuf/protobuf-bom:
3.19.6
4.27.0

/root/.m2/repository/com/google/protobuf/protobuf-java:
3.19.6
4.27.0

/root/.m2/repository/com/google/protobuf/protobuf-parent:
3.19.6
4.27.0

/root/.m2/repository/com/google/protobuf/protoc:
4.27.0
java
 [proguard] ProGuard, version 7.5.0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project gson: No tests matching pattern "Protos*" were executed! (Set -Dsurefire.failIfNoSpecifiedTests=false to ignore this error.) -> [Help 1]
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
The rule goes in `getCustSerializedName`, which both serialize and deserialize use. I'll write the tests and proto definitions first.
~~~

#### 5. edit

~~~
{
 "path": "proto/src/test/proto/bag.proto",
 "old": "  optional InnerMessage inner_message_1 = 3;\n  optional InnerMessage inner_message_2 = 4;\n}",
 "new": "  optional InnerMessage inner_message_1 = 3;\n  optional InnerMessage inner_message_2 = 4;\n}\n\n// -- A message mixing custom annotations with the built-in json_name option\n\nmessage ProtoWithAnnotationsAndJsonNames {\n  optional string neither_name = 1;\n  optional string json_name_only = 2 [json_name = \"Json_Name-1\"];\n  optional string annotation_only = 3 [(serialized_name) = \"Annotation-Name\"];\n  optional string both_names = 4 [json_name = \"json-both\", (serialized_name) = \"annotation-both\"];\n  // Explicitly set to the name which protoc derives by default\n  optional string explicit_default = 5 [json_name = \"explicitDefault\"];\n  repeated int32 repeated_ints = 6 [json_name = \"INTS\"];\n\n  enum Kind {\n    UNKNOWN = 0;\n    FIRST = 1;\n  }\n  optional Kind single_kind = 7 [json_name = \"KIND\"];\n  repeated Kind repeated_kinds = 8 [json_name = \"KINDS\"];\n  optional ProtoWithAnnotationsAndJsonNames nested_message = 9 [json_name = \"NESTED\"];\n}"
}
~~~

**Result 5**

~~~
Edited proto/src/test/proto/bag.proto (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java",
 "content": "/*\n * Copyright (C) 2024 Google Inc.\n *\n * Licensed under the Apache License, Version 2.0 (the \"License\");\n * you may not use this file except in compliance with the License.\n * You may obtain a copy of the License at\n *\n * http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage com.google.gson.protobuf.functional;\n\nimport static com.google.common.truth.Truth.assertThat;\n\nimport com.google.common.base.CaseFormat;\nimport com.google.gson.Gson;\nimport com.google.gson.GsonBuilder;\nimport com.google.gson.protobuf.ProtoTypeAdapter;\nimport com.google.gson.protobuf.generated.Annotations;\nimport com.google.gson.protobuf.generated.Bag.ProtoWithAnnotationsAndJsonNames;\nimport com.google.gson.protobuf.generated.Bag.ProtoWithAnnotationsAndJsonNames.Kind;\nimport com.google.protobuf.GeneratedMessage;\nimport org.junit.Test;\n\n/**\n * Functional tests for protocol buffers using the built-in {@code json_name} field option, possibly\n * combined with custom field name annotations.\n */\npublic class ProtosWithAnnotationsAndJsonNamesTest {\n  private static final ProtoWithAnnotationsAndJsonNames PROTO =\n      ProtoWithAnnotationsAndJsonNames.newBuilder()\n          .setNeitherName(\"a\")\n          .setJsonNameOnly(\"b\")\n          .setAnnotationOnly(\"c\")\n          .setBothNames(\"d\")\n          .setExplicitDefault(\"e\")\n          .build();\n\n  private static Gson createGson(ProtoTypeAdapter.Builder builder) {\n    return new GsonBuilder()\n        .registerTypeHierarchyAdapter(GeneratedMessage.class, builder.build())\n        .create();\n  }\n\n  private static void assertRoundTrip(\n      ProtoTypeAdapter.Builder builder, ProtoWithAnnotationsAndJsonNames proto, String json) {\n    Gson gson = createGson(builder);\n    assertThat(gson.toJson(proto)).isEqualTo(json);\n    assertThat(gson.fromJson(json, ProtoWithAnnotationsAndJsonNames.class)).isEqualTo(proto);\n  }\n\n  @Test\n  public void testJsonNameIgnoredByDefault() {\n    String json =\n        \"{\\\"neitherName\\\":\\\"a\\\",\\\"jsonNameOnly\\\":\\\"b\\\",\\\"Annotation-Name\\\":\\\"c\\\",\"\n            + \"\\\"annotation-both\\\":\\\"d\\\",\\\"explicitDefault\\\":\\\"e\\\"}\";\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder().addSerializedNameExtension(Annotations.serializedName),\n        PROTO,\n        json);\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder()\n            .addSerializedNameExtension(Annotations.serializedName)\n            .setShouldUseJsonNameFieldOption(true)\n            .setShouldUseJsonNameFieldOption(false),\n        PROTO,\n        json);\n  }\n\n  @Test\n  public void testNeitherEnabled() {\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder(),\n        PROTO,\n        \"{\\\"neitherName\\\":\\\"a\\\",\\\"jsonNameOnly\\\":\\\"b\\\",\\\"annotationOnly\\\":\\\"c\\\",\"\n            + \"\\\"bothNames\\\":\\\"d\\\",\\\"explicitDefault\\\":\\\"e\\\"}\");\n  }\n\n  @Test\n  public void testJsonNameWithoutRegisteredAnnotation() {\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder().setShouldUseJsonNameFieldOption(true),\n        PROTO,\n        \"{\\\"neitherName\\\":\\\"a\\\",\\\"Json_Name-1\\\":\\\"b\\\",\\\"annotationOnly\\\":\\\"c\\\",\"\n            + \"\\\"json-both\\\":\\\"d\\\",\\\"explicitDefault\\\":\\\"e\\\"}\");\n  }\n\n  @Test\n  public void testAnnotationTakesPrecedenceOverJsonName() {\n    String json =\n        \"{\\\"neitherName\\\":\\\"a\\\",\\\"Json_Name-1\\\":\\\"b\\\",\\\"Annotation-Name\\\":\\\"c\\\",\"\n            + \"\\\"annotation-both\\\":\\\"d\\\",\\\"explicitDefault\\\":\\\"e\\\"}\";\n    // The order of the builder calls must not matter\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder()\n            .setShouldUseJsonNameFieldOption(true)\n            .addSerializedNameExtension(Annotations.serializedName),\n        PROTO,\n        json);\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder()\n            .addSerializedNameExtension(Annotations.serializedName)\n            .setShouldUseJsonNameFieldOption(true),\n        PROTO,\n        json);\n  }\n\n  @Test\n  public void testJsonNameIgnoresFieldNameSerializationFormat() {\n    // Only fields without explicit name are affected by the format\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder()\n            .setFieldNameSerializationFormat(CaseFormat.LOWER_UNDERSCORE, CaseFormat.LOWER_HYPHEN)\n            .addSerializedNameExtension(Annotations.serializedName)\n            .setShouldUseJsonNameFieldOption(true),\n        PROTO,\n        \"{\\\"neither-name\\\":\\\"a\\\",\\\"Json_Name-1\\\":\\\"b\\\",\\\"Annotation-Name\\\":\\\"c\\\",\"\n            + \"\\\"annotation-both\\\":\\\"d\\\",\\\"explicitDefault\\\":\\\"e\\\"}\");\n  }\n\n  @Test\n  public void testJsonNameForAllKindsOfFields() {\n    ProtoWithAnnotationsAndJsonNames proto =\n        ProtoWithAnnotationsAndJsonNames.newBuilder()\n            .addRepeatedInts(1)\n            .addRepeatedInts(2)\n            .setSingleKind(Kind.FIRST)\n            .addRepeatedKinds(Kind.UNKNOWN)\n            .addRepeatedKinds(Kind.FIRST)\n            .setNestedMessage(\n                ProtoWithAnnotationsAndJsonNames.newBuilder().setJsonNameOnly(\"nested\"))\n            .build();\n    assertRoundTrip(\n        ProtoTypeAdapter.newBuilder().setShouldUseJsonNameFieldOption(true),\n        proto,\n        \"{\\\"INTS\\\":[1,2],\\\"KIND\\\":\\\"FIRST\\\",\\\"KINDS\\\":[\\\"UNKNOWN\\\",\\\"FIRST\\\"],\"\n            + \"\\\"NESTED\\\":{\\\"Json_Name-1\\\":\\\"nested\\\"}}\");\n  }\n\n  @Test\n  public void testOverriddenNamesAreNotDeserialized() {\n    Gson gson =\n        createGson(\n            ProtoTypeAdapter.newBuilder()\n                .addSerializedNameExtension(Annotations.serializedName)\n                .setShouldUseJsonNameFieldOption(true));\n    ProtoWithAnnotationsAndJsonNames proto =\n        gson.fromJson(\n            \"{\\\"jsonNameOnly\\\":\\\"x\\\",\\\"json-both\\\":\\\"y\\\",\\\"bothNames\\\":\\\"z\\\"}\",\n            ProtoWithAnnotationsAndJsonNames.class);\n    assertThat(proto).isEqualTo(ProtoWithAnnotationsAndJsonNames.getDefaultInstance());\n  }\n}\n"
}
~~~

**Result 6**

~~~
Created proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl proto -am test -Dsurefire.failIfNoSpecifiedTests=false -Dtest='Protos*' 2>&1 | grep -v \"^\\[ERROR\\] *$\" | head -30; git status --short",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 18.7s
 [proguard] ProGuard, version 7.5.0
[ERROR] COMPILATION ERROR :
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[69,13] cannot find symbol
  symbol:   method setShouldUseJsonNameFieldOption(boolean)
  location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[87,38] cannot find symbol
  symbol:   method setShouldUseJsonNameFieldOption(boolean)
  location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[101,13] cannot find symbol
  symbol:   method setShouldUseJsonNameFieldOption(boolean)
  location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[108,13] cannot find symbol
  symbol:   method setShouldUseJsonNameFieldOption(boolean)
  location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[120,13] cannot find symbol
  symbol:   method setShouldUseJsonNameFieldOption(boolean)
  location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[139,38] cannot find symbol
  symbol:   method setShouldUseJsonNameFieldOption(boolean)
  location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[151,17] cannot find symbol
  symbol:   method setShouldUseJsonNameFieldOption(boolean)
  location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.13.0:testCompile (default-testCompile) on project proto: Compilation failure: Compilation failure:
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[69,13] cannot find symbol
[ERROR]   symbol:   method setShouldUseJsonNameFieldOption(boolean)
[ERROR]   location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
[ERROR] /testbed/proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java:[87,38] cannot find symbol
[ERROR]   symbol:   method setShouldUseJsonNameFieldOption(boolean)
[ERROR]   location: class com.google.gson.protobuf.ProtoTypeAdapter.Builder
 M proto/src/test/proto/bag.proto
?? proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java

~~~

**Assistant**

~~~
The tests fail only because the setter doesn't exist yet, as expected. Next, the source change.
~~~

#### 8. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": " *   string os_build_id = 1 [(serialized_name) = \"osBuildID\"];\n * }\n * </pre>\n *",
 "new": " *   string os_build_id = 1 [(serialized_name) = \"osBuildID\"];\n * }\n * </pre>\n *\n * <p>Custom names can also be read from the built-in {@code json_name} field option, see {@link\n * Builder#setShouldUseJsonNameFieldOption(boolean)}.\n *"
}
~~~

**Result 8**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "    private CaseFormat jsonFormat;\n\n    private Builder(",
 "new": "    private CaseFormat jsonFormat;\n    private boolean shouldUseJsonNameFieldOption = false;\n\n    private Builder("
}
~~~

**Result 9**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "    public ProtoTypeAdapter build() {",
 "new": "    /**\n     * Sets whether the built-in {@code json_name} field option, when explicitly set on a proto\n     * field, overrides the default field name serialization/deserialization. This is disabled by\n     * default. For example, if you enable it and you define a field in your proto like the one\n     * below:\n     *\n     * <pre>\n     * string client_app_id = 1 [json_name = \"appId\"];\n     * </pre>\n     *\n     * ...the adapter will serialize the field using '{@code appId}' instead of the default '{@code\n     * clientAppId}'. The name is used as is; the format set with {@link\n     * #setFieldNameSerializationFormat(CaseFormat, CaseFormat)} only applies to fields without\n     * custom name.\n     *\n     * <p>Annotations added with {@link #addSerializedNameExtension(Extension)} take precedence over\n     * {@code json_name} for fields which have both, regardless of the order in which the methods of\n     * this builder are called.\n     *\n     * <p>Note that {@code json_name} is not part of {@link FieldOptions}, and can therefore not be\n     * added with {@link #addSerializedNameExtension(Extension)}.\n     */\n    @CanIgnoreReturnValue\n    public Builder setShouldUseJsonNameFieldOption(boolean shouldUseJsonNameFieldOption) {\n      this.shouldUseJsonNameFieldOption = shouldUseJsonNameFieldOption;\n      return this;\n    }\n\n    public ProtoTypeAdapter build() {"
}
~~~

**Result 10**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "          serializedNameExtensions,\n          serializedEnumValueExtensions);",
 "new": "          serializedNameExtensions,\n          serializedEnumValueExtensions,\n          shouldUseJsonNameFieldOption);"
}
~~~

**Result 11**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "  private final Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions;\n\n  private ProtoTypeAdapter(",
 "new": "  private final Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions;\n  private final boolean shouldUseJsonNameFieldOption;\n\n  private ProtoTypeAdapter("
}
~~~

**Result 12**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "      Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions) {",
 "new": "      Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions,\n      boolean shouldUseJsonNameFieldOption) {"
}
~~~

**Result 13**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "    this.serializedEnumValueExtensions = serializedEnumValueExtensions;\n  }",
 "new": "    this.serializedEnumValueExtensions = serializedEnumValueExtensions;\n    this.shouldUseJsonNameFieldOption = shouldUseJsonNameFieldOption;\n  }"
}
~~~

**Result 14**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "getCustSerializedName(desc.getOptions(), desc.getName());",
 "new": "getCustSerializedName(desc);"
}
~~~

**Result 15**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "        String jsonFieldName =\n            getCustSerializedName(fieldDescriptor.getOptions(), fieldDescriptor.getName());",
 "new": "        String jsonFieldName = getCustSerializedName(fieldDescriptor);"
}
~~~

**Result 16**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "   * Retrieves the custom field name from the given options, and if not found, returns the specified\n   * default name.\n   */\n  private String getCustSerializedName(FieldOptions options, String defaultName) {\n    for",
 "new": "   * Retrieves the custom name of the given field: the value of a registered serialized name\n   * extension or otherwise, if enabled, the value of the {@code json_name} option. If neither is\n   * found, returns the proto field name converted to the JSON field name format.\n   */\n  private String getCustSerializedName(FieldDescriptor fieldDescriptor) {\n    FieldOptions options = fieldDescriptor.getOptions();\n    for"
}
~~~

**Result 17**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java",
 "old": "    return protoFormat.to(jsonFormat, defaultName);",
 "new": "    // `getJsonName()` falls back to a derived name, so check if the option was explicitly set\n    if (shouldUseJsonNameFieldOption && fieldDescriptor.toProto().hasJsonName()) {\n      return fieldDescriptor.getJsonName();\n    }\n    return protoFormat.to(jsonFormat, fieldDescriptor.getName());"
}
~~~

**Result 18**

~~~
Edited proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl proto -am test -Dsurefire.failIfNoSpecifiedTests=false -Dtest='Protos*' 2>&1 | head -40; grep -h \"tests=\" proto/target/surefire-reports/*.xml | grep -o ' name=\"[^\"]*\"\\| tests=\"[0-9]*\"\\| failures=\"[0-9]*\"\\| errors=\"[0-9]*\"' | paste -sd' '; mvn -o -q -pl proto spotless:check 2>&1 | head -30; git diff proto/src/main; git status --short",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 22.8s
 [proguard] ProGuard, version 7.5.0
 name="com.google.gson.protobuf.functional.ProtosWithAnnotationsAndJsonNamesTest"  tests="7"  errors="0"  failures="0"  name="com.google.gson.protobuf.functional.ProtosWithAnnotationsTest"  tests="6"  errors="0"  failures="0"  name="com.google.gson.protobuf.functional.ProtosWithComplexAndRepeatedFieldsTest"  tests="4"  errors="0"  failures="0"  name="com.google.gson.protobuf.functional.ProtosWithPrimitiveTypesTest"  tests="5"  errors="0"  failures="0"
diff --git a/proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java b/proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java
index 7b872f18..62e34e5d 100644
--- a/proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java
+++ b/proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java
@@ -66,6 +66,9 @@ import java.util.concurrent.ConcurrentMap;
  * }
  * </pre>
  *
+ * <p>Custom names can also be read from the built-in {@code json_name} field option, see {@link
+ * Builder#setShouldUseJsonNameFieldOption(boolean)}.
+ *
  * @author Inderjeet Singh
  * @author Emmanuel Cron
  * @author Stanley Wang
@@ -89,6 +92,7 @@ public class ProtoTypeAdapter implements JsonSerializer<Message>, JsonDeserializ
     private EnumSerialization enumSerialization;
     private CaseFormat protoFormat;
     private CaseFormat jsonFormat;
+    private boolean shouldUseJsonNameFieldOption = false;

     private Builder(
         EnumSerialization enumSerialization,
@@ -174,13 +178,42 @@ public class ProtoTypeAdapter implements JsonSerializer<Message>, JsonDeserializ
       return this;
     }

+    /**
+     * Sets whether the built-in {@code json_name} field option, when explicitly set on a proto
+     * field, overrides the default field name serialization/deserialization. This is disabled by
+     * default. For example, if you enable it and you define a field in your proto like the one
+     * below:
+     *
+     * <pre>
+     * string client_app_id = 1 [json_name = "appId"];
+     * </pre>
+     *
+     * ...the adapter will serialize the field using '{@code appId}' instead of the default '{@code
+     * clientAppId}'. The name is used as is; the format set with {@link
+     * #setFieldNameSerializationFormat(CaseFormat, CaseFormat)} only applies to fields without
+     * custom name.
+     *
+     * <p>Annotations added with {@link #addSerializedNameExtension(Extension)} take precedence over
+     * {@code json_name} for fields which have both, regardless of the order in which the methods of
+     * this builder are called.
+     *
+     * <p>Note that {@code json_name} is not part of {@link FieldOptions}, and can therefore not be
+     * added with {@link #addSerializedNameExtension(Extension)}.
+     */
+    @CanIgnoreReturnValue
+    public Builder setShouldUseJsonNameFieldOption(boolean shouldUseJsonNameFieldOption) {
+      this.shouldUseJsonNameFieldOption = shouldUseJsonNameFieldOption;
+      return this;
+    }
+
     public ProtoTypeAdapter build() {
       return new ProtoTypeAdapter(
           enumSerialization,
           protoFormat,
           jsonFormat,
           serializedNameExtensions,
-          serializedEnumValueExtensions);
+          serializedEnumValueExtensions,
+          shouldUseJsonNameFieldOption);
     }
   }

@@ -203,18 +236,21 @@ public class ProtoTypeAdapter implements JsonSerializer<Message>, JsonDeserializ
   private final CaseFormat jsonFormat;
   private final Set<Extension<FieldOptions, String>> serializedNameExtensions;
   private final Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions;
+  private final boolean shouldUseJsonNameFieldOption;

   private ProtoTypeAdapter(
       EnumSerialization enumSerialization,
       CaseFormat protoFormat,
       CaseFormat jsonFormat,
       Set<Extension<FieldOptions, String>> serializedNameExtensions,
-      Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions) {
+      Set<Extension<EnumValueOptions, String>> serializedEnumValueExtensions,
+      boolean shouldUseJsonNameFieldOption) {
     this.enumSerialization = enumSerialization;
     this.protoFormat = protoFormat;
     this.jsonFormat = jsonFormat;
     this.serializedNameExtensions = serializedNameExtensions;
     this.serializedEnumValueExtensions = serializedEnumValueExtensions;
+    this.shouldUseJsonNameFieldOption = shouldUseJsonNameFieldOption;
   }

   @Override
@@ -224,7 +260,7 @@ public class ProtoTypeAdapter implements JsonSerializer<Message>, JsonDeserializ

     for (Map.Entry<FieldDescriptor, Object> fieldPair : fields.entrySet()) {
       final FieldDescriptor desc = fieldPair.getKey();
-      String name = getCustSerializedName(desc.getOptions(), desc.getName());
+      String name = getCustSerializedName(desc);

       if (desc.getType() == ENUM_TYPE) {
         // Enum collections are also returned as ENUM_TYPE
@@ -272,8 +308,7 @@ public class ProtoTypeAdapter implements JsonSerializer<Message>, JsonDeserializ
           (Descriptor) getCachedMethod(protoClass, "getDescriptor").invoke(null);
       // Call setters on all of the available fields
       for (FieldDescriptor fieldDescriptor : protoDescriptor.getFields()) {
-        String jsonFieldName =
-            getCustSerializedName(fieldDescriptor.getOptions(), fieldDescriptor.getName());
+        String jsonFieldName = getCustSerializedName(fieldDescriptor);

         JsonElement jsonElement = jsonObject.get(jsonFieldName);
         if (jsonElement != null && !jsonElement.isJsonNull()) {
@@ -317,16 +352,22 @@ public class ProtoTypeAdapter implements JsonSerializer<Message>, JsonDeserializ
   }

   /**
-   * Retrieves the custom field name from the given options, and if not found, returns the specified
-   * default name.
+   * Retrieves the custom name of the given field: the value of a registered serialized name
+   * extension or otherwise, if enabled, the value of the {@code json_name} option. If neither is
+   * found, returns the proto field name converted to the JSON field name format.
    */
-  private String getCustSerializedName(FieldOptions options, String defaultName) {
+  private String getCustSerializedName(FieldDescriptor fieldDescriptor) {
+    FieldOptions options = fieldDescriptor.getOptions();
     for (Extension<FieldOptions, String> extension : serializedNameExtensions) {
       if (options.hasExtension(extension)) {
         return options.getExtension(extension);
       }
     }
-    return protoFormat.to(jsonFormat, defaultName);
+    // `getJsonName()` falls back to a derived name, so check if the option was explicitly set
+    if (shouldUseJsonNameFieldOption && fieldDescriptor.toProto().hasJsonName()) {
+      return fieldDescriptor.getJsonName();
+    }
+    return protoFormat.to(jsonFormat, fieldDescriptor.getName());
   }

   /**
 M proto/src/main/java/com/google/gson/protobuf/ProtoTypeAdapter.java
 M proto/src/test/proto/bag.proto
?? proto/src/test/java/com/google/gson/protobuf/functional/ProtosWithAnnotationsAndJsonNamesTest.java

~~~

**Assistant**

~~~
`ProtoTypeAdapter` can now read `json_name` for both serialization and deserialization. You turn it on with a new builder method, `setShouldUseJsonNameFieldOption(boolean)`. All 22 tests in the `proto` module pass, 7 of them new, and the formatting check is clean.

It follows the design proposed in the issue:
- **Off by default:** existing users see no change in behaviour.
- **Names used as written:** an explicit `json_name` ignores the format set with `setFieldNameSerializationFormat`. Fields without one still follow that format; I check whether the option was really set, because protobuf otherwise returns a derived name.
- **Custom annotations win:** if a field has both a registered `addSerializedNameExtension` annotation and a `json_name`, the annotation is used, whatever order the builder methods are called in.

When a field has a custom name, only that name is accepted on deserialization, not the original field name. This is how the existing annotations already work.

The source change is all in `ProtoTypeAdapter.java`, including Javadoc for the new method. The new tests are in `ProtosWithAnnotationsAndJsonNamesTest`, with a new message in `bag.proto`. They cover the default, each combination of the two options, case formats, and repeated, enum and nested fields. As test files, these are left out of the patch.
~~~

Session completed.
