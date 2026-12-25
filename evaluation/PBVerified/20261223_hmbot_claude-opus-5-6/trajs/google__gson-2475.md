# google__gson-2475

Local evaluation result: resolved.

Submitted patch SHA-256: `0e077f36b42ae72c06d40d31b7fc8ca8626249eb79b5ef376376fc43b0b26d0c`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short && cat gson/src/main/java/com/google/gson/stream/JsonWriter.java | sed -n 130,720p
~~~

**Result 1**

~~~
exit code 0, 0.3s
7b5629bc Update ProGuard default shrinking rules (#2448)
1e7625b9 fix: ParseBenchmark json property typo (#2473)
7b8ce2b9 Prevent `TypeToken` from capturing type variables (#2376)
db4a58a4 Revert "Bump org.codehaus.plexus:plexus-utils from 3.5.1 to 4.0.0 (#2468)" (#2469)
97d33f4a Bump org.codehaus.plexus:plexus-utils from 3.5.1 to 4.0.0 (#2468)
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
   * From RFC 8259, "All Unicode characters may be placed within the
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
    REPLACEMENT_CHARS = new String[128];
    for (int i = 0; i <= 0x1f; i++) {
      REPLACEMENT_CHARS[i] = String.format("\\u%04x", i);
    }
    REPLACEMENT_CHARS['"'] = "\\\"";
    REPLACEMENT_CHARS['\\'] = "\\\\";
    REPLACEMENT_CHARS['\t'] = "\\t";
    REPLACEMENT_CHARS['\b'] = "\\b";
    REPLACEMENT_CHARS['\n'] = "\\n";
    REPLACEMENT_CHARS['\r'] = "\\r";
    REPLACEMENT_CHARS['\f'] = "\\f";
    HTML_SAFE_REPLACEMENT_CHARS = REPLACEMENT_CHARS.clone();
    HTML_SAFE_REPLACEMENT_CHARS['<'] = "\\u003c";
    HTML_SAFE_REPLACEMENT_CHARS['>'] = "\\u003e";
    HTML_SAFE_REPLACEMENT_CHARS['&'] = "\\u0026";
    HTML_SAFE_REPLACEMENT_CHARS['='] = "\\u003d";
    HTML_SAFE_REPLACEMENT_CHARS['\''] = "\\u0027";
  }

  /** The JSON output destination */
  private final Writer out;

  private int[] stack = new int[32];
  private int stackSize = 0;
  {
    push(EMPTY_DOCUMENT);
  }

  private FormattingStyle formattingStyle;
  // These fields cache data derived from the formatting style, to avoid having to
  // re-evaluate it every time something is written
  private String formattedColon;
  private String formattedComma;
  private boolean usesEmptyNewlineAndIndent;

  private Strictness strictness = Strictness.LEGACY_STRICT;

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
    setFormattingStyle(FormattingStyle.COMPACT);
  }

  /**
   * Sets the indentation string to be repeated for each level of indentation
   * in the encoded document. If {@code indent.isEmpty()} the encoded document
   * will be compact. Otherwise the encoded document will be more
   * human-readable.
   *
   * <p>This is a convenience method which overwrites any previously
   * {@linkplain #setFormattingStyle(FormattingStyle) set formatting style} with
   * either {@link FormattingStyle#COMPACT} if the given indent string is
   * empty, or {@link FormattingStyle#PRETTY} with the given indent if
   * not empty.
   *
   * @param indent a string containing only whitespace.
   */
  public final void setIndent(String indent) {
    if (indent.isEmpty()) {
      setFormattingStyle(FormattingStyle.COMPACT);
    } else {
      setFormattingStyle(FormattingStyle.PRETTY.withIndent(indent));
    }
  }

  /**
   * Sets the formatting style to be used in the encoded document.
   *
   * <p>The formatting style specifies for example the indentation string to be
   * repeated for each level of indentation, or the newline style, to accommodate
   * various OS styles.</p>
   *
   * @param formattingStyle the formatting style to use, must not be {@code null}.
   * @since $next-version$
   */
  public final void setFormattingStyle(FormattingStyle formattingStyle) {
    this.formattingStyle = Objects.requireNonNull(formattingStyle);

    this.formattedComma = ",";
    if (this.formattingStyle.usesSpaceAfterSeparators()) {
      this.formattedColon = ": ";

      // Only add space if no newline is written
      if (this.formattingStyle.getNewline().isEmpty()) {
        this.formattedComma = ", ";
      }
    } else {
      this.formattedColon = ":";
    }

    this.usesEmptyNewlineAndIndent = this.formattingStyle.getNewline().isEmpty()
        && this.formattingStyle.getIndent().isEmpty();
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
   * Sets the strictness of this writer.
   *
   * @deprecated Please use {@link #setStrictness(Strictness)} instead.
   * {@code JsonWriter.setL
...[3190 characters omitted]...
etSerializeNulls(boolean serializeNulls) {
    this.serializeNulls = serializeNulls;
  }

  /**
   * Returns true if object members are serialized when their value is null.
   * This has no impact on array elements. The default is true.
   */
  public final boolean getSerializeNulls() {
    return serializeNulls;
  }

  /**
   * Begins encoding a new array. Each call to this method must be paired with
   * a call to {@link #endArray}.
   *
   * @return this writer.
   */
  @CanIgnoreReturnValue
  public JsonWriter beginArray() throws IOException {
    writeDeferredName();
    return open(EMPTY_ARRAY, '[');
  }

  /**
   * Ends encoding the current array.
   *
   * @return this writer.
   */
  @CanIgnoreReturnValue
  public JsonWriter endArray() throws IOException {
    return close(EMPTY_ARRAY, NONEMPTY_ARRAY, ']');
  }

  /**
   * Begins encoding a new object. Each call to this method must be paired
   * with a call to {@link #endObject}.
   *
   * @return this writer.
   */
  @CanIgnoreReturnValue
  public JsonWriter beginObject() throws IOException {
    writeDeferredName();
    return open(EMPTY_OBJECT, '{');
  }

  /**
   * Ends encoding the current object.
   *
   * @return this writer.
   */
  @CanIgnoreReturnValue
  public JsonWriter endObject() throws IOException {
    return close(EMPTY_OBJECT, NONEMPTY_OBJECT, '}');
  }

  /**
   * Enters a new scope by appending any necessary whitespace and the given
   * bracket.
   */
  @CanIgnoreReturnValue
  private JsonWriter open(int empty, char openBracket) throws IOException {
    beforeValue();
    push(empty);
    out.write(openBracket);
    return this;
  }

  /**
   * Closes the current scope by appending any necessary whitespace and the
   * given bracket.
   */
  @CanIgnoreReturnValue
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
   * @param name the name of the forthcoming value. May not be {@code null}.
   * @return this writer.
   */
  @CanIgnoreReturnValue
  public JsonWriter name(String name) throws IOException {
    Objects.requireNonNull(name, "name == null");
    if (deferredName != null) {
      throw new IllegalStateException("Already wrote a name, expecting a value.");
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
  @CanIgnoreReturnValue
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
   * escaping. This might not be supported by all implementations, if
   * not supported an {@code UnsupportedOperationException} is thrown.
   *
   * @param value the literal string value, or null to encode a null literal.
   * @return this writer.
   * @throws UnsupportedOperationException if this writer does not support
   *    writing raw JSON values.
   * @since 2.4
   */
  @CanIgnoreReturnValue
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
  @CanIgnoreReturnValue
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
    return this;
  }

  /**
   * Encodes {@code value}.
   *
   * @return this writer.
   */
  @CanIgnoreReturnValue
  public JsonWriter value(boolean value) throws IOException {
    writeDeferredName();
    beforeValue();
    out.write(value ? "true" : "false");
    return this;
  }

  /**
   * Encodes {@code value}.
   *
   * @return this writer.
   * @since 2.7
   */
  @CanIgnoreReturnValue
  public JsonWriter value(Boolean value) throws IOException {
    if (value == null) {
      return nullValue();
    }
    writeDeferredName();
    beforeValue();
    out.write(value ? "true" : "false");
    return this;
  }

  /**
   * Encodes {@code value}.
   *
   * @param value a finite value, or if {@link #setStrictness(Strictness) lenient},
   *     also {@link Float#isNaN() NaN} or {@link Float#isInfinite()
   *     infinity}.
   * @return this writer.
   * @throws IllegalArgumentException if the value is NaN or Infinity and this writer is not {@link
   *     #setStrictness(Strictness) lenient}.
   * @since 2.9.1
   */
  @CanIgnoreReturnValue
  public JsonWriter value(float value) throws IOException {
    writeDeferredName();
    if (strictness != Strictness.LENIENT && (Float.isNaN(value) || Float.isInfinite(value))) {
      throw new IllegalArgumentException("Numeric values must be finite, but was " + value);
    }
    beforeValue();
    out.append(Float.toString(value));
    return this;
  }

  /**
   * Encodes {@code value}.
   *
   * @param value a finite value, or if {@link #setStrictness(Strictness) lenient},
   *     also {@link Double#isNaN() NaN} or {@link Double#isInfinite() infinity}.
   * @return this writer.
   * @throws IllegalArgumentException if the value is NaN or Infinity and this writer is
   *     not {@link #setStrictness(Strictness) lenient}.
   */
  @CanIgnoreReturnValue
  public JsonWriter value(double value) throws IOException {
    writeDeferredName();
    if (strictness != Strictness.LENIENT && (Double.isNaN(value) || Double.isInfinite(value))) {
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
  @CanIgnoreReturnValue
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
   * @param value a finite value, or if {@link #setStrictness(Strictness) lenient},
   *     also {@link Double#isNaN() NaN} or {@link Double#isInfinite() infinity}.
   * @return this writer.
   * @throws IllegalArgumentException if the value is NaN or Infinity and this writer is
   *     not {@link #setStrictness(Strictness) lenient}; or if the {@code toString()} result is not a
   *     valid JSON number.
   */
  @CanIgnoreReturnValue
  public JsonWriter value(Number value) throws IOException {
    if (value == null) {
      return nullValue();
    }

    writeDeferredName();
    String string = value.toString();
    if (string.equals("-Infinity") || string.equals("Infinity") || string.equals("NaN")) {
      if (strictness != Strictness.LENIENT) {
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

  /**
   * Flushes and closes this writer and the underlying {@link Writer}.
   *
   * @throws IOException if the JSON document is incomplete.
   */
  @Override public void close() throws IOException {

~~~

#### 2. bash

~~~
cd /testbed && sed -n 17,400p gson/src/main/java/com/google/gson/internal/bind/JsonTreeWriter.java; grep -rln "extends JsonWriter\|extends JsonTreeWriter\|new JsonWriter(.*{" --include=*.java .
~~~

**Result 2**

~~~
exit code 0, 0.3s
package com.google.gson.internal.bind;

import com.google.errorprone.annotations.CanIgnoreReturnValue;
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
import java.util.Objects;

/**
 * This writer creates a JsonElement.
 */
public final class JsonTreeWriter extends JsonWriter {
  private static final Writer UNWRITABLE_WRITER = new Writer() {
    @Override public void write(char[] buffer, int offset, int counter) {
      throw new AssertionError();
    }
    @Override public void flush() {
      throw new AssertionError();
    }
    @Override public void close() {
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

  @CanIgnoreReturnValue
  @Override public JsonWriter beginArray() throws IOException {
    JsonArray array = new JsonArray();
    put(array);
    stack.add(array);
    return this;
  }

  @CanIgnoreReturnValue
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

  @CanIgnoreReturnValue
  @Override public JsonWriter beginObject() throws IOException {
    JsonObject object = new JsonObject();
    put(object);
    stack.add(object);
    return this;
  }

  @CanIgnoreReturnValue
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

  @CanIgnoreReturnValue
  @Override public JsonWriter name(String name) throws IOException {
    Objects.requireNonNull(name, "name == null");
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

  @CanIgnoreReturnValue
  @Override public JsonWriter value(String value) throws IOException {
    if (value == null) {
      return nullValue();
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @Override public JsonWriter jsonValue(String value) throws IOException {
    throw new UnsupportedOperationException();
  }

  @CanIgnoreReturnValue
  @Override public JsonWriter nullValue() throws IOException {
    put(JsonNull.INSTANCE);
    return this;
  }

  @CanIgnoreReturnValue
  @Override public JsonWriter value(boolean value) throws IOException {
    put(new JsonPrimitive(value));
    return this;
  }

  @CanIgnoreReturnValue
  @Override public JsonWriter value(Boolean value) throws IOException {
    if (value == null) {
      return nullValue();
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @CanIgnoreReturnValue
  @Override public JsonWriter value(float value) throws IOException {
    if (!isLenient() && (Float.isNaN(value) || Float.isInfinite(value))) {
      throw new IllegalArgumentException("JSON forbids NaN and infinities: " + value);
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @CanIgnoreReturnValue
  @Override public JsonWriter value(double value) throws IOException {
    if (!isLenient() && (Double.isNaN(value) || Double.isInfinite(value))) {
      throw new IllegalArgumentException("JSON forbids NaN and infinities: " + value);
    }
    put(new JsonPrimitive(value));
    return this;
  }

  @CanIgnoreReturnValue
  @Override public JsonWriter value(long value) throws IOException {
    put(new JsonPrimitive(value));
    return this;
  }

  @CanIgnoreReturnValue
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
./gson/src/main/java/com/google/gson/internal/bind/JsonTreeWriter.java

~~~

#### 3. bash

~~~
cd /testbed && sed -n 17,330p gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java; grep -n "IllegalState\|deferred\|name(\|public void" gson/src/test/java/com/google/gson/stream/JsonWriterTest.java; git log --oneline -8 -- gson/src/test/java/com/google/gson/stream/JsonWriterTest.java
~~~

**Result 3**

~~~
exit code 0, 0.3s
package com.google.gson.internal.bind;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.gson.JsonElement;
import com.google.gson.JsonNull;
import com.google.gson.Strictness;
import com.google.gson.common.MoreAsserts;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.io.Writer;
import java.util.Arrays;
import java.util.List;
import org.junit.Test;

@SuppressWarnings("resource")
public final class JsonTreeWriterTest {
  @Test
  public void testArray() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.beginArray();
    writer.value(1);
    writer.value(2);
    writer.value(3);
    writer.endArray();
    assertThat(writer.get().toString()).isEqualTo("[1,2,3]");
  }

  @Test
  public void testNestedArray() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.beginArray();
    writer.beginArray();
    writer.endArray();
    writer.beginArray();
    writer.beginArray();
    writer.endArray();
    writer.endArray();
    writer.endArray();
    assertThat(writer.get().toString()).isEqualTo("[[],[[]]]");
  }

  @Test
  public void testObject() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.beginObject();
    writer.name("A").value(1);
    writer.name("B").value(2);
    writer.endObject();
    assertThat(writer.get().toString()).isEqualTo("{\"A\":1,\"B\":2}");
  }

  @Test
  public void testNestedObject() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.beginObject();
    writer.name("A");
    writer.beginObject();
    writer.name("B");
    writer.beginObject();
    writer.endObject();
    writer.endObject();
    writer.name("C");
    writer.beginObject();
    writer.endObject();
    writer.endObject();
    assertThat(writer.get().toString()).isEqualTo("{\"A\":{\"B\":{}},\"C\":{}}");
  }

  @Test
  public void testWriteAfterClose() throws Exception {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.setStrictness(Strictness.LENIENT);
    writer.beginArray();
    writer.value("A");
    writer.endArray();
    writer.close();
    try {
      writer.beginArray();
      fail();
    } catch (IllegalStateException expected) {
    }
  }

  @Test
  public void testPrematureClose() throws Exception {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.setStrictness(Strictness.LENIENT);
    writer.beginArray();
    try {
      writer.close();
      fail();
    } catch (IOException expected) {
      assertThat(expected).hasMessageThat().isEqualTo("Incomplete document");
    }
  }

  @Test
  public void testSerializeNullsFalse() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.setSerializeNulls(false);
    writer.beginObject();
    writer.name("A");
    writer.nullValue();
    writer.endObject();
    assertThat(writer.get().toString()).isEqualTo("{}");
  }

  @Test
  public void testSerializeNullsTrue() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.setSerializeNulls(true);
    writer.beginObject();
    writer.name("A");
    writer.nullValue();
    writer.endObject();
    assertThat(writer.get().toString()).isEqualTo("{\"A\":null}");
  }

  @Test
  public void testEmptyWriter() {
    JsonTreeWriter writer = new JsonTreeWriter();
    assertThat(writer.get()).isEqualTo(JsonNull.INSTANCE);
  }

  @Test
  public void testBeginArray() throws Exception {
    JsonTreeWriter writer = new JsonTreeWriter();
    assertThat(writer.beginArray()).isEqualTo(writer);
  }

  @Test
  public void testBeginObject() throws Exception {
    JsonTreeWriter writer = new JsonTreeWriter();
    assertThat(writer.beginObject()).isEqualTo(writer);
  }

  @Test
  public void testValueString() throws Exception {
    JsonTreeWriter writer = new JsonTreeWriter();
    String n = "as";
    assertThat(writer.value(n)).isEqualTo(writer);
  }

  @Test
  public void testBoolValue() throws Exception {
    JsonTreeWriter writer = new JsonTreeWriter();
    boolean bool = true;
    assertThat(writer.value(bool)).isEqualTo(writer);
  }

  @Test
  public void testBoolMaisValue() throws Exception {
    JsonTreeWriter writer = new JsonTreeWriter();
    Boolean bool = true;
    assertThat(writer.value(bool)).isEqualTo(writer);
  }

  @Test
  public void testLenientNansAndInfinities() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.setStrictness(Strictness.LENIENT);
    writer.beginArray();
    writer.value(Float.NaN);
    writer.value(Float.NEGATIVE_INFINITY);
    writer.value(Float.POSITIVE_INFINITY);
    writer.value(Double.NaN);
    writer.value(Double.NEGATIVE_INFINITY);
    writer.value(Double.POSITIVE_INFINITY);
    writer.endArray();
    assertThat(writer.get().toString()).isEqualTo("[NaN,-Infinity,Infinity,NaN,-Infinity,Infinity]");
  }

  @Test
  public void testStrictNansAndInfinities() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.setStrictness(Strictness.LEGACY_STRICT);
    writer.beginArray();
    try {
      writer.value(Float.NaN);
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Float.NEGATIVE_INFINITY);
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Float.POSITIVE_INFINITY);
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Double.NaN);
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Double.NEGATIVE_INFINITY);
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Double.POSITIVE_INFINITY);
      fail();
    } catch (IllegalArgumentException expected) {
    }
  }

  @Test
  public void testStrictBoxedNansAndInfinities() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.setStrictness(Strictness.LEGACY_STRICT);
    writer.beginArray();
    try {
      writer.value(Float.valueOf(Float.NaN));
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Float.valueOf(Float.NEGATIVE_INFINITY));
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Float.valueOf(Float.POSITIVE_INFINITY));
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Double.valueOf(Double.NaN));
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Double.valueOf(Double.NEGATIVE_INFINITY));
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      writer.value(Double.valueOf(Double.POSITIVE_INFINITY));
      fail();
    } catch (IllegalArgumentException expected) {
    }
  }

  @Test
  public void testJsonValue() throws IOException {
    JsonTreeWriter writer = new JsonTreeWriter();
    writer.beginArray();
    try {
      writer.jsonValue("test");
      fail();
    } catch (UnsupportedOperationException expected) {
    }
  }

  /**
   * {@link JsonTreeWriter} effectively replaces the complete writing logic of {@link JsonWriter} to
   * create a {@link JsonElement} tree instead of writing to a {@link Writer}. Therefore all relevant
   * methods of {@code JsonWriter} must be overridden.
   */
  @Test
  public void testOverrides() {
    List<String> ignoredMethods = Arrays.asList(
        "setLenient(boolean)", "isLenient()",
        "setStrictness(com.google.gson.Strictness)", "getStrictness()",
        "setIndent(java.lang.String)",
        "setHtmlSafe(boolean)", "isHtmlSafe()",
        "setFormattingStyle(com.google.gson.FormattingStyle)", "getFormattingStyle()",
        "setSerializeNulls(boolean)", "getSerializeNulls()");
    MoreAsserts.assertOverridesMethods(JsonWriter.class, JsonTreeWriter.class, ignoredMethods);
  }
}
36:  public void testDefaultStrictness() throws IOException {
45:  public void testSetLenientTrue() throws IOException {
55:  public void testSetLenientFalse() throws IOException {
64:  public void testSetStrictness() throws IOException {
73:  public void testSetStrictnessNull() throws IOException {
81:  public void testTopLevelValueTypes() throws IOException {
114:  public void testInvalidTopLevelTypes() throws IOException {
117:    jsonWriter.name("hello"); // TODO: This should throw, see https://github.com/google/gson/issues/2407
121:    } catch (IllegalStateException expected) {
127:  public void testTwoNames() throws IOException {
131:    jsonWriter.name("a");
133:      jsonWriter.name("a");
135:    } catch (IllegalStateException expected) {
141:  public void testNameWithoutValue() throws IOException {
145:    jsonWriter.name("a");
149:    } catch (IllegalStateException expected) {
155:  public void testValueWithoutName() throws IOException {
162:    } catch (IllegalStateException expected) {
168:  public void testMultipleTopLevelValues() throws IOException {
173:    IllegalStateException expected = assertThrows(IllegalStateException.class, jsonWriter::beginArray);
178:  public void testMultipleTopLevelValuesStrict() throws IOException {
184:    IllegalStateException expected = assertThrows(IllegalStateException.class, jsonWriter::beginArray);
189:  public void testMultipleTopLevelValuesLenient() throws IOException {
202:  public void testBadNestingObject() throws IOException {
210:    } catch (IllegalStateException expected) {
216:  public void testBadNestingArray() throws IOException {
224:    } catch (IllegalStateException expected) {
230:  public void testNullName() throws IOException {
235:      jsonWriter.name(null);
242:  public void testNullStringValue() throws IOException {
246:    jsonWriter.name("a");
253:  public void testJsonValue() throws IOException {
257:    jsonWriter.name("a");
259:    jsonWriter.name("c");
266:  public void testNonFiniteFloats() throws IOException {
282:  public void testNonFiniteFloatsWhenStrict() throws IOException {
299:  public void testNonFiniteDoubles() throws IOException {
315:  public void testNonFiniteDoublesWhenStrict() throws IOException {
332:  public void testNonFiniteNumbers() throws IOException {
351:  public void testNonFiniteNumbersWhenStrict() throws IOException {
371:  public void testNonFiniteFloatsWhenLenient() throws IOException {
384:  public void testNonFiniteDoublesWhenLenient() throws IOException {
397:  public void testNonFiniteNumbersWhenLenient() throws IOException {
411:  public void testFloats() throws IOException {
440:  public void testDoubles() throws IOException {
467:  public void testLongs() throws IOException {
486:  public void testNumbers() throws IOException {
506:  public void testNumbersCustomClass() throws IOException {
540:  public void testMalformedNumbers() throws IOException {
580:  public void testBooleans() throws IOException {
591:  public void testBoxedBooleans() throws IOException {
603:  public void testNulls() throws IOException {
613:  public void testStrings() throws IOException {
657:  public void testUnicodeLineBreaksEscaped() throws IOException {
669:  public void testEmptyArray() throws IOException {
678:  public void testEmptyObject() throws IOException {
687:  public void testObjectsInArrays() throws IOException {
692:    jsonWriter.name("a").value(5);
693:    jsonWriter.name("b").value(false);
696:    jsonWriter.name("c").value(6);
697:    jsonWriter.name("d").value(true);
705:  public void testArraysInObjects() throws IOException {
709:    jsonWriter.name("a");
714:    jsonWriter.name("b");
725:  public void testDeepNestingArrays() throws IOException {
738:  public void testDeepNestingObjects() throws IOException {
743:      jsonWriter.name("a");
756:  public void testRepeatedName() throws IOException {
760:    jsonWriter.name("a").value(true);
761:    jsonWriter.name("a").value(false);
768:  public void testPrettyPrintObject() throws IOException {
774:    jsonWriter.name("a").value(true);
775:    jsonWriter.name("b").value(false);
776:    jsonWriter.name("c").value(5.0);
777:    jsonWriter.name("e").nullValue();
778:    jsonWriter.name("f").beginArray();
782:    jsonWriter.name("g").beginObject();
783:    jsonWriter.name("h").value(8.0);
784:    jsonWriter.name("i").value(9.0);
806:  public void testPrettyPrintArray() throws IOException {
817:    jsonWriter.name("a").value(6.0);
818:    jsonWriter.name("b").value(7.0);
844:  public void testClosedWriterThrowsOnStructure() throws IOException {
853:    } catch (IllegalStateException expected) {
858:    } catch (IllegalStateException expected) {
863:    } catch (IllegalStateException expected) {
868:    } catch (IllegalStateException expected) {
873:  public void testClosedWriterThrowsOnName() throws IOException {
880:      writer.name("a");
882:    } catch (IllegalStateException expected) {
887:  public void testClosedWriterThrowsOnValue() throws IOException {
896:    } catch (IllegalStateException expected) {
901:  public void testClosedWriterThrowsOnFlush() throws IOException {
910:    } catch (IllegalStateException expected) {
915:  public void testWriterCloseIsIdempotent() throws IOException {
925:  public void testSetGetFormattingStyle() throws IOException {
953:  public void testIndentOverwritesFormattingStyle() throws IOException {
961:    jsonWriter.name("a");
b3dce2dc Strict mode for JSON parsing, contributed by @marten-voorberg. (#2437)
481ac9b8 Use non-`null` `FormattingStyle`; configure space after separator (#2345)
cbad1aa7 Link to troubleshooting guide from exception messages (#2357)
19f54ee6 Fixes #776: Add settings for the kind of newline to use (#2231)
49b00d1a Port all Junit assert to Truth asserts (#2304)
1a2170b9 Port tests from JUnit 3 to JUnit 4 (#2294)
96ab171e Add explicit support for floats in JsonWriter. (#2130)
e2e851c9 Add LazilyParsedNumber default adapter (#2060)

~~~

**Solver note**

~~~
`JsonWriter.name` only records the name, while `JsonTreeWriter.name` already throws in this case. I'm checking the existing `testInvalidTopLevelTypes` TODO and the remaining state checks next.


~~~

#### 4. bash

~~~
cd /testbed && sed -n 17,34p gson/src/test/java/com/google/gson/stream/JsonWriterTest.java; sed -n 110,240p gson/src/test/java/com/google/gson/stream/JsonWriterTest.java; sed -n 870,925p gson/src/test/java/com/google/gson/stream/JsonWriterTest.java; echo =====; sed -n 715,860p gson/src/main/java/com/google/gson/stream/JsonWriter.java
~~~

**Result 4**

~~~
exit code 0, 0.3s
package com.google.gson.stream;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.assertThrows;
import static org.junit.Assert.fail;

import com.google.gson.FormattingStyle;
import com.google.gson.Strictness;
import com.google.gson.internal.LazilyParsedNumber;
import java.io.IOException;
import java.io.StringWriter;
import java.math.BigDecimal;
import java.math.BigInteger;
import org.junit.Test;

@SuppressWarnings("resource")
public final class JsonWriterTest {

    assertThat(string5.toString()).isEqualTo("\"a\"");
  }

  @Test
  public void testInvalidTopLevelTypes() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.name("hello"); // TODO: This should throw, see https://github.com/google/gson/issues/2407
    try {
      jsonWriter.value("world");
      fail();
    } catch (IllegalStateException expected) {
      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
    }
  }

  @Test
  public void testTwoNames() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.beginObject();
    jsonWriter.name("a");
    try {
      jsonWriter.name("a");
      fail();
    } catch (IllegalStateException expected) {
      assertThat(expected).hasMessageThat().isEqualTo("Already wrote a name, expecting a value.");
    }
  }

  @Test
  public void testNameWithoutValue() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.beginObject();
    jsonWriter.name("a");
    try {
      jsonWriter.endObject();
      fail();
    } catch (IllegalStateException expected) {
      assertThat(expected).hasMessageThat().isEqualTo("Dangling name: a");
    }
  }

  @Test
  public void testValueWithoutName() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.beginObject();
    try {
      jsonWriter.value(true);
      fail();
    } catch (IllegalStateException expected) {
      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
    }
  }

  @Test
  public void testMultipleTopLevelValues() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.beginArray().endArray();

    IllegalStateException expected = assertThrows(IllegalStateException.class, jsonWriter::beginArray);
    assertThat(expected).hasMessageThat().isEqualTo("JSON must have only one top-level value.");
  }

  @Test
  public void testMultipleTopLevelValuesStrict() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.setStrictness(Strictness.STRICT);
    jsonWriter.beginArray().endArray();

    IllegalStateException expected = assertThrows(IllegalStateException.class, jsonWriter::beginArray);
    assertThat(expected).hasMessageThat().isEqualTo("JSON must have only one top-level value.");
  }

  @Test
  public void testMultipleTopLevelValuesLenient() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter writer = new JsonWriter(stringWriter);
    writer.setStrictness(Strictness.LENIENT);
    writer.beginArray();
    writer.endArray();
    writer.beginArray();
    writer.endArray();
    writer.close();
    assertThat(stringWriter.toString()).isEqualTo("[][]");
  }

  @Test
  public void testBadNestingObject() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.beginArray();
    jsonWriter.beginObject();
    try {
      jsonWriter.endArray();
      fail();
    } catch (IllegalStateException expected) {
      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
    }
  }

  @Test
  public void testBadNestingArray() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.beginArray();
    jsonWriter.beginArray();
    try {
      jsonWriter.endObject();
      fail();
    } catch (IllegalStateException expected) {
      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
    }
  }

  @Test
  public void testNullName() throws IOException {
    StringWriter stringWriter = new StringWriter();
    JsonWriter jsonWriter = new JsonWriter(stringWriter);
    jsonWriter.beginObject();
    try {
      jsonWriter.name(null);
      fail();
    } catch (NullPointerException expected) {
    }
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
=====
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
    if (usesEmptyNewlineAndIndent) {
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
      out.write(formattedComma);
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
      if (strictness != Strictness.LENIENT) {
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
      out.append(formattedComma);
      newline();
      break;

    case DANGLING_NAME: // value for name
      out.append(formattedColon);
      replaceTop(NONEMPTY_OBJECT);
      break;

    default:
      throw new IllegalStateException("Nesting problem.");
    }
  }
}

~~~

#### 5. bash

~~~
cd /testbed && grep -rn "2407\|Nesting problem" --include=*.java --include=*.md . ; grep -rnE "\.name\(" --include=*.java . | grep -v "JsonWriterTest\|JsonTreeWriterTest" | head -60
~~~

**Result 5**

~~~
exit code 0, 0.2s
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:448:      throw new IllegalStateException("Nesting problem.");
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:782:      throw new IllegalStateException("Nesting problem.");
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:822:      throw new IllegalStateException("Nesting problem.");
./gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:117:    jsonWriter.name("hello"); // TODO: This should throw, see https://github.com/google/gson/issues/2407
./gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:122:      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
./gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:163:      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
./gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:211:      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
./gson/src/test/java/com/google/gson/stream/JsonWriterTest.java:225:      assertThat(expected).hasMessageThat().isEqualTo("Nesting problem.");
./metrics/src/main/java/com/google/gson/metrics/ParseBenchmark.java:116:    text = resourceToString(document.name() + ".json").toCharArray();
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:676:      out.name(YEAR);
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:678:      out.name(MONTH);
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:680:      out.name(DAY_OF_MONTH);
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:682:      out.name(HOUR_OF_DAY);
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:684:      out.name(MINUTE);
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:686:      out.name(SECOND);
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:852:          out.name(e.getKey());
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:894:          String name = constant.name();
./gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java:206:          out.name(String.valueOf(entry.getKey()));
./gson/src/main/java/com/google/gson/internal/bind/MapTypeAdapterFactory.java:237:          out.name(keyToString(keyElement));
./gson/src/main/java/com/google/gson/internal/bind/ReflectiveTypeAdapterFactory.java:203:        writer.name(name);
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:120: *     writer.name("id").value(message.getId());
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:121: *     writer.name("text").value(message.getText());
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:123: *       writer.name("geo");
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:126: *       writer.name("geo").nullValue();
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:128: *     writer.name("user");
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:135: *     writer.name("name").value(user.getName());
./gson/src/main/java/com/google/gson/stream/JsonWriter.java:136: *     writer.name("followers_count").value(user.getFollowersCount());
./gson/src/main/java/com/google/gson/annotations/JsonAdapter.java:47: *     out.name("name");
./gson/src/test/java/com/google/gson/GsonTest.java:280:    jsonWriter.name("test");
./gson/src/test/java/com/google/gson/GsonTest.java:282:    jsonWriter.name("<test2");
./gson/src/test/java/com/google/gson/GsonTest.java:307:    jsonWriter.name("test");
./gson/src/test/java/com/google/gson/GsonTest.java:309:    jsonWriter.name("<test2");
./gson/src/test/java/com/google/gson/functional/EnumTest.java:219:      return new JsonPrimitive("123" + src.name());
./gson/src/test/java/com/google/gson/functional/EnumWithObfuscatedTest.java:52:        Gender.class.getField(enumConstant.name());
./gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java:222:      out.name("name");
./gson/src/test/java/com/google/gson/functional/JsonAdapterAnnotationOnClassesTest.java:258:      out.value(value.name().toLowerCase(Locale.US));
./extras/src/main/java/com/google/gson/graph/GraphAdapterBuilder.java:135:                out.name(current.id);
./shrinker-test/src/main/java/com/example/ClassWithAdapter.java:28:      out.name("custom");

~~~

**Assistant**

~~~
The current test pins the buggy behaviour, and its TODO says so, so I'll replace it. Tests come first.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/stream/JsonWriterTest.java",
 "old": "  public void testInvalidTopLevelTypes() throws IOException {\n    StringWriter stringWriter = new StringWriter();\n    JsonWriter jsonWriter = new JsonWriter(stringWriter);\n    jsonWriter.name(\"hello\"); // TODO: This should throw, see https://github.com/google/gson/issues/2407\n    try {\n      jsonWriter.value(\"world\");\n      fail();\n    } catch (IllegalStateException expected) {\n      assertThat(expected).hasMessageThat().isEqualTo(\"Nesting problem.\");\n    }\n  }\n",
 "new": "  public void testNameAsTopLevelValue() throws IOException {\n    for (Strictness strictness : Strictness.values()) {\n      StringWriter stringWriter = new StringWriter();\n      JsonWriter jsonWriter = new JsonWriter(stringWriter);\n      jsonWriter.setStrictness(strictness);\n      assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"hello\"));\n\n      // The rejected name must not affect the writer state\n      jsonWriter.value(12);\n      assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"hello\"));\n      jsonWriter.close();\n      assertThat(stringWriter.toString()).isEqualTo(\"12\");\n\n      IllegalStateException e = assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"hello\"));\n      assertThat(e).hasMessageThat().isEqualTo(\"JsonWriter is closed.\");\n    }\n  }\n\n  @Test\n  public void testNameAfterTopLevelObject() throws IOException {\n    StringWriter stringWriter = new StringWriter();\n    JsonWriter jsonWriter = new JsonWriter(stringWriter);\n    jsonWriter.beginObject().endObject();\n    assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"a\"));\n    jsonWriter.close();\n    assertThat(stringWriter.toString()).isEqualTo(\"{}\");\n  }\n\n  @Test\n  public void testNameInArray() throws IOException {\n    StringWriter stringWriter = new StringWriter();\n    JsonWriter jsonWriter = new JsonWriter(stringWriter);\n\n    jsonWriter.beginArray();\n    assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"hello\"));\n\n    jsonWriter.value(12);\n    assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"hello\"));\n\n    // Array nested in object, and object nested in array\n    jsonWriter.beginObject().name(\"a\").beginArray();\n    assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"hello\"));\n    jsonWriter.endArray().name(\"b\").value(1).endObject();\n    assertThrows(IllegalStateException.class, () -> jsonWriter.name(\"hello\"));\n\n    jsonWriter.endArray();\n    jsonWriter.close();\n    assertThat(stringWriter.toString()).isEqualTo(\"[12,{\\\"a\\\":[],\\\"b\\\":1}]\");\n  }\n"
}
~~~

**Result 6**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/stream/JsonWriterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java",
 "old": "  @Test\n  public void testSerializeNullsFalse() ",
 "new": "  @Test\n  public void testNameAsTopLevelValue() throws IOException {\n    JsonTreeWriter writer = new JsonTreeWriter();\n    assertThrows(IllegalStateException.class, () -> writer.name(\"hello\"));\n\n    writer.value(12);\n    assertThrows(IllegalStateException.class, () -> writer.name(\"hello\"));\n    writer.close();\n\n    assertThrows(IllegalStateException.class, () -> writer.name(\"hello\"));\n  }\n\n  @Test\n  public void testNameInArray() throws IOException {\n    JsonTreeWriter writer = new JsonTreeWriter();\n\n    writer.beginArray();\n    assertThrows(IllegalStateException.class, () -> writer.name(\"hello\"));\n\n    writer.value(12);\n    assertThrows(IllegalStateException.class, () -> writer.name(\"hello\"));\n\n    writer.endArray();\n    assertThat(writer.get().toString()).isEqualTo(\"[12]\");\n  }\n\n  @Test\n  public void testTwoNames() throws IOException {\n    JsonTreeWriter writer = new JsonTreeWriter();\n    writer.beginObject();\n    writer.name(\"a\");\n    assertThrows(IllegalStateException.class, () -> writer.name(\"a\"));\n  }\n\n  @Test\n  public void testSerializeNullsFalse() "
}
~~~

**Result 7**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java",
 "old": "import static org.junit.Assert.fail;",
 "new": "import static org.junit.Assert.assertThrows;\nimport static org.junit.Assert.fail;"
}
~~~

**Result 8**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am -DfailIfNoTests=false -Dtest='JsonWriterTest,JsonTreeWriterTest' test 2>&1 | tail -50",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 57.0s
	at org.junit.Assert.assertThrows(Assert.java:981)
	at com.google.gson.stream.JsonWriterTest.testNameAfterTopLevelObject(JsonWriterTest.java:137)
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
[ERROR]   JsonWriterTest.testNameAfterTopLevelObject:137 expected java.lang.IllegalStateException to be thrown, but nothing was thrown
[ERROR]   JsonWriterTest.testNameAsTopLevelValue:119 expected java.lang.IllegalStateException to be thrown, but nothing was thrown
[ERROR]   JsonWriterTest.testNameInArray:148 expected java.lang.IllegalStateException to be thrown, but nothing was thrown
[ERROR] Tests run: 78, Failures: 3, Errors: 0, Skipped: 0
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
The three `JsonWriter` tests fail for the reason in the issue. The tree writer tests already pass. Next is the fix.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "    if (stackSize == 0) {\n      throw new IllegalStateException(\"JsonWriter is closed.\");\n    }\n    deferredName = name;",
 "new": "    int context = peek();\n    if (context != EMPTY_OBJECT && context != NONEMPTY_OBJECT) {\n      throw new IllegalStateException(\"Please begin an object before writing a name.\");\n    }\n    deferredName = name;"
}
~~~

**Result 10**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java",
 "old": "   * @param name the name of the forthcoming value. May not be {@code null}.\n   * @return this writer.\n",
 "new": "   * @param name the name of the forthcoming value. May not be {@code null}.\n   * @return this writer.\n   * @throws IllegalStateException if this writer is closed, is not currently inside a JSON object,\n   *     or if a name has already been written and its value is still expected.\n"
}
~~~

**Result 11**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonWriter.java (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && mvn -o -pl gson,extras -am test 2>&1 | grep -E \"Tests run:|ERROR|BUILD|WARN.*JsonWriter\" | tail -25; git status --short",
 "timeout_s": 1200
}
~~~

**Result 12**

~~~
exit code 0, 63.1s
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.google.gson.functional.JavaUtilConcurrentAtomicTest
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.functional.UncategorizedTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.functional.EnumWithObfuscatedTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.064 s -- in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.086 s -- in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.google.gson.JsonObjectAsMapTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.google.gson.JsonArrayAsListTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.CommentsTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.121 s -- in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1295, Failures: 0, Errors: 0, Skipped: 19
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.352 s -- in com.google.gson.typeadapters.UtcDateTypeAdapterTest
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s -- in com.google.gson.typeadapters.RuntimeTypeAdapterFactoryTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.google.gson.typeadapters.PostConstructAdapterFactoryTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in com.google.gson.graph.GraphAdapterBuilderTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.google.gson.interceptors.InterceptorTest
[INFO] Tests run: 37, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
 M gson/src/main/java/com/google/gson/stream/JsonWriter.java
 M gson/src/test/java/com/google/gson/internal/bind/JsonTreeWriterTest.java
 M gson/src/test/java/com/google/gson/stream/JsonWriterTest.java

~~~

**Assistant**

~~~
`JsonWriter.name` now throws an `IllegalStateException` straight away when the writer isn't inside a JSON object. The `gson` and `extras` test suites pass, including the tests I added or changed.

**Cause:** `JsonWriter.name` only stored the name and left the nesting check until the next value was written. A misplaced name was therefore accepted without complaint, and at the end of an array it was never reported at all.

**Fix (`JsonWriter.java`):** `name` now checks where the writer is before storing anything.
- **When it throws:** at the top level (before or after a value), inside an array, and after an object has been closed. The strictness setting makes no difference.
- **Message:** "Please begin an object before writing a name."
- **After a rejected call:** the writer stays usable, because nothing has been stored.
- **Unchanged:** the existing errors for a closed writer, two names in a row and a null name are the same as before.

I also added the exception to the method's Javadoc.

**`JsonTreeWriter`:** it already throws in these cases, so I left its code alone and added tests that confirm it.

**One existing test has to change:** `JsonWriterTest.testInvalidTopLevelTypes` called `name("hello")` at the top level and expected it to succeed. Its own TODO said the call should throw and linked to an issue (#2407). I replaced it with `testNameAsTopLevelValue`. Since test files are left out of the patch, the old version of that test will fail against this fix until it is updated.
~~~

Session completed.
