# google__gson-2345

Local evaluation result: unresolved.

Submitted patch SHA-256: `39f68f335e1e1463368b7af744f12fccc943845b9f91580c1271a21367ad4d5d`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat gson/src/main/java/com/google/gson/FormattingStyle.java; grep -rln "FormattingStyle\|setIndent\|setPrettyPrinting" --include=* . | grep -v "/target/\|\.git/"; cat gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java
~~~

**Result 1**

~~~
exit code 0, 0.8s
d3e17587 Bump guava from 31.1-jre to 32.0.0-jre (#2399)
a8a928ee Bump guava-testlib from 31.1-jre to 32.0.0-jre (#2400)
43396e45 Add ProGuard / R8 integration tests & add default ProGuard rules (#2397)
4c65a828 Remove accidental invisible characters from Troubleshooting Guide (#2395)
ed8ca46a Bump maven-source-plugin from 3.2.1 to 3.3.0 (#2392)
/*
 * Copyright (C) 2022 Google Inc.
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

import com.google.gson.stream.JsonWriter;
import java.util.Objects;

/**
 * A class used to control what the serialization output looks like.
 *
 * <p>It currently defines the kind of newline to use, and the indent, but
 * might add more in the future.</p>
 *
 * @see GsonBuilder#setPrettyPrinting(FormattingStyle)
 * @see JsonWriter#setFormattingStyle(FormattingStyle)
 * @see <a href="https://en.wikipedia.org/wiki/Newline">Wikipedia Newline article</a>
 *
 * @since $next-version$
 */
public class FormattingStyle {
  private final String newline;
  private final String indent;

  /**
   * The default pretty printing formatting style using {@code "\n"} as
   * newline and two spaces as indent.
   */
  public static final FormattingStyle DEFAULT =
      new FormattingStyle("\n", "  ");

  private FormattingStyle(String newline, String indent) {
    Objects.requireNonNull(newline, "newline == null");
    Objects.requireNonNull(indent, "indent == null");
    if (!newline.matches("[\r\n]*")) {
      throw new IllegalArgumentException(
          "Only combinations of \\n and \\r are allowed in newline.");
    }
    if (!indent.matches("[ \t]*")) {
      throw new IllegalArgumentException(
          "Only combinations of spaces and tabs are allowed in indent.");
    }
    this.newline = newline;
    this.indent = indent;
  }

  /**
   * Creates a {@link FormattingStyle} with the specified newline setting.
   *
   * <p>It can be used to accommodate certain OS convention, for example
   * hardcode {@code "\n"} for Linux and macOS, {@code "\r\n"} for Windows, or
   * call {@link java.lang.System#lineSeparator()} to match the current OS.</p>
   *
   * <p>Only combinations of {@code \n} and {@code \r} are allowed.</p>
   *
   * @param newline the string value that will be used as newline.
   * @return a newly created {@link FormattingStyle}
   */
  public FormattingStyle withNewline(String newline) {
    return new FormattingStyle(newline, this.indent);
  }

  /**
   * Creates a {@link FormattingStyle} with the specified indent string.
   *
   * <p>Only combinations of spaces and tabs allowed in indent.</p>
   *
   * @param indent the string value that will be used as indent.
   * @return a newly created {@link FormattingStyle}
   */
  public FormattingStyle withIndent(String indent) {
    return new FormattingStyle(this.newline, indent);
  }

  /**
   * The string value that will be used as a newline.
   *
   * @return the newline value.
   */
  public String getNewline() {
    return this.newline;
  }

  /**
   * The string value that will be used as indent.
   *
   * @return the indent value.
   */
  public String getIndent() {
    return this.indent;
  }
}
./metrics/src/main/java/com/google/gson/metrics/SerializationBenchmark.java
./gson/src/main/java/com/google/gson/Gson.java
./gson/src/main/java/com/google/gson/stream/JsonWriter.java
./gson/src/main/java/com/google/gson/FormattingStyle.java
./gson/src/main/java/com/google/gson/GsonBuilder.java
./gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java
./gson/src/test/java/com/google/gson/MixedStreamTest.java
./gson/src/test/java/com/google/gson/GsonTest.java
./gson/src/test/java/com/google/gson/stream/JsonWriterTest.java
./gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java
./gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java
./gson/src/test/java/com/google/gson/functional/MapTest.java
./gson/src/test/java/com/google/gson/functional/TypeHierarchyAdapterTest.java
./shrinker-test/src/main/java/com/example/Main.java
./UserGuide.md
/*
 * Copyright (C) 2022 Google Inc.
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

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.gson.FormattingStyle;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.JUnit4;

/**
 * Functional tests for formatting styles.
 *
 * @author Mihai Nita
 */
@RunWith(JUnit4.class)
public class FormattingStyleTest {

  private static final String[] INPUT = {"v1", "v2"};
  private static final String EXPECTED = "[<EOL><INDENT>\"v1\",<EOL><INDENT>\"v2\"<EOL>]";
  private static final String EXPECTED_OS = buildExpected(System.lineSeparator(), "  ");
  private static final String EXPECTED_CR = buildExpected("\r", "  ");
  private static final String EXPECTED_LF = buildExpected("\n", "  ");
  private static final String EXPECTED_CRLF = buildExpected("\r\n", "  ");

  // Various valid strings that can be used for newline and indent
  private static final String[] TEST_NEWLINES = {
    "", "\r", "\n", "\r\n", "\n\r\r\n", System.lineSeparator()
  };
  private static final String[] TEST_INDENTS = {
    "", "  ", "    ", "        ", "\t", " \t \t"
  };

  @Test
  public void testDefault() {
    Gson gson = new GsonBuilder().setPrettyPrinting().create();
    String json = gson.toJson(INPUT);
    // Make sure the default uses LF, like before.
    assertThat(json).isEqualTo(EXPECTED_LF);
  }

  @Test
  public void testNewlineCrLf() {
    FormattingStyle style = FormattingStyle.DEFAULT.withNewline("\r\n");
    Gson gson = new GsonBuilder().setPrettyPrinting(style).create();
    String json = gson.toJson(INPUT);
    assertThat(json).isEqualTo(EXPECTED_CRLF);
  }

  @Test
  public void testNewlineLf() {
    FormattingStyle style = FormattingStyle.DEFAULT.withNewline("\n");
    Gson gson = new GsonBuilder().setPrettyPrinting(style).create();
    String json = gson.toJson(INPUT);
    assertThat(json).isEqualTo(EXPECTED_LF);
  }

  @Test
  public void testNewlineCr() {
    FormattingStyle style = FormattingStyle.DEFAULT.withNewline("\r");
    Gson gson = new GsonBuilder().setPrettyPrinting(style).create();
    String json = gson.toJson(INPUT);
    assertThat(json).isEqualTo(EXPECTED_CR);
  }

  @Test
  public void testNewlineOs() {
    FormattingStyle style = FormattingStyle.DEFAULT.withNewline(System.lineSeparator());
    Gson gson = new GsonBuilder().setPrettyPrinting(style).create();
    String json = gson.toJson(INPUT);
    assertThat(json).isEqualTo(EXPECTED_OS);
  }

  @Test
  public void testVariousCombinationsToString() {
    for (String indent : TEST_INDENTS) {
      for (String newline : TEST_NEWLINES) {
        FormattingStyle style = FormattingStyle.DEFAULT.withNewline(newline).withIndent(indent);
        Gson gson = new GsonBuilder().setPrettyPrinting(style).create();
        String json = gson.toJson(INPUT);
        assertThat(json).isEqualTo(buildExpected(newline, indent));
      }
    }
  }

  @Test
  public void testVariousCombinationsParse() {
    // Mixing various indent and newline styles in the same string, to be parsed.
    String jsonStringMix = "[\r\t'v1',\r\n        'v2'\n]";

    String[] actualParsed;
    // Test all that all combinations of newline can be parsed and generate the same INPUT.
    for (String indent : TEST_INDENTS) {
      for (String newline : TEST_NEWLINES) {
        FormattingStyle style = FormattingStyle.DEFAULT.withNewline(newline).withIndent(indent);
        Gson gson = new GsonBuilder().setPrettyPrinting(style).create();

        String toParse = buildExpected(newline, indent);
        actualParsed = gson.fromJson(toParse, INPUT.getClass());
        assertThat(actualParsed).isEqualTo(INPUT);

        // Parse the mixed string with the gson parsers configured with various newline / indents.
        actualParsed = gson.fromJson(jsonStringMix, INPUT.getClass());
        assertThat(actualParsed).isEqualTo(INPUT);
      }
    }
  }

  @Test
  public void testStyleValidations() {
    try {
      // TBD if we want to accept \u2028 and \u2029. For now we don't because JSON specification
      // does not consider them to be newlines
      FormattingStyle.DEFAULT.withNewline("\u2028");
      fail("Gson should not accept anything but \\r and \\n for newline");
    } catch (IllegalArgumentException expected) {
      assertThat(expected).hasMessageThat()
          .isEqualTo("Only combinations of \\n and \\r are allowed in newline.");
    }

    try {
      FormattingStyle.DEFAULT.withNewline("NL");
      fail("Gson should not accept anything but \\r and \\n for newline");
    } catch (IllegalArgumentException expected) {
      assertThat(expected).hasMessageThat()
          .isEqualTo("Only combinations of \\n and \\r are allowed in newline.");
    }

    try {
      FormattingStyle.DEFAULT.withIndent("\f");
      fail("Gson should not accept anything but space and tab for indent");
    } catch (IllegalArgumentException expected) {
      assertThat(expected).hasMessageThat()
          .isEqualTo("Only combinations of spaces and tabs are allowed in indent.");
    }
  }

  private static String buildExpected(String newline, String indent) {
    return EXPECTED.replace("<EOL>", newline).replace("<INDENT>", indent);
  }
}

~~~

#### 2. bash

~~~
cd /testbed; cat gson/src/main/java/com/google/gson/stream/JsonWriter.java; grep -n -i "FormattingStyle\|setIndent\|PrettyPrint" -r gson/src/main/java gson/src/test/java *.md | grep -v "^gson/src/main/java/com/google/gson/stream/JsonWriter.java\|FormattingStyleTest"
~~~

**Result 2**

~~~
exit code 0, 0.2s
/*
 * Copyright (C) 2010 Google Inc.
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

package com.google.gson.stream;

import static com.google.gson.stream.JsonScope.DANGLING_NAME;
import static com.google.gson.stream.JsonScope.EMPTY_ARRAY;
import static com.google.gson.stream.JsonScope.EMPTY_DOCUMENT;
import static com.google.gson.stream.JsonScope.EMPTY_OBJECT;
import static com.google.gson.stream.JsonScope.NONEMPTY_ARRAY;
import static com.google.gson.stream.JsonScope.NONEMPTY_DOCUMENT;
import static com.google.gson.stream.JsonScope.NONEMPTY_OBJECT;

import com.google.errorprone.annotations.CanIgnoreReturnValue;
import java.io.Closeable;
import java.io.Flushable;
import java.io.IOException;
import java.io.Writer;
import java.math.BigDecimal;
import java.math.BigInteger;
import java.util.Arrays;
import java.util.Objects;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicLong;
import java.util.regex.Pattern;

import com.google.gson.FormattingStyle;

/**
 * Writes a JSON (<a href="http://www.ietf.org/rfc/rfc7159.txt">RFC 7159</a>)
 * encoded value to a stream, one token at a time. The stream includes both
 * literal values (strings, numbers, booleans and nulls) as well as the begin
 * and end delimiters of objects and arrays.
 *
 * <h2>Encoding JSON</h2>
 * To encode your data as JSON, create a new {@code JsonWriter}. Call methods
 * on the writer as you walk the structure's contents, nesting arrays and objects
 * as necessary:
 * <ul>
 *   <li>To write <strong>arrays</strong>, first call {@link #beginArray()}.
 *       Write each of the array's elements with the appropriate {@link #value}
 *       methods or by nesting other arrays and objects. Finally close the array
 *       using {@link #endArray()}.
 *   <li>To write <strong>objects</strong>, first call {@link #beginObject()}.
 *       Write each of the object's properties by alternating calls to
 *       {@link #name} with the property's value. Write property values with the
 *       appropriate {@link #value} method or by nesting other objects or arrays.
 *       Finally close the object using {@link #endObject()}.
 * </ul>
 *
 * <h2>Example</h2>
 * Suppose we'd like to encode a stream of messages such as the following: <pre> {@code
 * [
 *   {
 *     "id": 912345678901,
 *     "text": "How do I stream JSON in Java?",
 *     "geo": null,
 *     "user": {
 *       "name": "json_newb",
 *       "followers_count": 41
 *      }
 *   },
 *   {
 *     "id": 912345678902,
 *     "text": "@json_newb just use JsonWriter!",
 *     "geo": [50.454722, -104.606667],
 *     "user": {
 *       "name": "jesse",
 *       "followers_count": 2
 *     }
 *   }
 * ]}</pre>
 * This code encodes the above structure: <pre>   {@code
 *   public void writeJsonStream(OutputStream out, List<Message> messages) throws IOException {
 *     JsonWriter writer = new JsonWriter(new OutputStreamWriter(out, "UTF-8"));
 *     writer.setIndent("    ");
 *     writeMessagesArray(writer, messages);
 *     writer.close();
 *   }
 *
 *   public void writeMessagesArray(JsonWriter writer, List<Message> messages) throws IOException {
 *     writer.beginArray();
 *     for (Message message : messages) {
 *       writeMessage(writer, message);
 *     }
 *     writer.endArray();
 *   }
 *
 *   public void writeMessage(JsonWriter writer, Message message) throws IOException {
 *     writer.beginObject();
 *     writer.name("id").value(message.getId());
 *     writer.name("text").value(message.getText());
 *     if (message.getGeo() != null) {
 *       writer.name("geo");
 *       writeDoublesArray(writer, message.getGeo());
 *     } else {
 *       writer.name("geo").nullValue();
 *     }
 *     writer.name("user");
 *     writeUser(writer, message.getUser());
 *     writer.endObject();
 *   }
 *
 *   public void writeUser(JsonWriter writer, User user) throws IOException {
 *     writer.beginObject();
 *     writer.name("name").value(user.getName());
 *     writer.name("followers_count").value(user.getFollowersCount());
 *     writer.endObject();
 *   }
 *
 *   public void writeDoublesArray(JsonWriter writer, List<Double> doubles) throws IOException {
 *     writer.beginArray();
 *     for (Double value : doubles) {
 *       writer.value(value);
 *     }
 *     writer.endArray();
 *   }}</pre>
 *
 * <p>Each {@code JsonWriter} may be used to write a single JSON stream.
 * Instances of this class are not thread safe. Calls that would result in a
 * malformed JSON string will fail with an {@link IllegalStateException}.
 *
 * @author Jesse Wilson
 * @since 1.6
 */
public class JsonWriter implements Closeable, Flushable {

  // Syntax as defined by https://datatracker.ietf.org/doc/html/rfc8259#section-6
  private static final Pattern VALID_JSON_NUMBER_PATTERN = Pattern.compile("-?(?:0|[1-9][0-9]*)(?:\\.[0-9]+)?(?:[eE][-+]?[0-9]+)?");

  /*
   * From RFC 7159, "All Unicode characters may be placed within the
   * quotation marks except for the characters that must be escaped:
   * quotation mark, reverse solidus, and the control characters
   * (U+0000 through U+001F)."
   *
   * We also escape '\u2028' and '\u2029', which JavaScript interprets as
   * newline characters. This prevents eval() from failing with a syntax
   * error. http://code.google.com/p/google-gson/issues/detail?id=341
   */
  private static final String[] REPLACEMENT_CHARS;
  private static final String[] HTML_SAFE_REPLACEMENT_CHARS;
  static {
    REPLACEMENT_CHARS = new
...[14004 characters omitted]...
*/
  @Override public void flush() throws IOException {
    if (stackSize == 0) {
      throw new IllegalStateException("JsonWriter is closed.");
    }
    out.flush();
  }

  /**
   * Flushes and closes this writer and the underlying {@link Writer}.
   *
   * @throws IOException if the JSON document is incomplete.
   */
  @Override public void close() throws IOException {
    out.close();

    int size = stackSize;
    if (size > 1 || (size == 1 && stack[size - 1] != NONEMPTY_DOCUMENT)) {
      throw new IOException("Incomplete document");
    }
    stackSize = 0;
  }

  private void string(String value) throws IOException {
    String[] replacements = htmlSafe ? HTML_SAFE_REPLACEMENT_CHARS : REPLACEMENT_CHARS;
    out.write('\"');
    int last = 0;
    int length = value.length();
    for (int i = 0; i < length; i++) {
      char c = value.charAt(i);
      String replacement;
      if (c < 128) {
        replacement = replacements[c];
        if (replacement == null) {
          continue;
        }
      } else if (c == '\u2028') {
        replacement = "\\u2028";
      } else if (c == '\u2029') {
        replacement = "\\u2029";
      } else {
        continue;
      }
      if (last < i) {
        out.write(value, last, i - last);
      }
      out.write(replacement);
      last = i + 1;
    }
    if (last < length) {
      out.write(value, last, length - last);
    }
    out.write('\"');
  }

  private void newline() throws IOException {
    if (formattingStyle == null) {
      return;
    }

    out.write(formattingStyle.getNewline());
    for (int i = 1, size = stackSize; i < size; i++) {
      out.write(formattingStyle.getIndent());
    }
  }

  /**
   * Inserts any necessary separators and whitespace before a name. Also
   * adjusts the stack to expect the name's value.
   */
  private void beforeName() throws IOException {
    int context = peek();
    if (context == NONEMPTY_OBJECT) { // first in object
      out.write(',');
    } else if (context != EMPTY_OBJECT) { // not in an object!
      throw new IllegalStateException("Nesting problem.");
    }
    newline();
    replaceTop(DANGLING_NAME);
  }

  /**
   * Inserts any necessary separators and whitespace before a literal value,
   * inline array, or inline object. Also adjusts the stack to expect either a
   * closing bracket or another element.
   */
  @SuppressWarnings("fallthrough")
  private void beforeValue() throws IOException {
    switch (peek()) {
    case NONEMPTY_DOCUMENT:
      if (!lenient) {
        throw new IllegalStateException(
            "JSON must have only one top-level value.");
      }
      // fall-through
    case EMPTY_DOCUMENT: // first in document
      replaceTop(NONEMPTY_DOCUMENT);
      break;

    case EMPTY_ARRAY: // first in array
      replaceTop(NONEMPTY_ARRAY);
      newline();
      break;

    case NONEMPTY_ARRAY: // another in array
      out.append(',');
      newline();
      break;

    case DANGLING_NAME: // value for name
      out.append(separator);
      replaceTop(NONEMPTY_OBJECT);
      break;

    default:
      throw new IllegalStateException("Nesting problem.");
    }
  }
}
gson/src/main/java/com/google/gson/Gson.java:144:  static final FormattingStyle DEFAULT_FORMATTING_STYLE = null;
gson/src/main/java/com/google/gson/Gson.java:186:  final FormattingStyle formattingStyle;
gson/src/main/java/com/google/gson/Gson.java:206:   *   {@link GsonBuilder#setPrettyPrinting()}.</li>
gson/src/main/java/com/google/gson/Gson.java:208:   *   use can be configured with {@link GsonBuilder#setPrettyPrinting(FormattingStyle)}.</li>
gson/src/main/java/com/google/gson/Gson.java:251:      FormattingStyle formattingStyle, boolean lenient, boolean serializeSpecialFloatingPointValues,
gson/src/main/java/com/google/gson/Gson.java:267:    this.formattingStyle = formattingStyle;
gson/src/main/java/com/google/gson/Gson.java:896:   *   <li>{@link GsonBuilder#setPrettyPrinting()}</li>
gson/src/main/java/com/google/gson/Gson.java:897:   *   <li>{@link GsonBuilder#setPrettyPrinting(FormattingStyle)}</li>
gson/src/main/java/com/google/gson/Gson.java:905:    jsonWriter.setFormattingStyle(formattingStyle);
gson/src/main/java/com/google/gson/FormattingStyle.java:28: * @see GsonBuilder#setPrettyPrinting(FormattingStyle)
gson/src/main/java/com/google/gson/FormattingStyle.java:29: * @see JsonWriter#setFormattingStyle(FormattingStyle)
gson/src/main/java/com/google/gson/FormattingStyle.java:34:public class FormattingStyle {
gson/src/main/java/com/google/gson/FormattingStyle.java:42:  public static final FormattingStyle DEFAULT =
gson/src/main/java/com/google/gson/FormattingStyle.java:43:      new FormattingStyle("\n", "  ");
gson/src/main/java/com/google/gson/FormattingStyle.java:45:  private FormattingStyle(String newline, String indent) {
gson/src/main/java/com/google/gson/FormattingStyle.java:61:   * Creates a {@link FormattingStyle} with the specified newline setting.
gson/src/main/java/com/google/gson/FormattingStyle.java:70:   * @return a newly created {@link FormattingStyle}
gson/src/main/java/com/google/gson/FormattingStyle.java:72:  public FormattingStyle withNewline(String newline) {
gson/src/main/java/com/google/gson/FormattingStyle.java:73:    return new FormattingStyle(newline, this.indent);
gson/src/main/java/com/google/gson/FormattingStyle.java:77:   * Creates a {@link FormattingStyle} with the specified indent string.
gson/src/main/java/com/google/gson/FormattingStyle.java:82:   * @return a newly created {@link FormattingStyle}
gson/src/main/java/com/google/gson/FormattingStyle.java:84:  public FormattingStyle withIndent(String indent) {
gson/src/main/java/com/google/gson/FormattingStyle.java:85:    return new FormattingStyle(this.newline, indent);
gson/src/main/java/com/google/gson/GsonBuilder.java:70: *     .setPrettyPrinting()
gson/src/main/java/com/google/gson/GsonBuilder.java:102:  private FormattingStyle formattingStyle = DEFAULT_FORMATTING_STYLE;
gson/src/main/java/com/google/gson/GsonBuilder.java:133:    this.formattingStyle = gson.formattingStyle;
gson/src/main/java/com/google/gson/GsonBuilder.java:500:   * <p>This is a convenience method which simply calls {@link #setPrettyPrinting(FormattingStyle)}
gson/src/main/java/com/google/gson/GsonBuilder.java:501:   * with {@link FormattingStyle#DEFAULT}.
gson/src/main/java/com/google/gson/GsonBuilder.java:506:  public GsonBuilder setPrettyPrinting() {
gson/src/main/java/com/google/gson/GsonBuilder.java:507:    return setPrettyPrinting(FormattingStyle.DEFAULT);
gson/src/main/java/com/google/gson/GsonBuilder.java:516:   * @param formattingStyle the formatting style to use.
gson/src/main/java/com/google/gson/GsonBuilder.java:521:  public GsonBuilder setPrettyPrinting(FormattingStyle formattingStyle) {
gson/src/main/java/com/google/gson/GsonBuilder.java:522:    this.formattingStyle = formattingStyle;
gson/src/main/java/com/google/gson/GsonBuilder.java:810:        generateNonExecutableJson, escapeHtmlChars, formattingStyle, lenient,
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:283:        "setIndent(java.lang.String)",
gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java:285:        "setFormattingStyle(com.google.gson.FormattingStyle)", "getFormattingStyle()",
gson/src/test/java/com/google/gson/MixedStreamTest.java:60:    jsonWriter.setIndent("  ");
gson/src/test/java/com/google/gson/GsonTest.java:66:        FormattingStyle.DEFAULT, true, false, true,
gson/src/test/java/com/google/gson/GsonTest.java:83:        FormattingStyle.DEFAULT, true, false, true,
gson/src/test/java/com/google/gson/GsonTest.java:303:      .setPrettyPrinting()
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:22:import com.google.gson.FormattingStyle;
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:667:  public void testPrettyPrintObject() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:670:    jsonWriter.setIndent("   ");
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:705:  public void testPrettyPrintArray() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:708:    jsonWriter.setIndent("   ");
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:850:  public void testSetGetFormattingStyle() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:855:    jsonWriter.setFormattingStyle(FormattingStyle.DEFAULT.withIndent(" \t ").withNewline(lineSeparator));
gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:872:    assertThat(jsonWriter.getFormattingStyle().getNewline()).isEqualTo(lineSeparator);
gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java:41:public class PrettyPrintingTest {
gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java:49:    gson = new GsonBuilder().setPrettyPrinting().create();
gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java:53:  public void testPrettyPrintList() {
gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java:65:  public void testPrettyPrintArrayOfObjects() {
gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java:72:  public void testPrettyPrintArrayOfPrimitives() {
gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java:79:  public void testPrettyPrintArrayOfPrimitiveArrays() {
gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java:88:  public void testPrettyPrintListOfPrimitiveArrays() {
gson/src/test/java/com/google/gson/functional/MapTest.java:480:    assertThat(new GsonBuilder().setPrettyPrinting().serializeNulls().create().toJson(map))
gson/src/test/java/com/google/gson/functional/MapTest.java:486:    assertThat(new GsonBuilder().setPrettyPrinting().create().toJson(map))
gson/src/test/java/com/google/gson/functional/TypeHierarchyAdapterTest.java:63:        .setPrettyPrinting()
UserGuide.md:525:Gson gson = new GsonBuilder().setPrettyPrinting().create();

~~~

#### 3. bash

~~~
cd /testbed; F=gson/src/main/java/com/google/gson/stream/JsonWriter.java; grep -n "separator\|formattingStyle\|FormattingStyle" $F; sed -n 175,310p $F; sed -n 395,440p $F; grep -rn "separator" gson/src/main/java --include=*.java | grep -v JsonWriter.java
~~~

**Result 3**

~~~
exit code 0, 0.3s
40:import com.google.gson.FormattingStyle;
188:  private FormattingStyle formattingStyle;
191:   * The name/value separator; either ":" or ": ".
193:  private String separator = ":";
222:      setFormattingStyle(null);
224:      setFormattingStyle(FormattingStyle.DEFAULT.withIndent(indent));
238:   * @param formattingStyle the style used for pretty printing, no pretty printing if {@code null}.
241:  public final void setFormattingStyle(FormattingStyle formattingStyle) {
242:    this.formattingStyle = formattingStyle;
243:    if (formattingStyle == null) {
244:      this.separator = ":";
246:      this.separator = ": ";
253:   * @return the {@code FormattingStyle} that will be used.
256:  public final FormattingStyle getFormattingStyle() {
257:    return formattingStyle;
696:    if (formattingStyle == null) {
700:    out.write(formattingStyle.getNewline());
702:      out.write(formattingStyle.getIndent());
707:   * Inserts any necessary separators and whitespace before a name. Also
722:   * Inserts any necessary separators and whitespace before a literal value,
750:      out.append(separator);

  /** The JSON output destination */
  private final Writer out;

  private int[] stack = new int[32];
  private int stackSize = 0;
  {
    push(EMPTY_DOCUMENT);
  }

  /**
   * The settings used for pretty printing, or null for no pretty printing.
   */
  private FormattingStyle formattingStyle;

  /**
   * The name/value separator; either ":" or ": ".
   */
  private String separator = ":";

  private boolean lenient;

  private boolean htmlSafe;

  private String deferredName;

  private boolean serializeNulls = true;

  /**
   * Creates a new instance that writes a JSON-encoded stream to {@code out}.
   * For best performance, ensure {@link Writer} is buffered; wrapping in
   * {@link java.io.BufferedWriter BufferedWriter} if necessary.
   */
  public JsonWriter(Writer out) {
    this.out = Objects.requireNonNull(out, "out == null");
  }

  /**
   * Sets the indentation string to be repeated for each level of indentation
   * in the encoded document. If {@code indent.isEmpty()} the encoded document
   * will be compact. Otherwise the encoded document will be more
   * human-readable.
   *
   * @param indent a string containing only whitespace.
   */
  public final void setIndent(String indent) {
    if (indent.isEmpty()) {
      setFormattingStyle(null);
    } else {
      setFormattingStyle(FormattingStyle.DEFAULT.withIndent(indent));
    }
  }

  /**
   * Sets the pretty printing style to be used in the encoded document.
   * No pretty printing is done if the given style is {@code null}.
   *
   * <p>Sets the various attributes to be used in the encoded document.
   * For example the indentation string to be repeated for each level of indentation.
   * Or the newline style, to accommodate various OS styles.</p>
   *
   * <p>Has no effect if the serialized format is a single line.</p>
   *
   * @param formattingStyle the style used for pretty printing, no pretty printing if {@code null}.
   * @since $next-version$
   */
  public final void setFormattingStyle(FormattingStyle formattingStyle) {
    this.formattingStyle = formattingStyle;
    if (formattingStyle == null) {
      this.separator = ":";
    } else {
      this.separator = ": ";
    }
  }

  /**
   * Returns the pretty printing style used by this writer.
   *
   * @return the {@code FormattingStyle} that will be used.
   * @since $next-version$
   */
  public final FormattingStyle getFormattingStyle() {
    return formattingStyle;
  }

  /**
   * Configure this writer to relax its syntax rules. By default, this writer
   * only emits well-formed JSON as specified by <a
   * href="http://www.ietf.org/rfc/rfc7159.txt">RFC 7159</a>. Setting the writer
   * to lenient permits the following:
   * <ul>
   *   <li>Numbers may be {@link Double#isNaN() NaNs} or {@link
   *       Double#isInfinite() infinities}.
   * </ul>
   */
  public final void setLenient(boolean lenient) {
    this.lenient = lenient;
  }

  /**
   * Returns true if this writer has relaxed syntax rules.
   */
  public boolean isLenient() {
    return lenient;
  }

  /**
   * Configure this writer to emit JSON that's safe for direct inclusion in HTML
   * and XML documents. This escapes the HTML characters {@code <}, {@code >},
   * {@code &} and {@code =} before writing them to the stream. Without this
   * setting, your XML/HTML encoder should replace these characters with the
   * corresponding escape sequences.
   */
  public final void setHtmlSafe(boolean htmlSafe) {
    this.htmlSafe = htmlSafe;
  }

  /**
   * Returns true if this writer writes JSON that's safe for inclusion in HTML
   * and XML documents.
   */
  public final boolean isHtmlSafe() {
    return htmlSafe;
  }

  /**
   * Sets whether object members are serialized when their value is null.
   * This has no impact on array elements. The default is true.
   */
  public final void setSerializeNulls(boolean serializeNulls) {
    this.serializeNulls = serializeNulls;
  }

  /**
   * Returns true if object members are serialized when their value is null.
   * This has no impact on array elements. The default is true.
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
  @CanIgnoreReturnValue
  public JsonWriter name(String name) throws IOException {
    Objects.requireNonNull(name, "name == null");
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
gson/src/main/java/com/google/gson/FieldNamingPolicy.java:166:   * separate words that are separated by the provided {@code separator}.
gson/src/main/java/com/google/gson/FieldNamingPolicy.java:168:  static String separateCamelCase(String name, char separator) {
gson/src/main/java/com/google/gson/FieldNamingPolicy.java:173:        translation.append(separator);
gson/src/main/java/com/google/gson/stream/JsonScope.java:28:     * An array with no elements requires no separators or newlines before
gson/src/main/java/com/google/gson/stream/JsonScope.java:40:     * An object with no name/value pairs requires no separators or newlines
gson/src/main/java/com/google/gson/stream/JsonReader.java:315:   *   <li>Unnecessary array separators. These are interpreted as if null

~~~

#### 4. bash

~~~
cd /testbed; sed -n 660,900p gson/src/test/java/com/google/gson/stream/JsonWriterTest.java; sed -n 40,140p gson/src/test/java/com/google/gson/functional/PrettyPrintingTest.java; sed -n 885,915p gson/src/main/java/com/google/gson/Gson.java; sed -n 492,530p gson/src/main/java/com/google/gson/GsonBuilder.java; sed -n 505,550p UserGuide.md; sed -n 195,215p gson/src/main/java/com/google/gson/Gson.java; git log --stat -3 -- gson/src/main/java/com/google/gson/FormattingStyle.java
~~~

**Result 4**

~~~
exit code 0, 0.7s
    jsonWriter.name("a").value(false);
    jsonWriter.endObject();
    // JsonWriter doesn't attempt to detect duplicate names
    assertThat(stringWriter.toString()).isEqualTo("{\"a\":true,\"a\":false}");
  }

  @Test
  public void testPrettyPrintObject() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.setIndent("   ");

    jsonWriter.beginObject();
    jsonWriter.name("a").value(true);
    jsonWriter.name("b").value(false);
    jsonWriter.name("c").value(5.0);
    jsonWriter.name("e").nullValue();
    jsonWriter.name("f").beginArray();
    jsonWriter.value(6.0);
    jsonWriter.value(7.0);
    jsonWriter.endArray();
    jsonWriter.name("g").beginObject();
    jsonWriter.name("h").value(8.0);
    jsonWriter.name("i").value(9.0);
    jsonWriter.endObject();
    jsonWriter.endObject();

    String expected = "{\n"
        + "   \"a\": true,\n"
        + "   \"b\": false,\n"
        + "   \"c\": 5.0,\n"
        + "   \"e\": null,\n"
        + "   \"f\": [\n"
        + "      6.0,\n"
        + "      7.0\n"
        + "   ],\n"
        + "   \"g\": {\n"
        + "      \"h\": 8.0,\n"
        + "      \"i\": 9.0\n"
        + "   }\n"
        + "}";
    assertThat(stringWriter.toString()).isEqualTo(expected);
  }

  @Test
  public void testPrettyPrintArray() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.setIndent("   ");

    jsonWriter.beginArray();
    jsonWriter.value(true);
    jsonWriter.value(false);
    jsonWriter.value(5.0);
    jsonWriter.nullValue();
    jsonWriter.beginObject();
    jsonWriter.name("a").value(6.0);
    jsonWriter.name("b").value(7.0);
    jsonWriter.endObject();
    jsonWriter.beginArray();
    jsonWriter.value(8.0);
    jsonWriter.value(9.0);
    jsonWriter.endArray();
    jsonWriter.endArray();

    String expected = "[\n"
        + "   true,\n"
        + "   false,\n"
        + "   5.0,\n"
        + "   null,\n"
        + "   {\n"
        + "      \"a\": 6.0,\n"
        + "      \"b\": 7.0\n"
        + "   },\n"
        + "   [\n"
        + "      8.0,\n"
        + "      9.0\n"
        + "   ]\n"
        + "]";
    assertThat(stringWriter.toString()).isEqualTo(expected);
  }

  @Test
  public void testLenientWriterPermitsMultipleTopLevelValues() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.setLenient(true);
    writer.beginArray();
    writer.endArray();
    writer.beginArray();
    writer.endArray();
    writer.close();
    assertThat(stringWriter.toString()).isEqualTo("[][]");
  }

  @Test
  public void testStrictWriterDoesNotPermitMultipleTopLevelValues() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.beginArray();
    writer.endArray();
    try {
      writer.beginArray();
      fail();
    } catch (IllegalStateException expected) {
    }
  }

  @Test
  public void testClosedWriterThrowsOnStructure() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.beginArray();
    writer.endArray();
    writer.close();
    try {
      writer.beginArray();
      fail();
    } catch (IllegalStateException expected) {
    }
    try {
      writer.endArray();
      fail();
    } catch (IllegalStateException expected) {
    }
    try {
      writer.beginObject();
      fail();
    } catch (IllegalStateException expected) {
    }
    try {
      writer.endObject();
      fail();
    } catch (IllegalStateException expected) {
    }
  }

  @Test
  public void testClosedWriterThrowsOnName() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.beginArray();
    writer.endArray();
    writer.close();
    try {
      writer.name("a");
      fail();
    } catch (IllegalStateException expected) {
    }
  }

  @Test
  public void testClosedWriterThrowsOnValue() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.beginArray();
    writer.endArray();
    writer.close();
    try {
      writer.value("a");
      fail();
    } catch (IllegalStateException expected) {
    }
  }

  @Test
  public void testClosedWriterThrowsOnFlush() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.beginArray();
    writer.endArray();
    writer.close();
    try {
      writer.flush();
      fail();
    } catch (IllegalStateException expected) {
    }
  }

  @Test
  public void testWriterCloseIsIdempotent() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.beginArray();
    writer.endArray();
    writer.close();
    writer.close();
  }

  @Test
  public void testSetGetFormattingStyle() throws IOException {
    String lineSeparator = "\r\n";

    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.setFormattingStyle(FormattingStyle.DEFAULT.withIndent(" \t ").withNewline(lineSeparator));

    jsonWriter.beginArray();
    jsonWriter.value(true);
    jsonWriter.value("text");
    jsonWriter.value(5.0);
    jsonWriter.nullValue();
    jsonWriter.endArray();

    String expected = "[\r\n"
        + " \t true,\r\n"
        + " \t \"text\",\r\n"
        + " \t 5.0,\r\n"
        + " \t null\r\n"
        + "]";
    assertThat(stringWriter.toString()).isEqualTo(expected);

    assertThat(jsonWriter.getFormattingStyle().getNewline()).isEqualTo(lineSeparator);
  }
}
 */
public class PrettyPrintingTest {

  private static final boolean DEBUG = false;


...[1874 characters omitted]...
on.toJson(map);
    assertThat(json).isEqualTo("{\n  \"abc\": 1,\n  \"def\": 5\n}");
  }

  // In response to bug 153
  @Test
  public void testEmptyMapField() {
    ClassWithMap obj = new ClassWithMap();
    obj.map = new LinkedHashMap<>();
    String json = gson.toJson(obj);
    assertThat(json).contains("{\n  \"map\": {},\n  \"value\": 2\n}");
  }

  @SuppressWarnings("unused")
  private static class ClassWithMap {
    Map<String, Integer> map;
    int value = 2;
  }

  @Test
  public void testMultipleArrays() {
    int[][][] ints = new int[][][] { { { 1 }, { 2 } } };
    String json = gson.toJson(ints);
    assertThat(json).isEqualTo("[\n  [\n    [\n      1\n    ],\n    [\n      2\n    ]\n  ]\n]");
  }

  private void print(String msg) {
    if (DEBUG) {
      System.out.println(msg);
    }
  }
}
  }

  /**
   * Returns a new JSON writer configured for the settings on this Gson instance.
   *
   * <p>The following settings are considered:
   * <ul>
   *   <li>{@link GsonBuilder#disableHtmlEscaping()}</li>
   *   <li>{@link GsonBuilder#generateNonExecutableJson()}</li>
   *   <li>{@link GsonBuilder#serializeNulls()}</li>
   *   <li>{@link GsonBuilder#setLenient()}</li>
   *   <li>{@link GsonBuilder#setPrettyPrinting()}</li>
   *   <li>{@link GsonBuilder#setPrettyPrinting(FormattingStyle)}</li>
   * </ul>
   */
  public JsonWriter newJsonWriter(Writer writer) throws IOException {
    if (generateNonExecutableJson) {
      writer.write(JSON_NON_EXECUTABLE_PREFIX);
    }
    JsonWriter jsonWriter = new JsonWriter(writer);
    jsonWriter.setFormattingStyle(formattingStyle);
    jsonWriter.setHtmlSafe(htmlSafe);
    jsonWriter.setLenient(lenient);
    jsonWriter.setSerializeNulls(serializeNulls);
    return jsonWriter;
  }

  /**
   * Returns a new JSON reader configured for the settings on this Gson instance.
   *
   * <p>The following settings are considered:
    excluder = excluder.withExclusionStrategy(strategy, false, true);
    return this;
  }

  /**
   * Configures Gson to output JSON that fits in a page for pretty printing. This option only
   * affects JSON serialization.
   *
   * <p>This is a convenience method which simply calls {@link #setPrettyPrinting(FormattingStyle)}
   * with {@link FormattingStyle#DEFAULT}.
   *
   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
   */
  @CanIgnoreReturnValue
  public GsonBuilder setPrettyPrinting() {
    return setPrettyPrinting(FormattingStyle.DEFAULT);
  }

  /**
   * Configures Gson to output JSON that uses a certain kind of formatting style (for example newline and indent).
   * This option only affects JSON serialization. By default Gson produces compact JSON output without any formatting.
   *
   * <p>Has no effect if the serialized format is a single line.</p>
   *
   * @param formattingStyle the formatting style to use.
   * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
   * @since $next-version$
   */
  @CanIgnoreReturnValue
  public GsonBuilder setPrettyPrinting(FormattingStyle formattingStyle) {
    this.formattingStyle = formattingStyle;
    return this;
  }

  /**
   * Configures Gson to allow JSON data which does not strictly comply with the JSON specification.
   *
   * <p>Note: Due to legacy reasons most methods of Gson are always lenient, regardless of
   * whether this builder method is used.
class IdInstanceCreator implements InstanceCreator<Id<?>> {
  public Id<?> createInstance(Type type) {
    Type[] typeParameters = ((ParameterizedType)type).getActualTypeArguments();
    Type idType = typeParameters[0]; // Id has only one parameterized type T
    return new Id((Class)idType, 0L);
  }
}
```

In the above example, an instance of the Id class can not be created without actually passing in the actual type for the parameterized type. We solve this problem by using the passed method parameter, `type`. The `type` object in this case is the Java parameterized type representation of `Id<Foo>` where the actual instance should be bound to `Id<Foo>`. Since `Id` class has just one parameterized type parameter, `T`, we use the zeroth element of the type array returned by `getActualTypeArgument()` which will hold `Foo.class` in this case.

### Compact Vs. Pretty Printing for JSON Output Format

The default JSON output that is provided by Gson is a compact JSON format. This means that there will not be any whitespace in the output JSON structure. Therefore, there will be no whitespace between field names and its value, object fields, and objects within arrays in the JSON output. As well, "null" fields will be ignored in the output (NOTE: null values will still be included in collections/arrays of objects). See the [Null Object Support](#null-object-support) section for information on configure Gson to output all null values.

If you would like to use the Pretty Print feature, you must configure your `Gson` instance using the `GsonBuilder`. The `JsonFormatter` is not exposed through our public API, so the client is unable to configure the default print settings/margins for the JSON output. For now, we only provide a default `JsonPrintFormatter` that has default line length of 80 character, 2 character indentation, and 4 character right margin.

The following is an example shows how to configure a `Gson` instance to use the default `JsonPrintFormatter` instead of the `JsonCompactFormatter`:

```java
Gson gson = new GsonBuilder().setPrettyPrinting().create();
String jsonOutput = gson.toJson(someObject);
```

### Null Object Support

The default behaviour that is implemented in Gson is that `null` object fields are ignored. This allows for a more compact output format; however, the client must define a default value for these fields as the JSON format is converted back into its Java form.

Here's how you would configure a `Gson` instance to output null:

```java
Gson gson = new GsonBuilder().serializeNulls().create();
```

NOTE: when serializing `null`s with Gson, it will add a `JsonNull` element to the `JsonElement` structure. Therefore, this object can be used in custom serialization/deserialization.

Here's an example:

```java
public class Foo {
  private final String s;
  private final int i;

  public Foo() {
    this(null, 5);
  }
  final List<TypeAdapterFactory> builderHierarchyFactories;
  final ToNumberStrategy objectToNumberStrategy;
  final ToNumberStrategy numberToNumberStrategy;
  final List<ReflectionAccessFilter> reflectionFilters;

  /**
   * Constructs a Gson object with default configuration. The default configuration has the
   * following settings:
   * <ul>
   *   <li>The JSON generated by <code>toJson</code> methods is in compact representation. This
   *   means that all the unneeded white-space is removed. You can change this behavior with
   *   {@link GsonBuilder#setPrettyPrinting()}.</li>
   *   <li>When the JSON generated contains more than one line, the kind of newline and indent to
   *   use can be configured with {@link GsonBuilder#setPrettyPrinting(FormattingStyle)}.</li>
   *   <li>The generated JSON omits all the fields that are null. Note that nulls in arrays are
   *   kept as is since an array is an ordered list. Moreover, if a field is not null, but its
   *   generated JSON is empty, the field is kept. You can configure Gson to serialize null values
   *   by setting {@link GsonBuilder#serializeNulls()}.</li>
   *   <li>Gson provides default serialization and deserialization for Enums, {@link Map},
   *   {@link java.net.URL}, {@link java.net.URI}, {@link java.util.Locale}, {@link java.util.Date},
   *   {@link java.math.BigDecimal}, and {@link java.math.BigInteger} classes. If you would prefer
commit 26229d33d81f0d60f508411eb3c541f3e87322ac
Author: [author removed]
Date:   Sun Mar 19 17:15:35 2023 +0100

    FormattingStyle follow-up (#2327)

    * FormattingStyle follow-up

    * Add links to FormattingStyle

    * Use Truth for FormattingStyleTest

    * Reduce pull request scope to Javadoc and minor code changes

 gson/src/main/java/com/google/gson/FormattingStyle.java | 15 +++++++++++----
 1 file changed, 11 insertions(+), 4 deletions(-)

commit 19f54ee6ed33b7517c729c801bc57c8c0478be7d
Author: [author removed]
Date:   Sun Feb 12 08:20:02 2023 -0800

    Fixes #776: Add settings for the kind of newline to use (#2231)

    * Add settings for kind of newline to use

    * Fix amp in javadoc

    * Fixing link in javadoc

    * Doc: use JSON instead of Json

    Co-authored-by: Marcono1234 <[email removed]>

    * PR Feedback: Objects.requireNonNull

    Co-authored-by: Marcono1234 <[email removed]>

    * PR Feedback: $next-version$, don't hardcode

    Co-authored-by: Marcono1234 <[email removed]>

    * s/testNewlineLF/testNewlineLf/

    Co-authored-by: Marcono1234 <[email removed]>

    * Implement PR feedback

    * Round two of review

    * Restore copyright year, no reason to update

    * Rename OS named enum values to CR and LF

    * Add javadoc to NewlineStyle.getValue()

    * Implement PR feedback, round 2

    * Fix typo

    Co-authored-by: Marcono1234 <[email removed]>

    * No need for line break

    Co-authored-by: Marcono1234 <[email removed]>

    * Shorter, cleaner doc

    Co-authored-by: Marcono1234 <[email removed]>

    * Using a FormattingStyle for pretty print

    * Fix Junit4 and Truth after merge from master

    * Implement review feedback

    * Double backslash in message

    ---------

    Co-authored-by: Marcono1234 <[email removed]>

 .../main/java/com/google/gson/FormattingStyle.java | 98 ++++++++++++++++++++++
 1 file changed, 98 insertions(+)

~~~

**Solver note**

~~~
The existing `testVariousCombinationsToString` test expects no space after `,` when `DEFAULT.withNewline("")` is used, even though `DEFAULT` writes `": "`, so the default output must stay as it is unless the setting is explicitly called. I'm writing the tests first.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java",
 "old": "  private static String buildExpected(",
 "new": "  private static Map<String, Object> createIssueExample() {\n    Map<String, Object> map = new LinkedHashMap<>();\n    map.put(\"a\", Arrays.asList(1, 2, 3));\n    map.put(\"b\", true);\n    return map;\n  }\n\n  private static String toJson(FormattingStyle style, Object value) {\n    return new GsonBuilder().setPrettyPrinting(style).create().toJson(value);\n  }\n\n  @Test\n  public void testSpaceAfterSeparatorSingleLine() {\n    FormattingStyle style = FormattingStyle.DEFAULT.withNewline(\"\").withIndent(\"\")\n        .withSpaceAfterSeparator(true);\n    String expected = \"{\\\"a\\\": [1, 2, 3], \\\"b\\\": true}\";\n\n    assertThat(toJson(style, createIssueExample())).isEqualTo(expected);\n    assertThat(toJson(style, JsonParser.parseString(expected))).isEqualTo(expected);\n    // Setting must be preserved by Gson.newBuilder()\n    Gson gson = new GsonBuilder().setPrettyPrinting(style).create().newBuilder().create();\n    assertThat(gson.toJson(createIssueExample())).isEqualTo(expected);\n  }\n\n  @Test\n  public void testSpaceAfterSeparatorSingleLineEmptyAndNested() {\n    FormattingStyle style = FormattingStyle.DEFAULT.withNewline(\"\").withIndent(\"\")\n        .withSpaceAfterSeparator(true);\n    for (String json : new String[] {\n        \"[]\", \"{}\", \"1\", \"\\\"a,b:c\\\"\", \"[1]\", \"{\\\"a\\\": 1}\", \"[[], {}, [[1, 2], {\\\"a\\\": {}}]]\"\n    }) {\n      assertThat(toJson(style, JsonParser.parseString(json))).isEqualTo(json);\n    }\n  }\n\n  @Test\n  public void testNoSpaceAfterSeparatorSingleLine() {\n    FormattingStyle style = FormattingStyle.DEFAULT.withNewline(\"\").withIndent(\"\")\n        .withSpaceAfterSeparator(false);\n    assertThat(toJson(style, createIssueExample())).isEqualTo(\"{\\\"a\\\":[1,2,3],\\\"b\\\":true}\");\n  }\n\n  @Test\n  public void testSpaceAfterSeparatorWithNewline() {\n    // No trailing space after ',' if newline is not empty\n    for (String newline : TEST_NEWLINES) {\n      if (newline.isEmpty()) {\n        continue;\n      }\n      FormattingStyle style = FormattingStyle.DEFAULT.withNewline(newline);\n      String expected = \"{\\n  \\\"a\\\": [\\n    1,\\n    2,\\n    3\\n  ],\\n  \\\"b\\\": true\\n}\"\n          .replace(\"\\n\", newline);\n\n      assertThat(toJson(style, createIssueExample())).isEqualTo(expected);\n      assertThat(toJson(style.withSpaceAfterSeparator(true), createIssueExample()))\n          .isEqualTo(expected);\n      assertThat(toJson(style.withSpaceAfterSeparator(false), createIssueExample()))\n          .isEqualTo(expected.replace(\": \", \":\"));\n    }\n  }\n\n  @Test\n  public void testSpaceAfterSeparatorPreservedByOtherSettings() {\n    FormattingStyle style = FormattingStyle.DEFAULT.withSpaceAfterSeparator(true)\n        .withNewline(\"\").withIndent(\"\");\n    assertThat(toJson(style, createIssueExample())).isEqualTo(\"{\\\"a\\\": [1, 2, 3], \\\"b\\\": true}\");\n\n    style = FormattingStyle.DEFAULT.withSpaceAfterSeparator(false).withNewline(\"\").withIndent(\"\");\n    assertThat(toJson(style, createIssueExample())).isEqualTo(\"{\\\"a\\\":[1,2,3],\\\"b\\\":true}\");\n    // Last call wins\n    style = style.withSpaceAfterSeparator(true);\n    assertThat(toJson(style, createIssueExample())).isEqualTo(\"{\\\"a\\\": [1, 2, 3], \\\"b\\\": true}\");\n  }\n\n  @Test\n  public void testSpaceAfterSeparatorGetters() {\n    FormattingStyle style = FormattingStyle.DEFAULT;\n    assertThat(style.usesSpaceAfterColon()).isTrue();\n    assertThat(style.usesSpaceAfterComma()).isFalse();\n\n    style = FormattingStyle.DEFAULT.withSpaceAfterSeparator(true);\n    assertThat(style.getNewline()).isEqualTo(\"\\n\");\n    assertThat(style.getIndent()).isEqualTo(\"  \");\n    assertThat(style.usesSpaceAfterColon()).isTrue();\n    assertThat(style.usesSpaceAfterComma()).isFalse();\n    assertThat(style.withNewline(\"\").usesSpaceAfterComma()).isTrue();\n\n    style = FormattingStyle.DEFAULT.withSpaceAfterSeparator(false).withNewline(\"\");\n    assertThat(style.usesSpaceAfterColon()).isFalse();\n    assertThat(style.usesSpaceAfterComma()).isFalse();\n  }\n\n  private static String buildExpected("
}
~~~

**Result 5**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java",
 "old": "import com.google.gson.GsonBuilder;\n",
 "new": "import com.google.gson.GsonBuilder;\nimport com.google.gson.JsonParser;\nimport java.util.Arrays;\nimport java.util.LinkedHashMap;\nimport java.util.Map;\n"
}
~~~

**Result 6**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/stream/JsonWriterTest.java",
 "old": "    assertThat(jsonWriter.getFormattingStyle().getNewline()).isEqualTo(lineSeparator);\n  }\n",
 "new": "    assertThat(jsonWriter.getFormattingStyle().getNewline()).isEqualTo(lineSeparator);\n  }\n\n  @Test\n  public void testFormattingStyleSpaceAfterSeparator() throws IOException {\n    FormattingStyle singleLine = FormattingStyle.DEFAULT.withNewline(\"\").withIndent(\"\");\n\n    assertThat(writeWithStyle(singleLine.withSpaceAfterSeparator(true)))\n        .isEqualTo(\"{\\\"a\\\": [1, 2, 3], \\\"b\\\": true}\");\n    assertThat(writeWithStyle(singleLine.withSpaceAfterSeparator(false)))\n        .isEqualTo(\"{\\\"a\\\":[1,2,3],\\\"b\\\":true}\");\n    assertThat(writeWithStyle(null)).isEqualTo(\"{\\\"a\\\":[1,2,3],\\\"b\\\":true}\");\n  }\n\n  private static String writeWithStyle(FormattingStyle style) throws IOException {\n    StringWriter stringWriter = new StringWriter();\n    JsonWriter jsonWriter = new JsonWriter(stringWriter);\n    jsonWriter.setFormattingStyle(style);\n    jsonWriter.beginObject();\n    jsonWriter.name(\"a\").beginArray().value(1).value(2).value(3).endArray();\n    jsonWriter.name(\"b\").value(true);\n    jsonWriter.endObject();\n    return stringWriter.toString();\n  }\n"
}
~~~

**Result 7**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/stream/JsonWriterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson test -Dtest='FormattingStyleTest,JsonWriterTest' 2>&1 | grep -v \"^$\" | head -20",
 "timeout_s": 400
}
~~~

**Result 8**

~~~
exit code 0, 14.2s
[ERROR] COMPILATION ERROR :
[ERROR] /testbed/gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:[879,41] cannot find symbol
  symbol:   method withSpaceAfterSeparator(boolean)
  location: variable singleLine of type com.google.gson.FormattingStyle
[ERROR] /testbed/gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:[881,41] cannot find symbol
  symbol:   method withSpaceAfterSeparator(boolean)
  location: variable singleLine of type com.google.gson.FormattingStyle
[ERROR] /testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java:[173,9] cannot find symbol
  symbol:   method withSpaceAfterSeparator(boolean)
  location: class com.google.gson.FormattingStyle
[ERROR] /testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java:[186,9] cannot find symbol
  symbol:   method withSpaceAfterSeparator(boolean)
  location: class com.google.gson.FormattingStyle
[ERROR] /testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java:[197,9] cannot find symbol
  symbol:   method withSpaceAfterSeparator(boolean)
  location: class com.google.gson.FormattingStyle
[ERROR] /testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java:[213,30] cannot find symbol
  symbol:   method withSpaceAfterSeparator(boolean)
  location: variable style of type com.google.gson.FormattingStyle
[ERROR] /testbed/gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java:[215,30] cannot find symbol

~~~

**Assistant**

~~~
The tests fail only because the setting doesn't exist yet, as expected. Now the source.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/FormattingStyle.java",
 "old": " * <p>It currently defines the kind of newline to use, and the indent, but\n * might add more in the future.</p>\n *",
 "new": " * <p>It currently defines the kind of newline to use, the indent, and whether\n * to add a space after separators, but might add more in the future.</p>\n *\n * <p>For example, the following style writes JSON data on a single line, but with\n * spaces for increased readability, such as <code>{\"a\": [1, 2, 3], \"b\": true}</code>:</p>\n * <pre>\n * FormattingStyle.DEFAULT.withNewline(\"\").withIndent(\"\").withSpaceAfterSeparator(true)\n * </pre>\n *"
}
~~~

**Result 9**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/FormattingStyle.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/FormattingStyle.java",
 "old": "  private final String indent;\n\n  /**\n   * The default pretty printing formatting style using {@code \"\\n\"} as\n   * newline and two spaces as indent.\n   */\n  public static final FormattingStyle DEFAULT =\n      new FormattingStyle(\"\\n\", \"  \");\n\n  private FormattingStyle(String newline, String indent) {",
 "new": "  private final String indent;\n  private final boolean spaceAfterColon;\n  /** Only has an effect if {@link #newline} is empty. */\n  private final boolean spaceAfterComma;\n\n  /**\n   * The default pretty printing formatting style using {@code \"\\n\"} as\n   * newline, two spaces as indent and a space after {@code ':'} (but none\n   * after {@code ','}, regardless of the newline).\n   *\n   * @see #withSpaceAfterSeparator(boolean)\n   */\n  public static final FormattingStyle DEFAULT =\n      new FormattingStyle(\"\\n\", \"  \", true, false);\n\n  private FormattingStyle(String newline, String indent, boolean spaceAfterColon,\n      boolean spaceAfterComma) {"
}
~~~

**Result 10**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/FormattingStyle.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/FormattingStyle.java",
 "old": "    this.indent = indent;\n  }",
 "new": "    this.indent = indent;\n    this.spaceAfterColon = spaceAfterColon;\n    this.spaceAfterComma = spaceAfterComma;\n  }"
}
~~~

**Result 11**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/FormattingStyle.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/FormattingStyle.java",
 "old": "    return new FormattingStyle(newline, this.indent);",
 "new": "    return new FormattingStyle(newline, this.indent, this.spaceAfterColon, this.spaceAfterComma);"
}
~~~

**Result 12**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/FormattingStyle.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/FormattingStyle.java",
 "old": "    return new FormattingStyle(this.newline, indent);\n  }",
 "new": "    return new FormattingStyle(this.newline, indent, this.spaceAfterColon, this.spaceAfterComma);\n  }\n\n  /**\n   * Creates a {@link FormattingStyle} which either uses a space after\n   * the separators {@code ','} and {@code ':'} in the JSON output, or not.\n   *\n   * <ul>\n   *   <li>{@code true}: a space is always added after {@code ':'}, and if the\n   *       {@linkplain #getNewline() newline} is empty also after {@code ','}</li>\n   *   <li>{@code false}: no space is added after {@code ':'} and {@code ','}</li>\n   * </ul>\n   *\n   * <p>This setting has no effect on the newline. If the newline is not empty,\n   * it is still added after {@code ','}, and no space is added there.</p>\n   *\n   * @param spaceAfterSeparator whether to output a space after {@code ','} and {@code ':'}.\n   * @return a newly created {@link FormattingStyle}\n   */\n  public FormattingStyle withSpaceAfterSeparator(boolean spaceAfterSeparator) {\n    return new FormattingStyle(this.newline, this.indent, spaceAfterSeparator, spaceAfterSeparator);\n  }"
}
~~~

**Result 13**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/FormattingStyle.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/FormattingStyle.java",
 "old": "  public String getIndent() {\n    return this.indent;\n  }",
 "new": "  public String getIndent() {\n    return this.indent;\n  }\n\n  /**\n   * Whether a space will be added after {@code ':'}.\n   *\n   * @return {@code true} if a space is added after {@code ':'}.\n   * @see #withSpaceAfterSeparator(boolean)\n   */\n  public boolean usesSpaceAfterColon() {\n    return this.spaceAfterColon;\n  }\n\n  /**\n   * Whether a space will be added after {@code ','}. This is never the case\n   * if the {@linkplain #getNewline() newline} is not empty.\n   *\n   * @return {@code true} if a space is added after {@code ','}.\n   * @see #withSpaceAfterSeparator(boolean)\n   */\n  public boolean usesSpaceAfterComma() {\n    return this.spaceAfterComma && this.newline.isEmpty();\n  }"
}
~~~

**Result 14**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/FormattingStyle.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "   * The name/value separator; either \":\" or \": \".\n   */\n  private String separator = \":\";",
 "new": "   * The name/value separator; either \":\" or \": \".\n   */\n  private String colonSeparator = \":\";\n\n  /**\n   * The separator between array elements and between object members, without\n   * the newline which might follow it; either \",\" or \", \".\n   */\n  private String commaSeparator = \",\";"
}
~~~

**Result 15**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "   * Or the newline style, to accommodate various OS styles.</p>\n   *\n   * <p>Has no effect if the serialized format is a single line.</p>\n   *",
 "new": "   * Or the newline style, to accommodate various OS styles.</p>\n   *"
}
~~~

**Result 16**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "    if (formattingStyle == null) {\n      this.separator = \":\";\n    } else {\n      this.separator = \": \";\n    }",
 "new": "    if (formattingStyle == null) {\n      this.colonSeparator = \":\";\n      this.commaSeparator = \",\";\n    } else {\n      this.colonSeparator = formattingStyle.usesSpaceAfterColon() ? \": \" : \":\";\n      this.commaSeparator = formattingStyle.usesSpaceAfterComma() ? \", \" : \",\";\n    }"
}
~~~

**Result 17**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "      out.write(',');",
 "new": "      out.write(commaSeparator);"
}
~~~

**Result 18**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "      out.append(',');",
 "new": "      out.append(commaSeparator);"
}
~~~

**Result 19**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "      out.append(separator);",
 "new": "      out.append(colonSeparator);"
}
~~~

**Result 20**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/GsonBuilder.java",
 "old": "   * <p>Has no effect if the serialized format is a single line.</p>\n   *\n",
 "new": ""
}
~~~

**Result 21**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/GsonBuilder.java (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/Gson.java",
 "old": "   *   <li>When the JSON generated contains more than one line, the kind of newline and indent to\n   *   use can be configured with {@link GsonBuilder#setPrettyPrinting(FormattingStyle)}.</li>",
 "new": "   *   <li>The kind of newline and indent to use, and whether to add a space after separators, can\n   *   be configured with {@link GsonBuilder#setPrettyPrinting(FormattingStyle)}.</li>"
}
~~~

**Result 22**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/Gson.java (1 replacement(s)).
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson test 2>&1 | grep -v \"^$\" | tail -30; cat gson/target/surefire-reports/*.txt | grep \"Tests run\" | awk -F'[:,]' '{a+=$2;f+=$4;e+=$6}END{print a,f,e}'; git diff gson/src/main; git status --short",
 "timeout_s": 600
}
~~~

**Result 23**

~~~
exit code 0, 44.7s
 [proguard] ProGuard, version 7.2.2
1266 0 0
diff --git a/gson/src/main/java/com/google/gson/FormattingStyle.java b/gson/src/main/java/com/google/gson/FormattingStyle.java
index ed9f86dd..12c8ea4f 100644
--- a/gson/src/main/java/com/google/gson/FormattingStyle.java
+++ b/gson/src/main/java/com/google/gson/FormattingStyle.java
@@ -22,8 +22,14 @@ import java.util.Objects;
 /**
  * A class used to control what the serialization output looks like.
  *
- * <p>It currently defines the kind of newline to use, and the indent, but
- * might add more in the future.</p>
+ * <p>It currently defines the kind of newline to use, the indent, and whether
+ * to add a space after separators, but might add more in the future.</p>
+ *
+ * <p>For example, the following style writes JSON data on a single line, but with
+ * spaces for increased readability, such as <code>{"a": [1, 2, 3], "b": true}</code>:</p>
+ * <pre>
+ * FormattingStyle.DEFAULT.withNewline("").withIndent("").withSpaceAfterSeparator(true)
+ * </pre>
  *
  * @see GsonBuilder#setPrettyPrinting(FormattingStyle)
  * @see JsonWriter#setFormattingStyle(FormattingStyle)
@@ -34,15 +40,22 @@ import java.util.Objects;
 public class FormattingStyle {
   private final String newline;
   private final String indent;
+  private final boolean spaceAfterColon;
+  /** Only has an effect if {@link #newline} is empty. */
+  private final boolean spaceAfterComma;

   /**
    * The default pretty printing formatting style using {@code "\n"} as
-   * newline and two spaces as indent.
+   * newline, two spaces as indent and a space after {@code ':'} (but none
+   * after {@code ','}, regardless of the newline).
+   *
+   * @see #withSpaceAfterSeparator(boolean)
    */
   public static final FormattingStyle DEFAULT =
-      new FormattingStyle("\n", "  ");
+      new FormattingStyle("\n", "  ", true, false);

-  private FormattingStyle(String newline, String indent) {
+  private FormattingStyle(String newline, String indent, boolean spaceAfterColon,
+      boolean spaceAfterComma) {
     Objects.requireNonNull(newline, "newline == null");
     Objects.requireNonNull(indent, "indent == null");
     if (!newline.matches("[\r\n]*")) {
@@ -55,6 +68,8 @@ public class FormattingStyle {
     }
     this.newline = newline;
     this.indent = indent;
+    this.spaceAfterColon = spaceAfterColon;
+    this.spaceAfterComma = spaceAfterComma;
   }

   /**
@@ -70,7 +85,7 @@ public class FormattingStyle {
    * @return a newly created {@link FormattingStyle}
    */
   public FormattingStyle withNewline(String newline) {
-    return new FormattingStyle(newline, this.indent);
+    return new FormattingStyle(newline, this.indent, this.spaceAfterColon, this.spaceAfterComma);
   }

   /**
@@ -82,7 +97,27 @@ public class FormattingStyle {
    * @return a newly created {@link FormattingStyle}
    */
   public FormattingStyle withIndent(String indent) {
-    return new FormattingStyle(this.newline, indent);
+    return new FormattingStyle(this.newline, indent, this.spaceAfterColon, this.spaceAfterComma);
+  }
+
+  /**
+   * Creates a {@link FormattingStyle} which either uses a space after
+   * the separators {@code ','} and {@code ':'} in the JSON output, or not.
+   *
+   * <ul>
+   *   <li>{@code true}: a space is always added after {@code ':'}, and if the
+   *       {@linkplain #getNewline() newline} is empty also after {@code ','}</li>
+   *   <li>{@code false}: no space is added after {@code ':'} and {@code ','}</li>
+   * </ul>
+   *
+   * <p>This setting has no effect on the newline. If the newline is not empty,
+   * it is still added after {@code ','}, and no space is added there.</p>
+   *
+   * @param spaceAfterSeparator whether to output a space after {@code ','} and {@code ':'}.
+   * @return a newly created {@link FormattingStyle}
+   */
+  public FormattingStyle withSpaceAfterSeparator(boolean spaceAfterSeparator) {
+    return new FormattingStyle(this.newline, this.indent, spaceAfterSeparator, spaceAfterSeparator);
   }

   /**
@@ -102,4 +137,25 @@ public class FormattingStyle {
   public String getIndent() {
     return this.indent;
   }
+
+  /**
+   * Whether a space will be added after {@code ':'}.
+   *
+   * @return {@code true} if a space is added after {@code ':'}.
+   * @see #withSpaceAfterSeparator(boolean)
+   */
+  public boolean usesSpaceAfterColon() {
+    return this.spaceAfterColon;
+  }
+
+  /**
+   * Whether a space will be added after {@code ','}. This is never the case
+   * if the {@linkplain #getNewline() newline} is not empty.
+   *
+   * @return {@code true} if a space is added after {@code ','}.
+   * @see #withSpaceAfterSeparator(boolean)
+   */
+  public boolean usesSpaceAfterComma() {
+    return this.spaceAfterComma && this.newline.isEmpty();
+  }
 }
diff --git a/gson/src/main/java/com/google/gson/Gson.java b/gson/src/main/java/com/google/gson/Gson.java
index ec5f69f6..d9279b72 100644
--- a/gson/src/main/java/com/google/gson/Gson.java
+++ b/gson/src/main/java/com/google/gson/Gson.java
@@ -204,8 +204,8 @@ public final class Gson {
    *   <li>The JSON generated by <code>toJson</code> methods is in compact representation. This
    *   means that all the unneeded white-space is removed. You can change this behavior with
    *   {@link GsonBuilder#setPrettyPrinting()}.</li>
-   *   <li>When the JSON generated contains more than one line, the kind of newline and indent to
-   *   use can be configured with {@link GsonBuilder#setPrettyPrinting(FormattingStyle)}.</li>
+   *   <li>The kind of newline and indent to use, and whether to add a space after separators, can
+   *   be configured with {@link GsonBuilder#setPrettyPrinting(FormattingStyle)}.</li>
    *   <li>The generated JSON omits all the fields that are null. Note that nulls in arrays are
    *   kept as is since an array is an ordered list. Moreover, if a field is not null, but its
    *   generated JSON is empty, the field is kept. You can configure Gson to serialize null values
diff --git a/gson/src/main/java/com/google/gson/GsonBuilder.java b/gson/src/main/java/com/google/gson/GsonBuilder.java
index d1508cfa..c19567c4 100644
--- a/gson/src/main/java/com/google/gson/GsonBuilder.java
+++ b/gson/src/main/java/com/google/gson/GsonBuilder.java
@@ -511,8 +511,6 @@ public final class GsonBuilder {
    * Configures Gson to output JSON that uses a certain kind of formatting style (for example newline and indent).
    * This option only affects JSON serialization. By default Gson produces compact JSON output without any formatting.
    *
-   * <p>Has no effect if the serialized format is a single line.</p>
-   *
    * @param formattingStyle the formatting style to use.
    * @return a reference to this {@code GsonBuilder} object to fulfill the "Builder" pattern
    * @since $next-version$
diff --git a/gson/src/main/java/com/google/gson/stream/JsonWriter.java b/gson/src/main/java/com/google/gson/stream/JsonWriter.java
index 4a2424e6..0878e1e8 100644
--- a/gson/src/main/java/com/google/gson/stream/JsonWriter.java
+++ b/gson/src/main/java/com/google/gson/stream/JsonWriter.java
@@ -190,7 +190,13 @@ public class JsonWriter implements Closeable, Flushable {
   /**
    * The name/value separator; either ":" or ": ".
    */
-  private String separator = ":";
+  private String colonSeparator = ":";
+
+  /**
+   * The separator between array elements and between object members, without
+   * the newline which might follow it; either "," or ", ".
+   */
+  private String commaSeparator = ",";

   private boolean lenient;

@@ -233,17 +239,17 @@ public class JsonWriter implements Closeable, Flushable {
    * For example the indentation string to be repeated for each level of indentation.
    * Or the newline style, to accommodate various OS styles.</p>
    *
-   * <p>Has no effect if the serialized format is a single line.</p>
-   *
    * @param formattingStyle the style used for pretty printing, no pretty printing if {@code null}.
    * @since $next-version$
    */
   public final void setFormattingStyle(FormattingStyle formattingStyle) {
     this.formattingStyle = formattingStyle;
     if (formattingStyle == null) {
-      this.separator = ":";
+      this.colonSeparator = ":";
+      this.commaSeparator = ",";
     } else {
-      this.separator = ": ";
+      this.colonSeparator = formattingStyle.usesSpaceAfterColon() ? ": " : ":";
+      this.commaSeparator = formattingStyle.usesSpaceAfterComma() ? ", " : ",";
     }
   }

@@ -710,7 +716,7 @@ public class JsonWriter implements Closeable, Flushable {
   private void beforeName() throws IOException {
     int context = peek();
     if (context == NONEMPTY_OBJECT) { // first in object
-      out.write(',');
+      out.write(commaSeparator);
     } else if (context != EMPTY_OBJECT) { // not in an object!
       throw new IllegalStateException("Nesting problem.");
     }
@@ -742,12 +748,12 @@ public class JsonWriter implements Closeable, Flushable {
       break;

     case NONEMPTY_ARRAY: // another in array
-      out.append(',');
+      out.append(commaSeparator);
       newline();
       break;

     case DANGLING_NAME: // value for name
-      out.append(separator);
+      out.append(colonSeparator);
       replaceTop(NONEMPTY_OBJECT);
       break;

 M gson/src/main/java/com/google/gson/FormattingStyle.java
 M gson/src/main/java/com/google/gson/Gson.java
 M gson/src/main/java/com/google/gson/GsonBuilder.java
 M gson/src/main/java/com/google/gson/stream/JsonWriter.java
 M gson/src/test/java/com/google/gson/functional/FormattingStyleTest.java
 M gson/src/test/java/com/google/gson/stream/JsonWriterTest.java

~~~

**Assistant**

~~~
Gson can now write single-line JSON with spaces, through a new `FormattingStyle.withSpaceAfterSeparator(boolean)` that follows the rules in the issue. All 1266 tests in the `gson` module pass, with the existing ones unchanged.

This style writes `{"a": [1, 2, 3], "b": true}`:

```java
FormattingStyle.DEFAULT.withNewline("").withIndent("").withSpaceAfterSeparator(true)
```

- **`true`:** always adds a space after `:`, and also after `,` when the newline is empty.
- **`false`:** adds no space after either. A non-empty newline is still written after `,`.

**What changed**
- `FormattingStyle` also has two new public getters, `usesSpaceAfterColon()` and `usesSpaceAfterComma()`. `JsonWriter` needs them because it is in another package.
- `JsonWriter` now takes both separators from the style. With no style set, output is still fully compact.
- I removed the "Has no effect if the serialized format is a single line" notes from the Javadoc, since they are no longer true, and updated the related `Gson` text.

**Worth knowing when you review**
- **`DEFAULT` keeps its current output:** it writes a space after `:` but not after `,`, even if you only empty the newline. You have to call `withSpaceAfterSeparator(true)` to get `, `. The existing `testVariousCombinationsToString` requires this. If you would rather have `DEFAULT` behave as `true`, that test would need to change.
- **Indent is separate:** a non-empty indent is still written when the newline is empty, as before, so single-line styles should also use `withIndent("")`.

I added tests to `FormattingStyleTest` and `JsonWriterTest`. They cover the issue's example, both values with and without newlines, nested and empty structures, and the order of the `with…` calls.
~~~

Session completed.
