# google__gson-1703

Local evaluation result: resolved.

Submitted patch SHA-256: `b5136c66c750f6051783c8ba3656a694ad72f4311510921f2574899312eb2f50`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5; git status --short; cat gson/src/main/java/com/google/gson/internal/Streams.java; grep -rln "Streams\b\|Appendable\|CharSequence" gson/src; ls gson/src/test/java/com/google/gson/internal
~~~

**Result 1**

~~~
exit code 0, 0.3s
6d2557d5 Remove unused package-private FieldAttributes methods (#2162)
2deb2099 Make `RuntimeTypeAdapterFactory` recognize subclasses only conditionally. (#2160)
924c496b Bump maven-resources-plugin from 3.2.0 to 3.3.0 (#2157)
503c20bb Rename ReflectiveTypeAdapterFactory field inclusion check method (#2121)
01062473 Bump maven-deploy-plugin from 3.0.0-M2 to 3.0.0 (#2148)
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

package com.google.gson.internal;

import com.google.gson.JsonElement;
import com.google.gson.JsonIOException;
import com.google.gson.JsonNull;
import com.google.gson.JsonParseException;
import com.google.gson.JsonSyntaxException;
import com.google.gson.internal.bind.TypeAdapters;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonWriter;
import com.google.gson.stream.MalformedJsonException;
import java.io.EOFException;
import java.io.IOException;
import java.io.Writer;

/**
 * Reads and writes GSON parse trees over streams.
 */
public final class Streams {
  private Streams() {
    throw new UnsupportedOperationException();
  }

  /**
   * Takes a reader in any state and returns the next value as a JsonElement.
   */
  public static JsonElement parse(JsonReader reader) throws JsonParseException {
    boolean isEmpty = true;
    try {
      reader.peek();
      isEmpty = false;
      return TypeAdapters.JSON_ELEMENT.read(reader);
    } catch (EOFException e) {
      /*
       * For compatibility with JSON 1.5 and earlier, we return a JsonNull for
       * empty documents instead of throwing.
       */
      if (isEmpty) {
        return JsonNull.INSTANCE;
      }
      // The stream ended prematurely so it is likely a syntax error.
      throw new JsonSyntaxException(e);
    } catch (MalformedJsonException e) {
      throw new JsonSyntaxException(e);
    } catch (IOException e) {
      throw new JsonIOException(e);
    } catch (NumberFormatException e) {
      throw new JsonSyntaxException(e);
    }
  }

  /**
   * Writes the JSON element to the writer, recursively.
   */
  public static void write(JsonElement element, JsonWriter writer) throws IOException {
    TypeAdapters.JSON_ELEMENT.write(writer, element);
  }

  public static Writer writerForAppendable(Appendable appendable) {
    return appendable instanceof Writer ? (Writer) appendable : new AppendableWriter(appendable);
  }

  /**
   * Adapts an {@link Appendable} so it can be passed anywhere a {@link Writer}
   * is used.
   */
  private static final class AppendableWriter extends Writer {
    private final Appendable appendable;
    private final CurrentWrite currentWrite = new CurrentWrite();

    AppendableWriter(Appendable appendable) {
      this.appendable = appendable;
    }

    @Override public void write(char[] chars, int offset, int length) throws IOException {
      currentWrite.chars = chars;
      appendable.append(currentWrite, offset, offset + length);
    }

    @Override public void write(int i) throws IOException {
      appendable.append((char) i);
    }

    @Override public void flush() {}
    @Override public void close() {}

    /**
     * A mutable char sequence pointing at a single char[].
     */
    static class CurrentWrite implements CharSequence {
      char[] chars;
      @Override public int length() {
        return chars.length;
      }
      @Override public char charAt(int i) {
        return chars[i];
      }
      @Override public CharSequence subSequence(int start, int end) {
        return new String(chars, start, end - start);
      }
    }
  }

}
gson/src/main/java/com/google/gson/JsonStreamParser.java
gson/src/main/java/com/google/gson/JsonElement.java
gson/src/main/java/com/google/gson/Gson.java
gson/src/main/java/com/google/gson/internal/$Gson$Types.java
gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java
gson/src/main/java/com/google/gson/internal/bind/TreeTypeAdapter.java
gson/src/main/java/com/google/gson/internal/Streams.java
gson/src/main/java/com/google/gson/stream/JsonReader.java
gson/src/main/java/com/google/gson/TypeAdapter.java
gson/src/main/java/com/google/gson/JsonParser.java
gson/src/test/java/com/google/gson/stream/JsonReaderPathTest.java
gson/src/test/java/com/google/gson/functional/RuntimeTypeAdapterFactoryFunctionalTest.java
gson/src/test/java/com/google/gson/JsonParserTest.java
ConstructorConstructorTest.java
GsonBuildConfigTest.java
GsonTypesTest.java
JavaVersionTest.java
LazilyParsedNumberTest.java
LinkedTreeMapTest.java
UnsafeAllocatorInstantiationTest.java
bind
sql

~~~

#### 2. bash

~~~
cd /testbed && git log --oneline -- gson/src/main/java/com/google/gson/internal/Streams.java | head; grep -rn "Appendable\|writerForAppendable" gson/src --include=*.java | grep -v "^gson/src/main/java/com/google/gson/internal/Streams"; cat gson/src/test/java/com/google/gson/functional/ReadersWritersTest.java
~~~

**Result 2**

~~~
exit code 0, 0.2s
49ddab9e Add CodeQL GitHub code scanning workflow (#2076)
3ff16c30 Don't use a runtime wrapper if a JsonAdapter annotation is present on a field.
7a1c94f9 Remove synthetic accessors from being generated.
eb79ec73 Add unit tests for constructors from util classes
f88eee09 removed some eclipse warnings
6f0a6a46 made inner classes static and final
6575cdeb When EOF is encountered prematurely, Streams.parse() (and JsonParser) now throw JsonSyntaxException.
582b0a0c Fixed issue 443 by relying on Streams.parse() to return a JsonNull on empty documents and throw a JsonParseException otherwise.
65df3b97 Add a type adapter for JsonElement, so it serializes just like everything else.
de727d8c Delete dead code found by coverage
gson/src/main/java/com/google/gson/Gson.java:682:   * {@link Writer}, use {@link #toJson(Object, Appendable)} instead.
gson/src/main/java/com/google/gson/Gson.java:698:   * the object to a {@link Appendable}, use {@link #toJson(Object, Type, Appendable)} instead.
gson/src/main/java/com/google/gson/Gson.java:722:   * {@link #toJson(Object, Type, Appendable)} instead.
gson/src/main/java/com/google/gson/Gson.java:729:  public void toJson(Object src, Appendable writer) throws JsonIOException {
gson/src/main/java/com/google/gson/Gson.java:740:   * type. For non-generic objects, use {@link #toJson(Object, Appendable)} instead.
gson/src/main/java/com/google/gson/Gson.java:753:  public void toJson(Object src, Type typeOfSrc, Appendable writer) throws JsonIOException {
gson/src/main/java/com/google/gson/Gson.java:755:      JsonWriter jsonWriter = newJsonWriter(Streams.writerForAppendable(writer));
gson/src/main/java/com/google/gson/Gson.java:821:  public void toJson(JsonElement jsonElement, Appendable writer) throws JsonIOException {
gson/src/main/java/com/google/gson/Gson.java:823:      JsonWriter jsonWriter = newJsonWriter(Streams.writerForAppendable(writer));
gson/src/main/java/com/google/gson/TypeAdapter.java:131:   * Unlike Gson's similar {@link Gson#toJson(JsonElement, Appendable) toJson}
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
import com.google.gson.JsonStreamParser;
import com.google.gson.JsonSyntaxException;
import com.google.gson.common.TestTypes.BagOfPrimitives;

import com.google.gson.reflect.TypeToken;
import java.util.Map;
import junit.framework.TestCase;

import java.io.CharArrayReader;
import java.io.CharArrayWriter;
import java.io.IOException;
import java.io.Reader;
import java.io.StringReader;
import java.io.StringWriter;
import java.io.Writer;

/**
 * Functional tests for the support of {@link Reader}s and {@link Writer}s.
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public class ReadersWritersTest extends TestCase {
  private Gson gson;

  @Override
  protected void setUp() throws Exception {
    super.setUp();
    gson = new Gson();
  }

  public void testWriterForSerialization() throws Exception {
    Writer writer = new StringWriter();
    BagOfPrimitives src = new BagOfPrimitives();
    gson.toJson(src, writer);
    assertEquals(src.getExpectedJson(), writer.toString());
  }

  public void testReaderForDeserialization() throws Exception {
    BagOfPrimitives expected = new BagOfPrimitives();
    Reader json = new StringReader(expected.getExpectedJson());
    BagOfPrimitives actual = gson.fromJson(json, BagOfPrimitives.class);
    assertEquals(expected, actual);
  }

  public void testTopLevelNullObjectSerializationWithWriter() {
    StringWriter writer = new StringWriter();
    gson.toJson(null, writer);
    assertEquals("null", writer.toString());
  }

  public void testTopLevelNullObjectDeserializationWithReader() {
    StringReader reader = new StringReader("null");
    Integer nullIntObject = gson.fromJson(reader, Integer.class);
    assertNull(nullIntObject);
  }

  public void testTopLevelNullObjectSerializationWithWriterAndSerializeNulls() {
    Gson gson = new GsonBuilder().serializeNulls().create();
    StringWriter writer = new StringWriter();
    gson.toJson(null, writer);
    assertEquals("null", writer.toString());
  }

  public void testTopLevelNullObjectDeserializationWithReaderAndSerializeNulls() {
    Gson gson = new GsonBuilder().serializeNulls().create();
    StringReader reader = new StringReader("null");
    Integer nullIntObject = gson.fromJson(reader, Integer.class);
    assertNull(nullIntObject);
  }

  public void testReadWriteTwoStrings() throws IOException {
    Gson gson= new Gson();
    CharArrayWriter writer= new CharArrayWriter();
    writer.write(gson.toJson("one").toCharArray());
    writer.write(gson.toJson("two").toCharArray());
    CharArrayReader reader = new CharArrayReader(writer.toCharArray());
    JsonStreamParser parser = new JsonStreamParser(reader);
    String actualOne = gson.fromJson(parser.next(), String.class);
    assertEquals("one", actualOne);
    String actualTwo = gson.fromJson(parser.next(), String.class);
    assertEquals("two", actualTwo);
  }

  public void testReadWriteTwoObjects() throws IOException {
    Gson gson= new Gson();
    CharArrayWriter writer= new CharArrayWriter();
    BagOfPrimitives expectedOne = new BagOfPrimitives(1, 1, true, "one");
    writer.write(gson.toJson(expectedOne).toCharArray());
    BagOfPrimitives expectedTwo = new BagOfPrimitives(2, 2, false, "two");
    writer.write(gson.toJson(expectedTwo).toCharArray());
    CharArrayReader reader = new CharArrayReader(writer.toCharArray());
    JsonStreamParser parser = new JsonStreamParser(reader);
    BagOfPrimitives actualOne = gson.fromJson(parser.next(), BagOfPrimitives.class);
    assertEquals("one", actualOne.stringValue);
    BagOfPrimitives actualTwo = gson.fromJson(parser.next(), BagOfPrimitives.class);
    assertEquals("two", actualTwo.stringValue);
    assertFalse(parser.hasNext());
  }

  public void testTypeMismatchThrowsJsonSyntaxExceptionForStrings() {
    try {
      gson.fromJson("true", new TypeToken<Map<String, String>>() {}.getType());
      fail();
    } catch (JsonSyntaxException expected) {
    }
  }

  public void testTypeMismatchThrowsJsonSyntaxExceptionForReaders() {
    try {
      gson.fromJson(new StringReader("true"), new TypeToken<Map<String, String>>() {}.getType());
      fail();
    } catch (JsonSyntaxException expected) {
    }
  }
}

~~~

**Assistant**

~~~
The cause is that `CurrentWrite` never overrides `toString()`. I'll write the tests first.
~~~

#### 3. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/ReadersWritersTest.java",
 "old": "  public void testTypeMismatchThrowsJsonSyntaxExceptionForStrings() {",
 "new": "  /**\n   * An {@link Appendable} which is not a {@link Writer} and which relies on\n   * {@link CharSequence#toString()} returning the characters of the sequence.\n   */\n  private static class CustomAppendable implements Appendable {\n    final StringBuilder stringBuilder = new StringBuilder();\n\n    @Override public Appendable append(char c) throws IOException {\n      stringBuilder.append(c);\n      return this;\n    }\n\n    @Override public Appendable append(CharSequence csq) throws IOException {\n      if (csq == null) {\n        csq = \"null\";\n      }\n      return append(csq, 0, csq.length());\n    }\n\n    @Override public Appendable append(CharSequence csq, int start, int end) throws IOException {\n      if (csq == null) {\n        csq = \"null\";\n      }\n      // According to doc, toString() must return string representation\n      String s = csq.toString();\n      assertEquals(csq.length(), s.length());\n      stringBuilder.append(s, start, end);\n      return this;\n    }\n  }\n\n  public void testToJsonAppendable() {\n    CustomAppendable appendable = new CustomAppendable();\n    gson.toJson(\"test\", appendable);\n    assertEquals(\"\\\"test\\\"\", appendable.stringBuilder.toString());\n  }\n\n  public void testToJsonAppendableMultipleWrites() {\n    CustomAppendable appendable = new CustomAppendable();\n    gson.toJson(Arrays.asList(\"test\", 123, true, null, \"other\"), appendable);\n    assertEquals(\"[\\\"test\\\",123,true,null,\\\"other\\\"]\", appendable.stringBuilder.toString());\n  }\n\n  public void testToJsonAppendableWithType() {\n    CustomAppendable appendable = new CustomAppendable();\n    gson.toJson(Arrays.asList(\"a\", \"b\"), new TypeToken<List<String>>() {}.getType(), appendable);\n    assertEquals(\"[\\\"a\\\",\\\"b\\\"]\", appendable.stringBuilder.toString());\n  }\n\n  public void testToJsonAppendableJsonElement() {\n    JsonArray array = new JsonArray();\n    array.add(\"test\");\n    array.add(123);\n    CustomAppendable appendable = new CustomAppendable();\n    gson.toJson(array, appendable);\n    assertEquals(\"[\\\"test\\\",123]\", appendable.stringBuilder.toString());\n  }\n\n  public void testToJsonAppendableNullAndEmpty() {\n    CustomAppendable appendable = new CustomAppendable();\n    gson.toJson((Object) null, appendable);\n    gson.toJson(\"\", appendable);\n    assertEquals(\"null\\\"\\\"\", appendable.stringBuilder.toString());\n  }\n\n  public void testToJsonAppendableLongString() {\n    // Longer than the internal buffer of java.io.Writer\n    char[] chars = new char[5000];\n    Arrays.fill(chars, 'x');\n    String longString = new String(chars);\n    CustomAppendable appendable = new CustomAppendable();\n    gson.toJson(Arrays.asList(longString, \"short\"), appendable);\n    assertEquals(\"[\\\"\" + longString + \"\\\",\\\"short\\\"]\", appendable.stringBuilder.toString());\n  }\n\n  public void testTypeMismatchThrowsJsonSyntaxExceptionForStrings() {"
}
~~~

**Result 3**

~~~
Edited gson/src/test/java/com/google/gson/functional/ReadersWritersTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/functional/ReadersWritersTest.java",
 "old": "import com.google.gson.JsonStreamParser;\nimport com.google.gson.JsonSyntaxException;\nimport com.google.gson.common.TestTypes.BagOfPrimitives;\n\nimport com.google.gson.reflect.TypeToken;\nimport java.util.Map;",
 "new": "import com.google.gson.JsonArray;\nimport com.google.gson.JsonStreamParser;\nimport com.google.gson.JsonSyntaxException;\nimport com.google.gson.common.TestTypes.BagOfPrimitives;\n\nimport com.google.gson.reflect.TypeToken;\nimport java.util.Arrays;\nimport java.util.List;\nimport java.util.Map;"
}
~~~

**Result 4**

~~~
Edited gson/src/test/java/com/google/gson/functional/ReadersWritersTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. create

~~~
{
 "path": "gson/src/test/java/com/google/gson/internal/StreamsTest.java",
 "content": "package com.google.gson.internal;\n\nimport static org.junit.Assert.assertEquals;\nimport static org.junit.Assert.assertSame;\nimport static org.junit.Assert.fail;\n\nimport java.io.IOException;\nimport java.io.StringWriter;\nimport java.io.Writer;\nimport java.util.ArrayList;\nimport java.util.Arrays;\nimport java.util.List;\nimport org.junit.Test;\n\npublic class StreamsTest {\n  @Test\n  public void testWriterForAppendable_Writer() {\n    Writer writer = new StringWriter();\n    assertSame(writer, Streams.writerForAppendable(writer));\n  }\n\n  @Test\n  public void testWriterForAppendable() throws IOException {\n    StringBuilder stringBuilder = new StringBuilder();\n    Writer writer = Streams.writerForAppendable(stringBuilder);\n\n    writer.append('a');\n    writer.append('\\u1234');\n    writer.append(\"test\");\n    writer.append(null); // Writer.append writes \"null\"\n    writer.append(\"abcdef\", 2, 4);\n    writer.append(null, 1, 3); // Writer.append writes subsequence of \"null\"\n    writer.append(',');\n\n    writer.write('a');\n    // Should only consider the 16 low-order bits\n    writer.write(0x4321_1234);\n    writer.append(',');\n\n    writer.write(\"chars\".toCharArray());\n    writer.write(\"chars\".toCharArray(), 1, 2);\n    writer.write(\"string\");\n    writer.write(\"string\", 1, 2);\n\n    assertEquals(\"a\\u1234testnullcdul,a\\u1234,charshastringtr\", stringBuilder.toString());\n  }\n\n  @Test\n  public void testWriterForAppendable_NullWrite() throws IOException {\n    StringBuilder stringBuilder = new StringBuilder();\n    Writer writer = Streams.writerForAppendable(stringBuilder);\n    try {\n      writer.write((char[]) null, 1, 2);\n      fail();\n    } catch (NullPointerException expected) {\n    }\n    try {\n      writer.write((String) null, 1, 2);\n      fail();\n    } catch (NullPointerException expected) {\n    }\n    assertEquals(\"\", stringBuilder.toString());\n  }\n\n  /** {@code toString()} must reflect the current content, even if the same array is reused. */\n  @Test\n  public void testWriterForAppendable_CharSequenceToString() throws IOException {\n    final List<String> strings = new ArrayList<>();\n    Writer writer = Streams.writerForAppendable(new Appendable() {\n      @Override public Appendable append(CharSequence csq) {\n        return append(csq, 0, csq.length());\n      }\n\n      @Override public Appendable append(CharSequence csq, int start, int end) {\n        String s = csq.toString();\n        assertEquals(csq.length(), s.length());\n        strings.add(s);\n        return this;\n      }\n\n      @Override public Appendable append(char c) {\n        throw new AssertionError();\n      }\n    });\n\n    char[] chars = \"abc\".toCharArray();\n    writer.write(chars, 1, 1);\n    chars[1] = 'x';\n    writer.write(chars, 0, 3);\n    writer.write(new char[0], 0, 0);\n    assertEquals(Arrays.asList(\"abc\", \"axc\", \"\"), strings);\n  }\n}\n"
}
~~~

**Result 5**

~~~
Created gson/src/test/java/com/google/gson/internal/StreamsTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am -DfailIfNoTests=false -Dtest='StreamsTest,ReadersWritersTest' test 2>&1 | grep -v \"^\\sat\" | head -50",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 22.4s
 [proguard] ProGuard, version 7.2.2
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.122 s <<< FAILURE! - in com.google.gson.internal.StreamsTest
[ERROR] com.google.gson.internal.StreamsTest.testWriterForAppendable_CharSequenceToString  Time elapsed: 0.009 s  <<< FAILURE!
java.lang.AssertionError: expected:<3> but was:<71>

[ERROR] Tests run: 16, Failures: 6, Errors: 0, Skipped: 0, Time elapsed: 0.065 s <<< FAILURE! - in com.google.gson.functional.ReadersWritersTest
[ERROR] com.google.gson.functional.ReadersWritersTest.testToJsonAppendable  Time elapsed: 0.007 s  <<< FAILURE!
java.lang.AssertionError: AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
Caused by: junit.framework.AssertionFailedError: expected:<1024> but was:<71>
	... 24 more

[ERROR] com.google.gson.functional.ReadersWritersTest.testToJsonAppendableNullAndEmpty  Time elapsed: 0.001 s  <<< FAILURE!
java.lang.AssertionError: AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
Caused by: junit.framework.AssertionFailedError: expected:<1024> but was:<71>
	... 24 more

[ERROR] com.google.gson.functional.ReadersWritersTest.testToJsonAppendableJsonElement  Time elapsed: 0 s  <<< FAILURE!
java.lang.AssertionError: AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
Caused by: junit.framework.AssertionFailedError: expected:<1024> but was:<71>
	... 23 more

[ERROR] com.google.gson.functional.ReadersWritersTest.testToJsonAppendableMultipleWrites  Time elapsed: 0.003 s  <<< FAILURE!
java.lang.AssertionError: AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
Caused by: junit.framework.AssertionFailedError: expected:<1024> but was:<71>
	... 24 more

[ERROR] com.google.gson.functional.ReadersWritersTest.testToJsonAppendableLongString  Time elapsed: 0 s  <<< FAILURE!
java.lang.AssertionError: AssertionError (GSON 2.9.1-SNAPSHOT): expected:<5000> but was:<71>
Caused by: junit.framework.AssertionFailedError: expected:<5000> but was:<71>
	... 24 more

[ERROR] com.google.gson.functional.ReadersWritersTest.testToJsonAppendableWithType  Time elapsed: 0.003 s  <<< FAILURE!
java.lang.AssertionError: AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
Caused by: junit.framework.AssertionFailedError: expected:<1024> but was:<71>
	... 23 more

[ERROR] Failures:
[ERROR]   ReadersWritersTest.testToJsonAppendable:156 AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
[ERROR]   ReadersWritersTest.testToJsonAppendableJsonElement:177 AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
[ERROR]   ReadersWritersTest.testToJsonAppendableLongString:194 AssertionError (GSON 2.9.1-SNAPSHOT): expected:<5000> but was:<71>
[ERROR]   ReadersWritersTest.testToJsonAppendableMultipleWrites:162 AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
[ERROR]   ReadersWritersTest.testToJsonAppendableNullAndEmpty:183 AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
[ERROR]   ReadersWritersTest.testToJsonAppendableWithType:168 AssertionError (GSON 2.9.1-SNAPSHOT): expected:<1024> but was:<71>
[ERROR]   StreamsTest.testWriterForAppendable_CharSequenceToString:87 expected:<3> but was:<71>
[ERROR] Tests run: 20, Failures: 7, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.0.0-M7:test (default-test) on project gson: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/gson/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]

~~~

**Assistant**

~~~
These fail for the issue's reason, and the tests for behaviour that must stay the same already pass. Now the fix.
~~~

#### 7. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/Streams.java",
 "old": "        return new String(chars, start, end - start);\n      }\n",
 "new": "        return new String(chars, start, end - start);\n      }\n      // Must return the represented characters to satisfy the CharSequence.toString() contract.\n      // The result must not be cached across writes because the array is mutable and reused.\n      @Override public String toString() {\n        return new String(chars);\n      }\n"
}
~~~

**Result 7**

~~~
Edited gson/src/main/java/com/google/gson/internal/Streams.java (1 replacement(s)).
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed && mvn -o -pl gson -am test 2>&1 | grep -E \"Tests run|ERROR|BUILD|WARN\" | tail -15; git status --short; git diff gson/src/main",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 23.0s
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.functional.UncategorizedTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.functional.EnumWithObfuscatedTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s - in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s - in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.061 s - in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s - in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.046 s - in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.CommentsTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1146, Failures: 0, Errors: 0, Skipped: 1
[INFO] BUILD SUCCESS
 M gson/src/main/java/com/google/gson/internal/Streams.java
 M gson/src/test/java/com/google/gson/functional/ReadersWritersTest.java
?? gson/src/test/java/com/google/gson/internal/StreamsTest.java
diff --git a/gson/src/main/java/com/google/gson/internal/Streams.java b/gson/src/main/java/com/google/gson/internal/Streams.java
index 0bb73aa1..f310fc28 100644
--- a/gson/src/main/java/com/google/gson/internal/Streams.java
+++ b/gson/src/main/java/com/google/gson/internal/Streams.java
@@ -114,6 +114,11 @@ public final class Streams {
       @Override public CharSequence subSequence(int start, int end) {
         return new String(chars, start, end - start);
       }
+      // Must return the represented characters to satisfy the CharSequence.toString() contract.
+      // The result must not be cached across writes because the array is mutable and reused.
+      @Override public String toString() {
+        return new String(chars);
+      }
     }
   }


~~~

**Assistant**

~~~
`Gson.toJson(..., Appendable)` now passes your `Appendable` a `CharSequence` whose `toString()` returns its actual characters. With the issue's example, the output is `"test"` (with the JSON quotes) instead of `com.`. The full `gson` module test suite passes.

**Cause:** when the `Appendable` isn't a `Writer`, Gson wraps it in an adapter in `Streams.java`. The adapter's internal character sequence, `CurrentWrite`, never overrode `toString()`, so callers got the default class name and hash.

**Fix:** I added a `toString()` to `CurrentWrite` that returns the characters it currently holds. It builds a new string on every call, because the underlying array is reused between writes and a cached string could be out of date. An `Appendable` that calls `toString()` therefore copies the whole buffer, usually 1,024 characters, on each write. Those that don't call it are unaffected.

**Tests:**
- **`ReadersWritersTest`:** I added the issue's example, plus lists, an explicit type, `JsonElement`, null and empty values, and strings longer than the writer's buffer. All of these failed before the fix.
- **`StreamsTest` (new):** one test checks `toString()` when the same array is reused, and it also failed before the fix. The others cover adapter behaviour that should stay the same, and they passed both before and after.
~~~

Session completed.
