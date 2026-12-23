# google__gson-2337

Local evaluation result: resolved.

Submitted patch SHA-256: `1f5660bb56c7c8c53b7430160c14445e8d63f0b08fedcfe4eee04792362d8d21`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short && cd gson/src/main/java/com/google/gson/stream && grep -n "NumberFormatException\|syntaxError\|MalformedJson" *.java && grep -n "readEscapeCharacter" *.java && sed -n 1560,1680p JsonReader.java
~~~

**Result 1**

~~~
exit code 0, 0.2s
0adcdc80 Fail Maven build on warnings (#2335)
ef35a34a Enforce build using JDK >= 11 (#2333)
19983737 Bump japicmp-maven-plugin from 0.17.1 to 0.17.2 (#2331)
JsonReader.java:485:        throw syntaxError("Unterminated array");
JsonReader.java:500:          throw syntaxError("Unterminated object");
JsonReader.java:514:          throw syntaxError("Expected name");
JsonReader.java:522:          throw syntaxError("Expected name");
JsonReader.java:539:        throw syntaxError("Expected ':'");
JsonReader.java:573:        throw syntaxError("Unexpected value");
JsonReader.java:599:      throw syntaxError("Expected value");
JsonReader.java:893:   * @throws NumberFormatException if the next literal value cannot be parsed
JsonReader.java:895:   * @throws MalformedJsonException if the next literal value is NaN or Infinity
JsonReader.java:922:    double result = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
JsonReader.java:924:      throw new MalformedJsonException(
JsonReader.java:940:   * @throws NumberFormatException if the next literal value cannot be parsed
JsonReader.java:969:      } catch (NumberFormatException ignored) {
JsonReader.java:977:    double asDouble = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
JsonReader.java:980:      throw new NumberFormatException("Expected a long but was " + peekedString + locationString());
JsonReader.java:995:   * @throws NumberFormatException if any unicode escape sequences are
JsonReader.java:1044:        throw syntaxError("Unterminated string");
JsonReader.java:1132:    throw syntaxError("Unterminated string");
JsonReader.java:1173:   * @throws NumberFormatException if the next literal value cannot be parsed
JsonReader.java:1186:        throw new NumberFormatException("Expected an int but was " + peekedLong + locationString());
JsonReader.java:1207:      } catch (NumberFormatException ignored) {
JsonReader.java:1215:    double asDouble = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
JsonReader.java:1218:      throw new NumberFormatException("Expected an int but was " + peekedString + locationString());
JsonReader.java:1423:            throw syntaxError("Unterminated comment");
JsonReader.java:1465:      throw syntaxError("Use JsonReader.setLenient(true) to accept malformed JSON");
JsonReader.java:1590:   * @throws NumberFormatException if any unicode escape sequences are
JsonReader.java:1596:      throw syntaxError("Unterminated escape sequence");
JsonReader.java:1603:        throw syntaxError("Unterminated escape sequence");
JsonReader.java:1617:          throw new NumberFormatException("\\u" + new String(buffer, pos, 4));
JsonReader.java:1650:      throw syntaxError("Invalid escape sequence");
JsonReader.java:1658:  private IOException syntaxError(String message) throws IOException {
JsonReader.java:1659:    throw new MalformedJsonException(message + locationString());
MalformedJsonException.java:25:public final class MalformedJsonException extends IOException {
MalformedJsonException.java:28:  public MalformedJsonException(String msg) {
MalformedJsonException.java:32:  public MalformedJsonException(String msg, Throwable throwable) {
MalformedJsonException.java:36:  public MalformedJsonException(Throwable throwable) {
JsonReader.java:1027:          builder.append(readEscapeCharacter());
JsonReader.java:1122:          readEscapeCharacter();
JsonReader.java:1594:  private char readEscapeCharacter() throws IOException {
   * <i>after</i> a value has been consumed.
   */
  public String getPreviousPath() {
    return getPath(true);
  }

  /**
   * Returns a <a href="https://goessner.net/articles/JsonPath/">JSONPath</a>
   * in <i>dot-notation</i> to the next (or current) location in the JSON document:
   * <ul>
   *   <li>For JSON arrays the path points to the index of the next element (even
   *   if there are no further elements).</li>
   *   <li>For JSON objects the path points to the last property, or to the current
   *   property if its name has already been consumed.</li>
   * </ul>
   *
   * <p>This method can be useful to add additional context to exception messages
   * <i>before</i> a value is consumed, for example when the {@linkplain #peek() peeked}
   * token is unexpected.
   */
  public String getPath() {
    return getPath(false);
  }

  /**
   * Unescapes the character identified by the character or characters that
   * immediately follow a backslash. The backslash '\' should have already
   * been read. This supports both unicode escapes "u000A" and two-character
   * escapes "\n".
   *
   * @throws NumberFormatException if any unicode escape sequences are
   *     malformed.
   */
  @SuppressWarnings("fallthrough")
  private char readEscapeCharacter() throws IOException {
    if (pos == limit && !fillBuffer(1)) {
      throw syntaxError("Unterminated escape sequence");
    }

    char escaped = buffer[pos++];
    switch (escaped) {
    case 'u':
      if (pos + 4 > limit && !fillBuffer(4)) {
        throw syntaxError("Unterminated escape sequence");
      }
      // Equivalent to Integer.parseInt(stringPool.get(buffer, pos, 4), 16);
      int result = 0;
      for (int i = pos, end = i + 4; i < end; i++) {
        char c = buffer[i];
        result <<= 4;
        if (c >= '0' && c <= '9') {
          result += (c - '0');
        } else if (c >= 'a' && c <= 'f') {
          result += (c - 'a' + 10);
        } else if (c >= 'A' && c <= 'F') {
          result += (c - 'A' + 10);
        } else {
          throw new NumberFormatException("\\u" + new String(buffer, pos, 4));
        }
      }
      pos += 4;
      return (char) result;

    case 't':
      return '\t';

    case 'b':
      return '\b';

    case 'n':
      return '\n';

    case 'r':
      return '\r';

    case 'f':
      return '\f';

    case '\n':
      lineNumber++;
      lineStart = pos;
      // fall-through

    case '\'':
    case '"':
    case '\\':
    case '/':
      return escaped;
    default:
      // throw error when none of the above cases are matched
      throw syntaxError("Invalid escape sequence");
    }
  }

  /**
   * Throws a new IO exception with the given message and a context snippet
   * with this reader's content.
   */
  private IOException syntaxError(String message) throws IOException {
    throw new MalformedJsonException(message + locationString());
  }

  /**
   * Consumes the non-execute prefix if it exists.
   */
  private void consumeNonExecutePrefix() throws IOException {
    // fast forward through the leading whitespace
    nextNonWhitespace(true);
    pos--;

    if (pos + 5 > limit && !fillBuffer(5)) {
      return;
    }

    int p = pos;
    char[] buf = buffer;
    if(buf[p] != ')' || buf[p + 1] != ']' || buf[p + 2] != '}' || buf[p + 3] != '\'' || buf[p + 4] != '\n') {
      return; // not a security token!
    }

    // we consumed a security token!

~~~

#### 2. bash

~~~
cd /testbed && grep -rn "NumberFormatException\|\\\\\\\\u\|scape" gson/src/test/java --include=*.java | grep -v "^gson/src/test/java/com/google/gson/stream/JsonWriter" | head -80; grep -rn "NumberFormatException" --include=*.java --include=*.md . | grep -v /test/
~~~

**Result 2**

~~~
exit code 0, 0.2s
gson/src/test/java/com/google/gson/ToNumberPolicyTest.java:45:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/internal/bind/JsonElementReaderTest.java:304:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/internal/bind/JsonElementReaderTest.java:309:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/internal/bind/JsonElementReaderTest.java:314:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/MixedStreamTest.java:206:        .isEqualTo("[\"\\u003c\",\"\\u003e\",\"\\u0026\",\"\\u003d\",\"\\u0027\"]");
gson/src/test/java/com/google/gson/GsonTest.java:294:    assertThat(writer.toString()).isEqualTo("{\"\\u003ctest2\":true}");
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:321:        + "\"\\u0000\","
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:322:        + "\"\\u0019\","
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:323:        + "\"\\u20AC\""
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:352:    String json = "[\"\\u000g\"]";
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:358:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:364:    String json = "[\"\\u000";
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:520:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:526:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:658:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:690:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:703:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:733:    } catch (NumberFormatException e) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:753:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:783:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:789:  public void testQuotedNumberWithEscape() throws IOException {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:790:    JsonReader reader = new JsonReader(reader("[\"12\\u00334\"]"));
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:935:    } catch (NumberFormatException expected) {
gson/src/test/java/com/google/gson/stream/JsonReaderTest.java:1589:  public void testFailWithEscapedNewlineCharacter() throws IOException {
gson/src/test/java/com/google/gson/JsonArrayTest.java:166:    } catch (NumberFormatException e) {
gson/src/test/java/com/google/gson/JsonArrayTest.java:173:    } catch (NumberFormatException e) {
gson/src/test/java/com/google/gson/JsonArrayTest.java:194:    } catch (NumberFormatException e) {
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:109:      assertThat(e.getMessage()).isEqualTo("java.lang.NumberFormatException: Expected an int but was 2147483648 at line 1 column 11 path $");
gson/src/test/java/com/google/gson/functional/PrimitiveTest.java:157:      assertThat(e.getMessage()).isEqualTo("java.lang.NumberFormatException: Expected an int but was 2147483648 at line 1 column 11 path $");
gson/src/test/java/com/google/gson/functional/StringTest.java:60:  public void testEscapedCtrlNInStringSerialization() {
gson/src/test/java/com/google/gson/functional/StringTest.java:67:  public void testEscapedCtrlNInStringDeserialization() {
gson/src/test/java/com/google/gson/functional/StringTest.java:74:  public void testEscapedCtrlRInStringSerialization() {
gson/src/test/java/com/google/gson/functional/StringTest.java:81:  public void testEscapedCtrlRInStringDeserialization() {
gson/src/test/java/com/google/gson/functional/StringTest.java:88:  public void testEscapedBackslashInStringSerialization() {
gson/src/test/java/com/google/gson/functional/StringTest.java:95:  public void testEscapedBackslashInStringDeserialization() {
gson/src/test/java/com/google/gson/functional/StringTest.java:131:  public void testStringWithEscapedSlashDeserialization() {
gson/src/test/java/com/google/gson/functional/StringTest.java:145:    assertThat(json).isEqualTo("\"abc\\u003d\"");
gson/src/test/java/com/google/gson/functional/StringTest.java:157:    json = "'abc\\u003d'";
gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java:192:    String escapedFieldName = "@value\\\"_s$\\\\";
gson/src/test/java/com/google/gson/functional/NamingPolicyTest.java:193:    assertThat(json).isEqualTo("{\"" + escapedFieldName + "\":10}");
gson/src/test/java/com/google/gson/functional/InternationalizationTest.java:55:  public void testStringsWithUnicodeChineseCharactersEscapedDeserialization() {
gson/src/test/java/com/google/gson/functional/InternationalizationTest.java:56:    String actual = gson.fromJson("'\\u597d\\u597d\\u597d'", String.class);
gson/src/test/java/com/google/gson/functional/InternationalizationTest.java:77:  public void testSupplementaryUnicodeEscapedDeserialization() {
gson/src/test/java/com/google/gson/functional/InternationalizationTest.java:80:    String actual = gson.fromJson("\"\\uD83D\\uDE0A\"", String.class);
gson/src/test/java/com/google/gson/functional/EscapingTest.java:53:  public void testEscapeAllHtmlCharacters() {
gson/src/test/java/com/google/gson/functional/EscapingTest.java:61:    assertThat(gson.toJson(strings)).isEqualTo("[\"\\u003c\",\"\\u003e\",\"\\u003d\",\"\\u0026\",\"\\u0027\",\"\\\"\"]");
gson/src/test/java/com/google/gson/functional/EscapingTest.java:77:  public void testGsonAcceptsEscapedAndNonEscapedJsonDeserialization() {
gson/src/test/java/com/google/gson/functional/EscapingTest.java:78:    Gson escapeHtmlGson = new GsonBuilder().create();
gson/src/test/java/com/google/gson/functional/EscapingTest.java:79:    Gson noEscapeHtmlGson = new GsonBuilder().disableHtmlEscaping().create();
gson/src/test/java/com/google/gson/functional/EscapingTest.java:82:    String escapedJsonForm = escapeHtmlGson.toJson(target);
gson/src/test/java/com/google/gson/functional/EscapingTest.java:83:    String nonEscapedJsonForm = noEscapeHtmlGson.toJson(target);
gson/src/test/java/com/google/gson/functional/EscapingTest.java:84:    assertThat(escapedJsonForm.equals(nonEscapedJsonForm)).isFalse();
gson/src/test/java/com/google/gson/functional/EscapingTest.java:86:    assertThat(noEscapeHtmlGson.fromJson(escapedJsonForm, BagOfPrimitives.class)).isEqualTo(target);
gson/src/test/java/com/google/gson/functional/EscapingTest.java:87:    assertThat(escapeHtmlGson.fromJson(nonEscapedJsonForm, BagOfPrimitives.class)).isEqualTo(target);
gson/src/test/java/com/google/gson/functional/SecurityTest.java:74:    String json = JSON_NON_EXECUTABLE_PREFIX + "{stringValue:')]}\\u0027\\n'}";
gson/src/test/java/com/google/gson/functional/SecurityTest.java:87:    String json = JSON_NON_EXECUTABLE_PREFIX + "{intValue:2,stringValue:')]}\\u0027\\n'}";
gson/src/test/java/com/google/gson/JsonPrimitiveTest.java:154:    } catch (NumberFormatException expected) { }
gson/src/test/java/com/google/gson/JsonPrimitiveTest.java:263:    JsonPrimitive json = new JsonPrimitive("Some\nEscaped\nValue");
gson/src/test/java/com/google/gson/JsonPrimitiveTest.java:264:    assertThat(json.toString()).isEqualTo("\"Some\\nEscaped\\nValue\"");
./gson/src/main/java/com/google/gson/JsonElement.java:195:   * @throws NumberFormatException if the value contained is not a valid double.
./gson/src/main/java/com/google/gson/JsonElement.java:208:   * @throws NumberFormatException if the value contained is not a valid float.
./gson/src/main/java/com/google/gson/JsonElement.java:221:   * @throws NumberFormatException if the value contained is not a valid long.
./gson/src/main/java/com/google/gson/JsonElement.java:234:   * @throws NumberFormatException if the value contained is not a valid integer.
./gson/src/main/java/com/google/gson/JsonElement.java:247:   * @throws NumberFormatException if the value contained is not a valid byte.
./gson/src/main/java/com/google/gson/JsonElement.java:278:   * @throws NumberFormatException if this element is not a valid {@link BigDecimal}.
./gson/src/main/java/com/google/gson/JsonElement.java:292:   * @throws NumberFormatException if this element is not a valid {@link BigInteger}.
./gson/src/main/java/com/google/gson/JsonElement.java:306:   * @throws NumberFormatException if the value contained is not a valid short.
./gson/src/main/java/com/google/gson/JsonPrimitive.java:126:   * lead to a {@link NumberFormatException}).
./gson/src/main/java/com/google/gson/JsonPrimitive.java:163:   * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/JsonPrimitive.java:171:   * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/JsonPrimitive.java:179:   * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/JsonPrimitive.java:191:   * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/JsonPrimitive.java:202:   * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/JsonPrimitive.java:210:   * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/JsonPrimitive.java:218:  * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/JsonPrimitive.java:226:   * @throws NumberFormatException {@inheritDoc}
./gson/src/main/java/com/google/gson/ToNumberPolicy.java:70:      } catch (NumberFormatException longE) {
./gson/src/main/java/com/google/gson/ToNumberPolicy.java:77:        } catch (NumberFormatException doubleE) {
./gson/src/main/java/com/google/gson/ToNumberPolicy.java:93:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/LazilyParsedNumber.java:42:    } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/LazilyParsedNumber.java:45:      } catch (NumberFormatException nfe) {
./gson/src/main/java/com/google/gson/internal/LazilyParsedNumber.java:55:    } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:186:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:219:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:250:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:270:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:300:          } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:332:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:438:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:457:      } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:285:        } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:319:     * @throws NumberFormatException if the value is not a number
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:321:    private static int parseInt(String value, int beginIndex, int endIndex) throws NumberFormatException {
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:323:            throw new NumberFormatException(value);
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:332:                throw new NumberFormatException("Invalid number: " + value.substring(beginIndex, endIndex));
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:339:                throw new NumberFormatException("Invalid number: " + value.substring(beginIndex, endIndex));
./gson/src/main/java/com/google/gson/internal/JavaVersion.java:55:    } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/JavaVersion.java:72:    } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/internal/Streams.java:64:    } catch (NumberFormatException e) {
./gson/src/main/java/com/google/gson/stream/JsonReader.java:893:   * @throws NumberFormatException if the next literal value cannot be parsed
./gson/src/main/java/com/google/gson/stream/JsonReader.java:922:    double result = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
./gson/src/main/java/com/google/gson/stream/JsonReader.java:940:   * @throws NumberFormatException if the next literal value cannot be parsed
./gson/src/main/java/com/google/gson/stream/JsonReader.java:969:      } catch (NumberFormatException ignored) {
./gson/src/main/java/com/google/gson/stream/JsonReader.java:977:    double asDouble = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
./gson/src/main/java/com/google/gson/stream/JsonReader.java:980:      throw new NumberFormatException("Expected a long but was " + peekedString + locationString());
./gson/src/main/java/com/google/gson/stream/JsonReader.java:995:   * @throws NumberFormatException if any unicode escape sequences are
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1173:   * @throws NumberFormatException if the next literal value cannot be parsed
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1186:        throw new NumberFormatException("Expected an int but was " + peekedLong + locationString());
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1207:      } catch (NumberFormatException ignored) {
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1215:    double asDouble = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1218:      throw new NumberFormatException("Expected an int but was " + peekedString + locationString());
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1590:   * @throws NumberFormatException if any unicode escape sequences are
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1617:          throw new NumberFormatException("\\u" + new String(buffer, pos, 4));
./gson/src/main/java/com/google/gson/JsonParser.java:80:    } catch (NumberFormatException e) {
./extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:227:    } catch (NumberFormatException e) {
./extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:255:   * @throws NumberFormatException if the value is not a number
./extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:257:  private static int parseInt(String value, int beginIndex, int endIndex) throws NumberFormatException {
./extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:259:      throw new NumberFormatException(value);
./extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:268:        throw new NumberFormatException("Invalid number: " + value);
./extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:275:        throw new NumberFormatException("Invalid number: " + value);

~~~

#### 3. bash

~~~
cd /testbed && sed -n 885,1050p gson/src/main/java/com/google/gson/stream/JsonReader.java; sed -n 1165,1235p gson/src/main/java/com/google/gson/stream/JsonReader.java; sed -n 640,700p gson/src/main/java/com/google/gson/stream/JsonReader.java; cat gson/src/main/java/com/google/gson/stream/MalformedJsonException.java | sed -n 17,45p
~~~

**Result 3**

~~~
exit code 0, 0.2s
  }

  /**
   * Returns the {@link JsonToken#NUMBER double} value of the next token,
   * consuming it. If the next token is a string, this method will attempt to
   * parse it as a double using {@link Double#parseDouble(String)}.
   *
   * @throws IllegalStateException if the next token is not a literal value.
   * @throws NumberFormatException if the next literal value cannot be parsed
   *     as a double.
   * @throws MalformedJsonException if the next literal value is NaN or Infinity
   *     and this reader is not {@link #setLenient(boolean) lenient}.
   */
  public double nextDouble() throws IOException {
    int p = peeked;
    if (p == PEEKED_NONE) {
      p = doPeek();
    }

    if (p == PEEKED_LONG) {
      peeked = PEEKED_NONE;
      pathIndices[stackSize - 1]++;
      return (double) peekedLong;
    }

    if (p == PEEKED_NUMBER) {
      peekedString = new String(buffer, pos, peekedNumberLength);
      pos += peekedNumberLength;
    } else if (p == PEEKED_SINGLE_QUOTED || p == PEEKED_DOUBLE_QUOTED) {
      peekedString = nextQuotedValue(p == PEEKED_SINGLE_QUOTED ? '\'' : '"');
    } else if (p == PEEKED_UNQUOTED) {
      peekedString = nextUnquotedValue();
    } else if (p != PEEKED_BUFFERED) {
      throw new IllegalStateException("Expected a double but was " + peek() + locationString());
    }

    peeked = PEEKED_BUFFERED;
    double result = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
    if (!lenient && (Double.isNaN(result) || Double.isInfinite(result))) {
      throw new MalformedJsonException(
          "JSON forbids NaN and infinities: " + result + locationString());
    }
    peekedString = null;
    peeked = PEEKED_NONE;
    pathIndices[stackSize - 1]++;
    return result;
  }

  /**
   * Returns the {@link JsonToken#NUMBER long} value of the next token,
   * consuming it. If the next token is a string, this method will attempt to
   * parse it as a long. If the next token's numeric value cannot be exactly
   * represented by a Java {@code long}, this method throws.
   *
   * @throws IllegalStateException if the next token is not a literal value.
   * @throws NumberFormatException if the next literal value cannot be parsed
   *     as a number, or exactly represented as a long.
   */
  public long nextLong() throws IOException {
    int p = peeked;
    if (p == PEEKED_NONE) {
      p = doPeek();
    }

    if (p == PEEKED_LONG) {
      peeked = PEEKED_NONE;
      pathIndices[stackSize - 1]++;
      return peekedLong;
    }

    if (p == PEEKED_NUMBER) {
      peekedString = new String(buffer, pos, peekedNumberLength);
      pos += peekedNumberLength;
    } else if (p == PEEKED_SINGLE_QUOTED || p == PEEKED_DOUBLE_QUOTED || p == PEEKED_UNQUOTED) {
      if (p == PEEKED_UNQUOTED) {
        peekedString = nextUnquotedValue();
      } else {
        peekedString = nextQuotedValue(p == PEEKED_SINGLE_QUOTED ? '\'' : '"');
      }
      try {
        long result = Long.parseLong(peekedString);
        peeked = PEEKED_NONE;
        pathIndices[stackSize - 1]++;
        return result;
      } catch (NumberFormatException ignored) {
        // Fall back to parse as a double below.
      }
    } else {
      throw new IllegalStateException("Expected a long but was " + peek() + locationString());
    }

    peeked = PEEKED_BUFFERED;
    double asDouble = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
    long result = (long) asDouble;
    if (result != asDouble) { // Make sure no precision was lost casting to 'long'.
      throw new NumberFormatException("Expected a long but was " + peekedString + locationString());
    }
    peekedString = null;
    peeked = PEEKED_NONE;
    pathIndices[stackSize - 1]++;
    return result;
  }

  /**
   * Returns the string up to but not including {@code quote}, unescaping any
   * character escape sequences encountered along the way. The opening quote
   * should have already been read. This consumes the closing quote, but does
   * not include it in the returned string.
   *
   * @param quote either ' or ".
   * @throws NumberFormatException if any unicode escape sequences are
   *     malformed.
   */
  private String nextQuotedValue(char quote) throws IOException {
    // Like nextNonWhitespace, this uses locals 'p' and 'l' to save inner-loop field access.
    char[] buffer = this.buffer;
    StringBuilder builder = null;
    while (true) {
      int p = pos;
      int l = limit;
      /* the index of the first character not yet appended to the builder. */
      int start = p;
      while (p < l) {
        int c = buffer[p++];

        if (c == quote) {
          pos = p;
          int len = p - start - 1;
          if (builder == null) {
            return new String(buffer, start, len);
          } else {
            builder.append(buffer, start, len);
            return builder.toString();
          }
        } else if (c == '\\') {
          pos = p;
          int len = p - start - 1;
          if (builder == null) {
            int estimatedLength = (len + 1) * 2;
            builder = new StringBuilder(Math.max(estimatedLength, 16));
          }
          builder.append(buffer, start, len);
          builder.append(readEscapeCharacter());
          p = pos;
          l = limit;
          start = p;
        } else if (c == '\n') {
          lineNumber++;
          lineStart = p;
        }
      }

      if (builder == null) {
        int estimatedLength = (p - start) * 2;
        builder = new StringBuilder(Math.max(estimatedLength, 16));
      }
      builder.append(buffer, start, p - start);
      pos = p;
      if (!fillBuffer(1)) {
        throw syntaxError("Unterminated string");
      }
    }
  }

  /**
   * Returns an unquoted value as a string.

  /**
   * Returns the {@link JsonToken#NUMBER int} value of the next token,
   * consuming it. If the next token is a string, this method will attempt to
   * parse it as an int. If the next token's numeric value cannot be exactly
   * represented by a Java {@code int}, this method throws.
   *
   * @throws IllegalStateException if the next token is not a literal value.
   * @throws NumberFormatException if the next literal value cannot be parsed
   *     as a number, or exactly represented as an int.
   */
  public int nextInt() throws IOException {
    int p = peeked;
    if (p == PEEKED_NONE) {
      p = doPeek();
    }

    int result;
    if (p == PEEKED_LONG) {
      result = (int) peekedLong;
      if (peekedLong != result) { // Make sure no precision was lost casting to 'int'.
        throw new NumberFormatException("Expected an int but was " + peekedLong + locationString());
      }
      peeked = PEEKED_NONE;
      pathIndices[stackSize - 1]++;
      return result;
    }

    if (p == PEEKED_NUMBER) {
      peekedString = new String(buffer, pos, peekedNumberLength);
      pos += peekedNumberLength;
    } else if (p == PEEKED_SINGLE_QUOTED || p == PEEKED_DOUBLE_QUOTED || p == PEEKED_UNQUOTED) {
      if (p == PEEKED_UNQUOTED) {
        peekedString = nextUnquotedValue();
      } else {
        peekedString = nextQuotedValue(p == PEEKED_SINGLE_QUOTED ? '\'' : '"');
      }
      try {
        result = Integer.parseInt(peekedString);
        peeked = PEEKED_NONE;
        pathIndices[stackSize - 1]++;
        return result;
      } catch (NumberFormatException ignored) {
        // Fall back to parse as a double below.
      }
    } else {
      throw new IllegalStateException("Expected an int but was " + peek() + locationString());
    }

    peeked = PEEKED_BUFFERED;
    double asDouble = Double.parseDouble(peekedString); // don't catch this NumberFormatException.
    result = (int) asDouble;
    if (result != asDouble) { // Make sure no precision was lost casting to 'int'.
      throw new NumberFormatException("Expected an int but was " + peekedString + locationString());
    }
    peekedString = null;
    peeked = PEEKED_NONE;
    pathIndices[stackSize - 1]++;
    return result;
  }

  /**
   * Closes this JSON reader and the underlying {@link Reader}.
   */
  @Override public void close() throws IOException {
    peeked = PEEKED_NONE;
    stack[0] = JsonScope.CLOSED;
    stackSize = 1;
    in.close();
  }

    if ((pos + length < limit || fillBuffer(length + 1))
        && isLiteral(buffer[pos + length])) {
      return PEEKED_NONE; // Don't match trues, falsey or nullsoft!
    }

    // We've found the keyword followed either by EOF or by a non-literal character.
    pos += length;
    return peeked = peeking;
  }

  private int peekNumber() throws IOException {
    // Like nextNonWhitespace, this uses locals 'p' and 'l' to save inner-loop field access.
    char[] buffer = this.buffer;
    int p = pos;
    int l = limit;

    long value = 0; // Negative to accommodate Long.MIN_VALUE more easily.
    boolean negative = false;
    boolean fitsInLong = true;
    int last = NUMBER_CHAR_NONE;

    int i = 0;

    charactersOfNumber:
    for (; true; i++) {
      if (p + i == l) {
        if (i == buffer.length) {
          // Though this looks like a well-formed number, it's too long to continue reading. Give up
          // and let the application handle this as an unquoted literal.
          return PEEKED_NONE;
        }
        if (!fillBuffer(i + 1)) {
          break;
        }
        p = pos;
        l = limit;
      }

      char c = buffer[p + i];
      switch (c) {
      case '-':
        if (last == NUMBER_CHAR_NONE) {
          negative = true;
          last = NUMBER_CHAR_SIGN;
          continue;
        } else if (last == NUMBER_CHAR_EXP_E) {
          last = NUMBER_CHAR_EXP_SIGN;
          continue;
        }
        return PEEKED_NONE;

      case '+':
        if (last == NUMBER_CHAR_EXP_E) {
          last = NUMBER_CHAR_EXP_SIGN;
          continue;
        }
        return PEEKED_NONE;

      case 'e':
      case 'E':
        if (last == NUMBER_CHAR_DIGIT || last == NUMBER_CHAR_FRACTION_DIGIT) {
package com.google.gson.stream;

import java.io.IOException;

/**
 * Thrown when a reader encounters malformed JSON. Some syntax errors can be
 * ignored by calling {@link JsonReader#setLenient(boolean)}.
 */
public final class MalformedJsonException extends IOException {
  private static final long serialVersionUID = 1L;

  public MalformedJsonException(String msg) {
    super(msg);
  }

  public MalformedJsonException(String msg, Throwable throwable) {
    super(msg, throwable);
  }

  public MalformedJsonException(Throwable throwable) {
    super(throwable);
  }
}

~~~

#### 4. bash

~~~
cd /testbed && T=gson/src/test/java/com/google/gson/stream/JsonReaderTest.java; sed -n 17,60p $T; sed -n 310,415p $T; sed -n 1555,1660p $T; sed -n 1660,1960p $T | grep -n "void test\|testFail" ; cat gson/src/test/java/com/google/gson/JsonParserTest.java | sed -n 17,110p; grep -rn "Unterminated escape\|Invalid escape" --include=*.java --include=*.md . ; git log --oneline -5 -- $T
~~~

**Result 4**

~~~
exit code 0, 0.3s
package com.google.gson.stream;

import static com.google.gson.stream.JsonToken.BEGIN_ARRAY;
import static com.google.gson.stream.JsonToken.BEGIN_OBJECT;
import static com.google.gson.stream.JsonToken.BOOLEAN;
import static com.google.gson.stream.JsonToken.END_ARRAY;
import static com.google.gson.stream.JsonToken.END_OBJECT;
import static com.google.gson.stream.JsonToken.NAME;
import static com.google.gson.stream.JsonToken.NULL;
import static com.google.gson.stream.JsonToken.NUMBER;
import static com.google.gson.stream.JsonToken.STRING;
import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import java.io.EOFException;
import java.io.IOException;
import java.io.Reader;
import java.io.StringReader;
import java.util.Arrays;
import org.junit.Ignore;
import org.junit.Test;

@SuppressWarnings("resource")
public final class JsonReaderTest {
  @Test
  public void testReadArray() throws IOException {
    JsonReader reader = new JsonReader(reader("[true, true]"));
    reader.beginArray();
    assertThat(reader.nextBoolean()).isTrue();
    assertThat(reader.nextBoolean()).isTrue();
    reader.endArray();
    assertThat(reader.peek()).isEqualTo(JsonToken.END_DOCUMENT);
  }

  @Test
  public void testReadEmptyArray() throws IOException {
    JsonReader reader = new JsonReader(reader("[]"));
    reader.beginArray();
    assertThat(reader.hasNext()).isFalse();
    reader.endArray();
    assertThat(reader.peek()).isEqualTo(JsonToken.END_DOCUMENT);
  }

  @Test
        + "\"\\b\","
        + "\"\\f\","
        + "\"\\n\","
        + "\"\\r\","
        + "\"\\t\","
        + "\" \","
        + "\"\\\\\","
        + "\"{\","
        + "\"}\","
        + "\"[\","
        + "\"]\","
        + "\"\\u0000\","
        + "\"\\u0019\","
        + "\"\\u20AC\""
        + "]";
    JsonReader reader = new JsonReader(reader(json));
    reader.beginArray();
    assertThat(reader.nextString()).isEqualTo("a");
    assertThat(reader.nextString()).isEqualTo("a\"");
    assertThat(reader.nextString()).isEqualTo("\"");
    assertThat(reader.nextString()).isEqualTo(":");
    assertThat(reader.nextString()).isEqualTo(",");
    assertThat(reader.nextString()).isEqualTo("\b");
    assertThat(reader.nextString()).isEqualTo("\f");
    assertThat(reader.nextString()).isEqualTo("\n");
    assertThat(reader.nextString()).isEqualTo("\r");
    assertThat(reader.nextString()).isEqualTo("\t");
    assertThat(reader.nextString()).isEqualTo(" ");
    assertThat(reader.nextString()).isEqualTo("\\");
    assertThat(reader.nextString()).isEqualTo("{");
    assertThat(reader.nextString()).isEqualTo("}");
    assertThat(reader.nextString()).isEqualTo("[");
    assertThat(reader.nextString()).isEqualTo("]");
    assertThat(reader.nextString()).isEqualTo("\0");
    assertThat(reader.nextString()).isEqualTo("\u0019");
    assertThat(reader.nextString()).isEqualTo("\u20AC");
    reader.endArray();
    assertThat(reader.peek()).isEqualTo(JsonToken.END_DOCUMENT);
  }

  @Test
  public void testUnescapingInvalidCharacters() throws IOException {
    String json = "[\"\\u000g\"]";
    JsonReader reader = new JsonReader(reader(json));
    reader.beginArray();
    try {
      reader.nextString();
      fail();
    } catch (NumberFormatException expected) {
    }
  }

  @Test
  public void testUnescapingTruncatedCharacters() throws IOException {
    String json = "[\"\\u000";
    JsonReader reader = new JsonReader(reader(json));
    reader.beginArray();
    try {
      reader.nextString();
      fail();
    } catch (IOException expected) {
    }
  }

  @Test
  public void testUnescapingTruncatedSequence() throws IOException {
    String json = "[\"\\";
    JsonReader reader = new JsonReader(reader(json));
    reader.beginArray();
    try {
      reader.nextString();
      fail();
    } catch (IOException expected) {
    }
  }

  @Test
  public void testIntegersWithFractionalPartSpecified() throws IOException {
    JsonReader reader = new JsonReader(reader("[1.0,1.0,1.0]"));
    reader.beginArray();
    assertThat(reader.nextDouble()).isEqualTo(1.0);
    assertThat(reader.nextInt()).isEqualTo(1);
    assertThat(reader.nextLong()).isEqualTo(1L);
  }

  @Test
  public void testDoubles() throws IOException {
    String json = "[-0.0,"
        + "1.0,"
        + "1.7976931348623157E308,"
        + "4.9E-324,"
        + "0.0,"
        + "0.00,"
        + "-0.5,"
        + "2.2250738585072014E-308,"
        + "3.141592653589793,"
        + "2.718281828459045,"
        + "0,"
        + "0.01,"
        + "0e0,"
        + "1e+0,"
        + "1e-0,"
        + "1e0000," // leading 0 is allowed for exponent
        + "1e00001,"
        + "1e+1]";
    JsonReader reader = new JsonReader(reader(json));
    testFailWithPosition("Expected value at line 6 column 5 path $[1]",
        "[\n\n" + spaces + "\n\n\n\"a\",}]");
  }

  @Test
  public void testFailWithPositionOverSlashSlashEndOfLineComment() throws IOException {
    testFailWithPosition("Expected value at line 5 column 6 path $[1]",
        "\n// foo\n\n//bar\r\n[\"a\",}");
  }

  @Test
  public void testFailWithPositionOverHashEndOfLineComment() throws IOException {
    testFailWithPosition("Expected value at line 5 column 6 path $[1]",
        "\n# foo\n\n#bar\r\n[\"a\",}");
  }

  @Test
  public void testFailWithPositionOverCStyleComment() throws IOException {
    testFailWithPosition("Expected value at line 6 column 12 path $[1]",
        "\n\n/* foo\n*\n*\r\nbar */[\"a\",}");
  }

  @Test
  public void testFailWithPositionOverQuotedString() throws IOException {
    testFailWithPosition("Expected value at line 5 column 3 path $[1]",
        "[\"foo\nbar\r\nbaz\n\",\n  }");
  }

  @Test
  public void testFailWithPositionOverUnquotedString() throws IOException {
    testFailWithPosition("Expected value at line 5 column 2 path $[1]", "[\n\nabcd\n\n,}");
  }

  @Test
  public void testFailWithEscapedNewlineCharacter() throws IOException {
    testFailWithPosition("Expected value at line 5 column 3 path $[1]", "[\n\n\"\\\n\n\",}");
  }

  @Test
  public void testFailWithPositionIsOffsetByBom() throws IOException {
    testFailWithPosition("Expected value at line 1 column 6 path $[1]",
        "\ufeff[\"a\",}]");
  }

  private void testFailWithPosition(String message, String json) throws IOException {
    // Validate that it works reading the string normally.
    JsonReader reader1 = new JsonReader(reader(json));
    reader1.setLenient(true);
    reader1.beginArray();
    reader1.nextString();
    try {
      reader1.peek();
      fail();
    } catch (IOException expected) {
      assertThat(expected.getMessage()).isEqualTo(message);
    }

    // Also validate that it works when skipping.
    JsonReader reader2 = new JsonReader(reader(json));
    reader2.setLenient(true);
    reader2.beginArray();
    reader2.skipValue();
    try {
      reader2.peek();
      fail();
    } catch (IOException expected) {
      assertThat(expected.getMessage()).isEqualTo(message);
    }
  }

  @Test
  public void testFailWithPositionDeepPath() throws IOException {
    JsonReader reader = new JsonReader(reader("[1,{\"a\":[2,3,}"));
    reader.beginArray();
    reader.nextInt();
    reader.beginObject();
    reader.nextName();
    reader.beginArray();
    reader.nextInt();
    reader.nextInt();
    try {
      reader.peek();
      fail();
    } catch (IOException expected) {
      assertThat(expected.getMessage()).isEqualTo("Expected value at line 1 column 14 path $[1].a[2]");
    }
  }

  @Test
  public void testStrictVeryLongNumber() throws IOException {
    JsonReader reader = new JsonReader(reader("[0." + repeat('9', 8192) + "]"));
    reader.beginArray();
    try {
      assertThat(reader.nextDouble()).isEqualTo(1d);
      fail();
    } catch (MalformedJsonException expected) {
    }
  }

  @Test
  public void testLenientVeryLongNumber() throws IOException {
    JsonReader reader = new JsonReader(reader("[0." + repeat('9', 8192) + "]"));
    reader.setLenient(true);
    reader.beginArray();
    assertThat(reader.peek()).isEqualTo(JsonToken.STRING);
    assertThat(reader.nextDouble()).isEqualTo(1d);
7:  public void testVeryLongUnquotedLiteral() throws IOException {
17:  public void testDeeplyNestedArrays() throws IOException {
33:  public void testDeeplyNestedObjects() throws IOException {
57:  public void testStringEndingInSlash() throws IOException {
68:  public void testDocumentWithCommentEndingInSlash() throws IOException {
79:  public void testStringWithLeadingSlash() throws IOException {
90:  public void testUnterminatedObject() throws IOException {
104:  public void testVeryLongQuotedString() throws IOException {
116:  public void testVeryLongUnquotedString() throws IOException {
129:  public void testVeryLongUnterminatedString() throws IOException {
146:  public void testSkipVeryLongUnquotedString() throws IOException {
155:  public void testSkipTopLevelUnquotedString() throws IOException {
163:  public void testSkipVeryLongQuotedString() throws IOException {
171:  public void testSkipTopLevelQuotedString() throws IOException {
179:  public void testStringAsNumberWithTruncatedExponent() throws IOException {
187:  public void testStringAsNumberWithDigitAndNonDigitExponent() throws IOException {
195:  public void testStringAsNumberWithNonDigitExponent() throws IOException {
203:  public void testEmptyStringName() throws IOException {
218:  public void testStrictExtraCommasInMaps() throws IOException {
231:  public void testLenientExtraCommasInMaps() throws IOException {
251:  public void testMalformedDocuments() throws IOException {
298:  public void testUnterminatedStringFailure() throws IOException {
package com.google.gson;

import static com.google.common.truth.Truth.assertThat;
import static org.junit.Assert.fail;

import com.google.gson.common.TestTypes.BagOfPrimitives;
import com.google.gson.internal.Streams;
import com.google.gson.stream.JsonReader;
import java.io.CharArrayReader;
import java.io.CharArrayWriter;
import java.io.IOException;
import java.io.StringReader;
import org.junit.Test;

/**
 * Unit test for {@link JsonParser}
 *
 * @author Inderjeet Singh
 */
public class JsonParserTest {

  @Test
  public void testParseInvalidJson() {
    try {
      JsonParser.parseString("[[]");
      fail();
    } catch (JsonSyntaxException expected) { }
  }

  @Test
  public void testParseUnquotedStringArrayFails() {
    JsonElement element = JsonParser.parseString("[a,b,c]");
    assertThat(element.getAsJsonArray().get(0).getAsString()).isEqualTo("a");
    assertThat(element.getAsJsonArray().get(1).getAsString()).isEqualTo("b");
    assertThat(element.getAsJsonArray().get(2).getAsString()).isEqualTo("c");
    assertThat(element.getAsJsonArray()).hasSize(3);
  }

  @Test
  public void testParseString() {
    String json = "{a:10,b:'c'}";
    JsonElement e = JsonParser.parseString(json);
    assertThat(e.isJsonObject()).isTrue();
    assertThat(e.getAsJsonObject().get("a").getAsInt()).isEqualTo(10);
    assertThat(e.getAsJsonObject().get("b").getAsString()).isEqualTo("c");
  }

  @Test
  public void testParseEmptyString() {
    JsonElement e = JsonParser.parseString("\"   \"");
    assertThat(e.isJsonPrimitive()).isTrue();
    assertThat(e.getAsString()).isEqualTo("   ");
  }

  @Test
  public void testParseEmptyWhitespaceInput() {
    JsonElement e = JsonParser.parseString("     ");
    assertThat(e.isJsonNull()).isTrue();
  }

  @Test
  public void testParseUnquotedSingleWordStringFails() {
    assertThat(JsonParser.parseString("Test").getAsString()).isEqualTo("Test");
  }

  @Test
  public void testParseUnquotedMultiWordStringFails() {
    String unquotedSentence = "Test is a test..blah blah";
    try {
      JsonParser.parseString(unquotedSentence);
      fail();
    } catch (JsonSyntaxException expected) { }
  }

  @Test
  public void testParseMixedArray() {
    String json = "[{},13,\"stringValue\"]";
    JsonElement e = JsonParser.parseString(json);
    assertThat(e.isJsonArray()).isTrue();

    JsonArray  array = e.getAsJsonArray();
    assertThat(array.get(0).toString()).isEqualTo("{}");
    assertThat(array.get(1).getAsInt()).isEqualTo(13);
    assertThat(array.get(2).getAsString()).isEqualTo("stringValue");
  }

  private static String repeat(String s, int times) {
    StringBuilder stringBuilder = new StringBuilder(s.length() * times);
    for (int i = 0; i < times; i++) {
      stringBuilder.append(s);
    }
    return stringBuilder.toString();
  }

./gson/src/main/java/com/google/gson/stream/JsonReader.java:1596:      throw syntaxError("Unterminated escape sequence");
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1603:        throw syntaxError("Unterminated escape sequence");
./gson/src/main/java/com/google/gson/stream/JsonReader.java:1650:      throw syntaxError("Invalid escape sequence");
dc20b756 Fix error prone warns (#2320)
9f26679e Adds Error Prone to the `maven-compiler-plugin` (#2308)
49b00d1a Port all Junit assert to Truth asserts (#2304)
1a2170b9 Port tests from JUnit 3 to JUnit 4 (#2294)
52697016 Improve `JsonReader.skipValue()` (#2062)

~~~

**Solver note**

~~~
The existing `testUnescapingInvalidCharacters` test expects the old exception, which conflicts with this issue. I'm writing new tests first for every method that reads quoted text, plus the `Gson` and `JsonParser` entry points.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/stream/JsonReaderTest.java",
 "old": "    } catch (NumberFormatException expected) {\n    }\n  }\n\n  @Test\n  public void testUnescapingTruncatedCharacters() throws IOException {",
 "new": "    } catch (MalformedJsonException expected) {\n      assertThat(expected).hasMessageThat().isEqualTo(\n          \"Malformed Unicode escape \\\\u000g at line 1 column 5 path $[0]\");\n    }\n  }\n\n  private interface ReaderAction {\n    void run(JsonReader reader) throws IOException;\n  }\n\n  private static void assertMalformedUnicodeEscape(String json, ReaderAction action)\n      throws IOException {\n    for (boolean lenient : new boolean[] {false, true}) {\n      JsonReader reader = new JsonReader(new StringReader(json));\n      reader.setLenient(lenient);\n      try {\n        action.run(reader);\n        fail();\n      } catch (MalformedJsonException expected) {\n        assertThat(expected).hasMessageThat().startsWith(\"Malformed Unicode escape \\\\u\");\n      }\n    }\n  }\n\n  @Test\n  public void testMalformedUnicodeEscape() throws IOException {\n    // The four characters after \\\\u include the closing quote\n    assertMalformedUnicodeEscape(\"\\\"\\\\uXYZ\\\"\", JsonReader::nextString);\n    assertMalformedUnicodeEscape(\"\\\"\\\\u-123\\\"\", JsonReader::nextString);\n    assertMalformedUnicodeEscape(\"\\\"\\\\u 123\\\"\", JsonReader::nextString);\n    assertMalformedUnicodeEscape(\"\\\"\\\\uu0041\\\"\", JsonReader::nextString);\n    assertMalformedUnicodeEscape(\"\\\"\\\\u000g\\\"\", JsonReader::skipValue);\n    assertMalformedUnicodeEscape(\"\\\"\\\\u000g\\\"\", JsonReader::nextInt);\n    assertMalformedUnicodeEscape(\"\\\"\\\\u000g\\\"\", JsonReader::nextLong);\n    assertMalformedUnicodeEscape(\"\\\"\\\\u000g\\\"\", JsonReader::nextDouble);\n    assertMalformedUnicodeEscape(\"{\\\"\\\\u000g\\\":1}\", reader -> {\n      reader.beginObject();\n      reader.nextName();\n    });\n    assertMalformedUnicodeEscape(\"{\\\"\\\\u000g\\\":1}\", reader -> {\n      reader.beginObject();\n      reader.skipValue();\n    });\n  }\n\n  @Test\n  public void testUnescapingTruncatedCharacters() throws IOException {"
}
~~~

**Result 5**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/stream/JsonReaderTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/JsonParserTest.java",
 "old": "  @Test\n  public void testParseUnquotedStringArrayFails() {",
 "new": "  @Test\n  public void testMalformedUnicodeEscape() {\n    String json = \"\\\"\\\\uXYZ\\\"\";\n    try {\n      JsonParser.parseString(json);\n      fail();\n    } catch (JsonSyntaxException expected) {\n      assertThat(expected).hasCauseThat().isInstanceOf(MalformedJsonException.class);\n    }\n    try {\n      new Gson().fromJson(json, String.class);\n      fail();\n    } catch (JsonSyntaxException expected) {\n      assertThat(expected).hasCauseThat().isInstanceOf(MalformedJsonException.class);\n    }\n  }\n\n  @Test\n  public void testParseUnquotedStringArrayFails() {"
}
~~~

**Result 6**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/JsonParserTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/JsonParserTest.java",
 "old": "import com.google.gson.stream.JsonReader;\n",
 "new": "import com.google.gson.stream.JsonReader;\nimport com.google.gson.stream.MalformedJsonException;\n"
}
~~~

**Result 7**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/JsonParserTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am test -DfailIfNoTests=false -Dtest='JsonReaderTest,JsonParserTest' 2>&1 | tail -60; sed -n 35,80p gson/src/main/java/com/google/gson/JsonStreamParser.java; sed -n 85,130p gson/src/main/java/com/google/gson/JsonParser.java",
 "timeout_s": 600
}
~~~

**Result 8**

~~~
exit code 0, 26.5s
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:581)

[ERROR] com.google.gson.stream.JsonReaderTest.testUnescapingInvalidCharacters  Time elapsed: 0 s  <<< ERROR!
java.lang.NumberFormatException: \u000g
	at com.google.gson.stream.JsonReader.readEscapeCharacter(JsonReader.java:1617)
	at com.google.gson.stream.JsonReader.nextQuotedValue(JsonReader.java:1027)
	at com.google.gson.stream.JsonReader.nextString(JsonReader.java:826)
	at com.google.gson.stream.JsonReaderTest.testUnescapingInvalidCharacters(JsonReaderTest.java:356)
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
	at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:377)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:284)
	at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:248)
	at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:167)
	at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:456)
	at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:169)
	at org.apache.maven.surefire.booter.ForkedBooter.run(ForkedBooter.java:595)
	at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:581)

[ERROR] Failures:
[ERROR]   JsonParserTest.testMalformedUnicodeEscape:54 value of            : throwable.getCause()
expected instance of: com.google.gson.stream.MalformedJsonException
but was instance of : java.lang.NumberFormatException
with value          : java.lang.NumberFormatException: \uXYZ"
[ERROR] Errors:
[ERROR]   JsonReaderTest.testMalformedUnicodeEscape:385->assertMalformedUnicodeEscape:374 ? NumberFormat \uXYZ"
[ERROR]   JsonReaderTest.testUnescapingInvalidCharacters:356 ? NumberFormat \u000g
[ERROR] Tests run: 154, Failures: 1, Errors: 2, Skipped: 4
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.0.0-M9:test (default-test) on project gson: There are test failures.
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
 * synchronization. For example:
 *
 * <pre>
 * JsonStreamParser parser = new JsonStreamParser("['first'] {'second':10} 'third'");
 * JsonElement element;
 * synchronized (parser) {  // synchronize on an object shared by threads
 *   if (parser.hasNext()) {
 *     element = parser.next();
 *   }
 * }
 * </pre>
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 * @since 1.4
 */
public final class JsonStreamParser implements Iterator<JsonElement> {
  private final JsonReader parser;
  private final Object lock;

  /**
   * @param json The string containing JSON elements concatenated to each other.
   * @since 1.4
   */
  public JsonStreamParser(String json) {
    this(new StringReader(json));
  }

  /**
   * @param reader The data stream containing JSON elements concatenated to each other.
   * @since 1.4
   */
  public JsonStreamParser(Reader reader) {
    parser = new JsonReader(reader);
    parser.setLenient(true);
    lock = new Object();
  }

  /**
   * Returns the next available {@link JsonElement} on the reader. Throws a
   * {@link NoSuchElementException} if no element is available.
   *
   * @return the next available {@code JsonElement} on the reader.
   * @throws JsonParseException if the incoming stream is malformed JSON.
   * @throws NoSuchElementException if no {@code JsonElement} is available.
   * @since 1.4
  /**
   * Returns the next value from the JSON stream as a parse tree.
   * Unlike the other {@code parse} methods, no exception is thrown if the JSON data has
   * multiple top-level JSON elements, or if there is trailing data.
   *
   * <p>The JSON data is parsed in {@linkplain JsonReader#setLenient(boolean) lenient mode},
   * regardless of the lenient mode setting of the provided reader. The lenient mode setting
   * of the reader is restored once this method returns.
   *
   * @throws JsonParseException if there is an IOException or if the specified
   *     text is not valid JSON
   * @since 2.8.6
   */
  public static JsonElement parseReader(JsonReader reader)
      throws JsonIOException, JsonSyntaxException {
    boolean lenient = reader.isLenient();
    reader.setLenient(true);
    try {
      return Streams.parse(reader);
    } catch (StackOverflowError e) {
      throw new JsonParseException("Failed parsing JSON source: " + reader + " to Json", e);
    } catch (OutOfMemoryError e) {
      throw new JsonParseException("Failed parsing JSON source: " + reader + " to Json", e);
    } finally {
      reader.setLenient(lenient);
    }
  }

  /** @deprecated Use {@link JsonParser#parseString} */
  @Deprecated
  @InlineMe(replacement = "JsonParser.parseString(json)", imports = "com.google.gson.JsonParser")
  public JsonElement parse(String json) throws JsonSyntaxException {
    return parseString(json);
  }

  /** @deprecated Use {@link JsonParser#parseReader(Reader)} */
  @Deprecated
  @InlineMe(replacement = "JsonParser.parseReader(json)", imports = "com.google.gson.JsonParser")
  public JsonElement parse(Reader json) throws JsonIOException, JsonSyntaxException {
    return parseReader(json);
  }

  /** @deprecated Use {@link JsonParser#parseReader(JsonReader)} */
  @Deprecated
  @InlineMe(replacement = "JsonParser.parseReader(json)", imports = "com.google.gson.JsonParser")
  public JsonElement parse(JsonReader json) throws JsonIOException, JsonSyntaxException {

~~~

**Assistant**

~~~
The new tests fail for the issue's reason. All paths go through `readEscapeCharacter`, so the fix goes there.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonReader.java",
 "old": "          throw new NumberFormatException(\"\\\\u\" + new String(buffer, pos, 4));",
 "new": "          throw syntaxError(\"Malformed Unicode escape \\\\u\" + new String(buffer, pos, 4));"
}
~~~

**Result 9**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonReader.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/stream/JsonReader.java",
 "old": "   * @throws NumberFormatException if any unicode escape sequences are\n   *     malformed.",
 "new": "   * @throws MalformedJsonException if any unicode escape sequences are\n   *     malformed.",
 "replace_all": true
}
~~~

**Result 10**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/stream/JsonReader.java (2 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am test -DfailIfNoTests=false 2>&1 | tail -30; grep -h \"tests=\" gson/target/surefire-reports/*.xml | grep -o 'errors=\"[0-9]*\"\\|failures=\"[0-9]*\"' | sort | uniq -c; git diff gson/src/main; git status --short",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 35.7s
 [proguard] ProGuard, version 7.2.2
    112 errors="0"
    112 failures="0"
diff --git a/gson/src/main/java/com/google/gson/stream/JsonReader.java b/gson/src/main/java/com/google/gson/stream/JsonReader.java
index 559ab2db..ddda0b52 100644
--- a/gson/src/main/java/com/google/gson/stream/JsonReader.java
+++ b/gson/src/main/java/com/google/gson/stream/JsonReader.java
@@ -992,7 +992,7 @@ public class JsonReader implements Closeable {
    * not include it in the returned string.
    *
    * @param quote either ' or ".
-   * @throws NumberFormatException if any unicode escape sequences are
+   * @throws MalformedJsonException if any unicode escape sequences are
    *     malformed.
    */
   private String nextQuotedValue(char quote) throws IOException {
@@ -1587,7 +1587,7 @@ public class JsonReader implements Closeable {
    * been read. This supports both unicode escapes "u000A" and two-character
    * escapes "\n".
    *
-   * @throws NumberFormatException if any unicode escape sequences are
+   * @throws MalformedJsonException if any unicode escape sequences are
    *     malformed.
    */
   @SuppressWarnings("fallthrough")
@@ -1614,7 +1614,7 @@ public class JsonReader implements Closeable {
         } else if (c >= 'A' && c <= 'F') {
           result += (c - 'A' + 10);
         } else {
-          throw new NumberFormatException("\\u" + new String(buffer, pos, 4));
+          throw syntaxError("Malformed Unicode escape \\u" + new String(buffer, pos, 4));
         }
       }
       pos += 4;
 M gson/src/main/java/com/google/gson/stream/JsonReader.java
 M gson/src/test/java/com/google/gson/JsonParserTest.java
 M gson/src/test/java/com/google/gson/stream/JsonReaderTest.java

~~~

**Assistant**

~~~
`JsonReader` now throws a `MalformedJsonException` for a malformed Unicode escape sequence, instead of a `NumberFormatException`. The full `gson` module test run passes with the updated tests.

**The fix:** it is in `readEscapeCharacter()` in `JsonReader.java`, which every read of a quoted string or name goes through. That covers `nextString`, `nextName`, `skipValue`, and `nextInt`, `nextLong` and `nextDouble` on quoted values, in both strict and lenient mode. The error now gives the location like the other syntax errors, for example `Malformed Unicode escape \u000g at line 1 column 5 path $[0]`. I also corrected the Javadoc on the two private methods that named the old exception.

**Effect on callers:** `Gson.fromJson` and `JsonParser` still throw `JsonSyntaxException`, but its cause is now `MalformedJsonException`. Code that uses `JsonReader` directly and catches `NumberFormatException` for this case will need to catch `MalformedJsonException` (an `IOException`) instead.

**Tests:**
- **Existing test that must change:** `JsonReaderTest.testUnescapingInvalidCharacters` expected the old `NumberFormatException`, which contradicts the issue. I updated it, but test changes are left out of the patch, so the old version will fail until it is updated too.
- **New tests:** they cover the issue's `\uXYZ` example, other malformed forms, each of the reader methods above, and the `Gson` and `JsonParser` entry points.
~~~

Session completed.
