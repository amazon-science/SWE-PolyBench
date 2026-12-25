# trinodb__trino-3392

Local evaluation result: resolved.

Submitted patch SHA-256: `cd89082b48d6bfc810170bd284551cf293df895c7c54e50fff95424e61950f98`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rniE "starts_?with\b" --include=*.java --include=*.rst --include=*.md -l . | xargs grep -lE "starts_with|STARTS_WITH"; grep -rlE "strpos|\"split_part\"" --include=* . --exclude-dir=target --exclude-dir=.git | head -40
~~~

#### 2. bash

~~~
cd /testbed; F=$(find . -name StringFunctions.java -path '*main*'); echo $F; cat $F | sed -n 1,420p
~~~

**Result 1**

~~~
exit code 0, 1.6s
840d589dbb Update testcontainers to 1.13.0
5f31a013f5 Use testcontainers:elasticsearch version from bom
ece91e5265 Fix NPE when inlining try() to NULL value
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java
./presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java
./presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result
./presto-docs/src/main/sphinx/functions/teradata.rst
./presto-docs/src/main/sphinx/functions/list.rst
./presto-docs/src/main/sphinx/functions/string.rst
./presto-docs/src/main/sphinx/release/release-325.rst
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java

~~~

**Result 2**

~~~
exit code 0, 0.2s
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
/*
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.prestosql.operator.scalar;

import com.google.common.primitives.Ints;
import io.airlift.slice.InvalidCodePointException;
import io.airlift.slice.InvalidUtf8Exception;
import io.airlift.slice.Slice;
import io.airlift.slice.SliceUtf8;
import io.airlift.slice.Slices;
import io.prestosql.spi.PrestoException;
import io.prestosql.spi.block.Block;
import io.prestosql.spi.block.BlockBuilder;
import io.prestosql.spi.function.Description;
import io.prestosql.spi.function.LiteralParameter;
import io.prestosql.spi.function.LiteralParameters;
import io.prestosql.spi.function.OperatorType;
import io.prestosql.spi.function.ScalarFunction;
import io.prestosql.spi.function.ScalarOperator;
import io.prestosql.spi.function.SqlNullable;
import io.prestosql.spi.function.SqlType;
import io.prestosql.spi.type.StandardTypes;
import io.prestosql.type.CodePointsType;
import io.prestosql.type.Constraint;

import java.text.Normalizer;
import java.util.OptionalInt;

import static io.airlift.slice.SliceUtf8.countCodePoints;
import static io.airlift.slice.SliceUtf8.getCodePointAt;
import static io.airlift.slice.SliceUtf8.lengthOfCodePoint;
import static io.airlift.slice.SliceUtf8.lengthOfCodePointSafe;
import static io.airlift.slice.SliceUtf8.offsetOfCodePoint;
import static io.airlift.slice.SliceUtf8.toLowerCase;
import static io.airlift.slice.SliceUtf8.toUpperCase;
import static io.airlift.slice.SliceUtf8.tryGetCodePointAt;
import static io.airlift.slice.Slices.utf8Slice;
import static io.prestosql.spi.StandardErrorCode.INVALID_FUNCTION_ARGUMENT;
import static io.prestosql.spi.type.Chars.byteCountWithoutTrailingSpace;
import static io.prestosql.spi.type.Chars.padSpaces;
import static io.prestosql.spi.type.Chars.trimTrailingSpaces;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static io.prestosql.util.Failures.checkCondition;
import static java.lang.Character.MAX_CODE_POINT;
import static java.lang.Character.SURROGATE;
import static java.lang.Math.abs;
import static java.lang.Math.toIntExact;

/**
 * Current implementation is based on code points from Unicode and does ignore grapheme cluster boundaries.
 * Therefore only some methods work correctly with grapheme cluster boundaries.
 */
public final class StringFunctions
{
    private StringFunctions() {}

    @Description("Convert Unicode code point to a string")
    @ScalarFunction
    @SqlType("varchar(1)")
    public static Slice chr(@SqlType(StandardTypes.BIGINT) long codepoint)
    {
        try {
            return SliceUtf8.codePointToUtf8(Ints.saturatedCast(codepoint));
        }
        catch (InvalidCodePointException e) {
            throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "Not a valid Unicode code point: " + codepoint, e);
        }
    }

    @Description("Returns Unicode code point of a single character string")
    @ScalarFunction("codepoint")
    @SqlType(StandardTypes.INTEGER)
    public static long codepoint(@SqlType("varchar(1)") Slice slice)
    {
        checkCondition(countCodePoints(slice) == 1, INVALID_FUNCTION_ARGUMENT, "Input string must be a single character string");

        return getCodePointAt(slice, 0);
    }

    @Description("Count of code points of the given string")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType(StandardTypes.BIGINT)
    public static long length(@SqlType("varchar(x)") Slice slice)
    {
        return countCodePoints(slice);
    }

    @Description("Count of code points of the given string")
    @ScalarFunction("length")
    @LiteralParameters("x")
    @SqlType(StandardTypes.BIGINT)
    public static long charLength(@LiteralParameter("x") long x, @SqlType("char(x)") Slice slice)
    {
        return x;
    }

    @Description("Returns length of a character string without trailing spaces")
    @ScalarFunction(value = "$space_trimmed_length", hidden = true)
    @SqlType(StandardTypes.BIGINT)
    public static long spaceTrimmedLength(@SqlType("varchar") Slice slice)
    {
        return countCodePoints(slice, 0, byteCountWithoutTrailingSpace(slice, 0, slice.length()));
    }

    @Description("Greedily removes occurrences of a pattern in a string")
    @ScalarFunction
    @LiteralParameters({"x", "y"})
    @SqlType("varchar(x)")
    public static Slice replace(@SqlType("varchar(x)") Slice str, @SqlType("varchar(y)") Slice search)
    {
        return replace(str, search, Slices.EMPTY_SLICE);
    }

    @Description("Greedily replaces occurrences of a pattern with a string")
    @ScalarFunction
    @LiteralParameters({"x", "y", "z", "u"})
    @Constraint(variable = "u", expression = "min(2147483647, x + z * (x + 1))")
    @SqlType("varchar(u)")
    public static Slice replace(@SqlType("varchar(x)") Slice str, @SqlType("varchar(y)") Slice search, @SqlType("varchar(z)") Slice replace)
    {
        // Empty search?
        if (search.length() == 0) {
            // With empty `search` we insert `replace` in front of every character and and the end
            Slice buffer = Slices.allocate((countCodePoints(str) + 1) * replace.length() + str.length());
            // Always start with replace
            buffer.setBytes(0, replace);
            int indexBuffer = replace.length();
            // After every code point insert `replace`
            int index = 0;
            while (index < str.length()) {
                int codePointLength = lengthOfCodePointSafe(str, index);
                // Append current code point
                buffer.setBytes(indexBuffer, str, index, codePointLength);
                indexBuffer += codePointLength;
                // Append `replace`
                buffer.setBytes(indexBuffer, replace);
                indexBuffer += replace.length();
                // Advance pointer to current code point
                index += codePointLength;
            }

            return buffer;
        }
        // Allocate a reasonable buffer
        Slice buffer = Slices.allocate(str.length());

        int index = 0;
        int indexBuffer = 0;
        while (index < str.length()) {
            int matchIndex = str.indexOf(search, index);
            // Found a match?
            if (matchIndex < 0) {
                // No match found so copy the rest of string
                int bytesToCopy = str.length() - index;
                buffer = Slices.ensureSize(buffer, indexBuffer + bytesToCopy);
                buffer.setBytes(indexBuffer, str, index, bytesToCopy);
                indexBuffer += bytesToCopy;

                break;
            }

            int bytesToCopy = matchIndex - index;
            buffer = Slices.ensureSize(buffer, indexBuffer + bytesToCopy + replace.length());
            // Non empty match?
            if (bytesToCopy > 0) {
                buffer.setBytes(indexBuffer, str, index, bytesToCopy);
                indexBuffer += bytesToCopy;
            }
            // Non empty replace?
            if (replace.length() > 0) {
                buffer.setBytes(indexBuffer, replace);
                indexBuffer += replace.length();
            }
            // Continue searching after match
            index = matchIndex + search.length();
        }

        return buffer.slice(0, indexBuffer);
    }

    @Description("Reverse all code points in a given string")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice reverse(@SqlType("varchar(x)") Slice slice)
    {
        return SliceUtf8.reverse(slice);
    }

    @Description("Returns index of first occurrence of a substring (or 0 if not found)")
    @ScalarFunction("strpos")
    @LiteralParameters({"x", "y"})
    @SqlType(StandardTypes.BIGINT)
    public static long stringPosition(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice substring)
    {
        return stringPosition(string, substring, 1);
    }

    @Description("Returns index of n-th occurrence of a substring (or 0 if not found)")
    @ScalarFunction("strpos")
    @LiteralParameters({"x", "y"})
    @SqlType(StandardTypes.BIGINT)
    public static long stringPosition(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice substring, @SqlType(StandardTypes.BIGINT) long instance)
    {
        if (instance < 0) {
            return stringPositionFromEnd(string, substring, abs(instance));
        }
        return stringPositionFromStart(string, substring, instance);
    }

    private static long stringPositionFromStart(Slice string, Slice substring, long instance)
    {
        if (instance <= 0) {
            throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "'instance' must be a positive or negative number.");
        }
        if (substring.length() == 0) {
            return 1;
        }

        int foundInstances = 0;
        int index = -1;
        do {
            // step forwards through string
            index = string.indexOf(substring, index + 1);
            if (index < 0) {
                return 0;
            }
            foundInstances++;
        }
        while (foundInstances < instance);

        return countCodePoints(string, 0, index) + 1;
    }

    private static long stringPositionFromEnd(Slice string, Slice substring, long instance)
    {
        if (instance <= 0) {
            throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "'instance' must be a positive or negative number.");
        }
        if (substring.length() == 0) {
            return 1;
        }

        int foundInstances = 0;
        int index = string.length();
        do {
            // step backwards through string
            index = string.toStringUtf8().lastIndexOf(substring.toStringUtf8(), index - 1);
            if (index < 0) {
                return 0;
            }
            foundInstances++;
        }
        while (foundInstances < instance);

        return index + 1;
    }

    @Description("Suffix starting at given index")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice substr(@SqlType("varchar(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
    {
        if ((start == 0) || utf8.length() == 0) {
            return Slices.EMPTY_SLICE;
        }

        int startCodePoint = Ints.saturatedCast(start);

        if (startCodePoint > 0) {
            int indexStart = offsetOfCodePoint(utf8, startCodePoint - 1);
            if (indexStart < 0) {
                // before beginning of string
                return Slices.EMPTY_SLICE;
            }
            int indexEnd = utf8.length();

            return utf8.slice(indexStart, indexEnd - indexStart);
        }

        // negative start is relative to end of string
        int codePoints = countCodePoints(utf8);
        startCodePoint += codePoints;

        // before beginning of string
        if (startCodePoint < 0) {
            return Slices.EMPTY_SLICE;
        }

        int indexStart = offsetOfCodePoint(utf8, startCodePoint);
        int indexEnd = utf8.length();

        return utf8.slice(indexStart, indexEnd - indexStart);
    }

    @Description("Suffix starting at given index")
    @ScalarFunction("substr")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
    {
        return substr(utf8, start);
    }

    @Description("Substring of given length starting at an index")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice substr(@SqlType("varchar(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
    {
        if (start == 0 || (length <= 0) || (utf8.length() == 0)) {
            return Slices.EMPTY_SLICE;
        }

        int startCodePoint = Ints.saturatedCast(start);
        int lengthCodePoints = Ints.saturatedCast(length);

        if (startCodePoint > 0) {
            int indexStart = offsetOfCodePoint(utf8, startCodePoint - 1);
            if (indexStart < 0) {
                // before beginning of string
                return Slices.EMPTY_SLICE;
            }
            int indexEnd = offsetOfCodePoint(utf8, indexStart, lengthCodePoints);
            if (indexEnd < 0) {
                // after end of string
                indexEnd = utf8.length();
            }

            return utf8.slice(indexStart, indexEnd - indexStart);
        }

        // negative start is relative to end of string
        int codePoints = countCodePoints(utf8);
        startCodePoint += codePoints;

        // before beginning of string
        if (startCodePoint < 0) {
            return Slices.EMPTY_SLICE;
        }

        int indexStart = offsetOfCodePoint(utf8, startCodePoint);
        int indexEnd;
        if (startCodePoint + lengthCodePoints < codePoints) {
            indexEnd = offsetOfCodePoint(utf8, indexStart, lengthCodePoints);
        }
        else {
            indexEnd = utf8.length();
        }

        return utf8.slice(indexStart, indexEnd - indexStart);
    }

    @Description("Substring of given length starting at an index")
    @ScalarFunction("substr")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
    {
        return trimTrailingSpaces(substr(utf8, start, length));
    }

    @ScalarFunction
    @LiteralParameters({"x", "y"})
    @SqlType("array(varchar(x))")
    public static Block split(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice delimiter)
    {
        return split(string, delimiter, string.length() + 1);
    }

    @ScalarFunction
    @LiteralParameters({"x", "y"})
    @SqlType("array(varchar(x))")
    public static Block split(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice delimiter, @SqlType(StandardTypes.BIGINT) long limit)
    {
        checkCondition(limit > 0, INVALID_FUNCTION_ARGUMENT, "Limit must be positive");
        checkCondition(limit <= Integer.MAX_VALUE, INVALID_FUNCTION_ARGUMENT, "Limit is too large");
        checkCondition(delimiter.length() > 0, INVALID_FUNCTION_ARGUMENT, "The delimiter may not be the empty string");
        BlockBuilder parts = VARCHAR.createBlockBuilder(null, 1, string.length());
        // If limit is one, the last and only element is the complete string
        if (limit == 1) {
            VARCHAR.writeSlice(parts, string);
            return parts.build();
        }

        int index = 0;
        while (index < string.length()) {
            int splitIndex = string.indexOf(delimiter, index);
            // Found split?
            if (splitIndex < 0) {
                break;
            }
            // Add the part from current index to found split
            VARCHAR.writeSlice(parts, string, index, splitIndex - index);
            // Continue searching after delimiter
            index = splitIndex + delimiter.length();
            // Reached limit-1 parts so we can stop
            if (parts.getPositionCount() == limit - 1) {
                break;
            }
        }
        // Rest of string
        VARCHAR.writeSlice(parts, string, index, string.length() - index);

        return parts.build();
    }


~~~

#### 3. bash

~~~
cd /testbed; sed -n 420,1000p presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java; T=presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java; grep -n "public void" $T; sed -n 14,75p $T; grep -n "testStringPosition" -A75 $T
~~~

**Result 3**

~~~
exit code 0, 0.3s

    @SqlNullable
    @Description("Splits a string by a delimiter and returns the specified field (counting from one)")
    @ScalarFunction
    @LiteralParameters({"x", "y"})
    @SqlType("varchar(x)")
    public static Slice splitPart(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice delimiter, @SqlType(StandardTypes.BIGINT) long index)
    {
        checkCondition(index > 0, INVALID_FUNCTION_ARGUMENT, "Index must be greater than zero");
        // Empty delimiter? Then every character will be a split
        if (delimiter.length() == 0) {
            int startCodePoint = toIntExact(index);

            int indexStart = offsetOfCodePoint(string, startCodePoint - 1);
            if (indexStart < 0) {
                // index too big
                return null;
            }
            int length = lengthOfCodePoint(string, indexStart);
            if (indexStart + length > string.length()) {
                throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "Invalid UTF-8 encoding");
            }
            return string.slice(indexStart, length);
        }

        int matchCount = 0;

        int previousIndex = 0;
        while (previousIndex < string.length()) {
            int matchIndex = string.indexOf(delimiter, previousIndex);
            // No match
            if (matchIndex < 0) {
                break;
            }
            // Reached the requested part?
            if (++matchCount == index) {
                return string.slice(previousIndex, matchIndex - previousIndex);
            }
            // Continue searching after the delimiter
            previousIndex = matchIndex + delimiter.length();
        }

        if (matchCount == index - 1) {
            // returns last section of the split
            return string.slice(previousIndex, string.length() - previousIndex);
        }

        // index is too big, null is returned
        return null;
    }

    @Description("Removes whitespace from the beginning of a string")
    @ScalarFunction("ltrim")
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice leftTrim(@SqlType("varchar(x)") Slice slice)
    {
        return SliceUtf8.leftTrim(slice);
    }

    @Description("Removes whitespace from the beginning of a string")
    @ScalarFunction("ltrim")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charLeftTrim(@SqlType("char(x)") Slice slice)
    {
        return SliceUtf8.leftTrim(slice);
    }

    @Description("Removes whitespace from the end of a string")
    @ScalarFunction("rtrim")
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice rightTrim(@SqlType("varchar(x)") Slice slice)
    {
        return SliceUtf8.rightTrim(slice);
    }

    @Description("Removes whitespace from the end of a string")
    @ScalarFunction("rtrim")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charRightTrim(@SqlType("char(x)") Slice slice)
    {
        return rightTrim(slice);
    }

    @Description("Removes whitespace from the beginning and end of a string")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice trim(@SqlType("varchar(x)") Slice slice)
    {
        return SliceUtf8.trim(slice);
    }

    @Description("Removes whitespace from the beginning and end of a string")
    @ScalarFunction("trim")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charTrim(@SqlType("char(x)") Slice slice)
    {
        return trim(slice);
    }

    @Description("Remove the longest string containing only given characters from the beginning of a string")
    @ScalarFunction("ltrim")
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice leftTrim(@SqlType("varchar(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
    {
        return SliceUtf8.leftTrim(slice, codePointsToTrim);
    }

    @Description("Remove the longest string containing only given characters from the beginning of a string")
    @ScalarFunction("ltrim")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charLeftTrim(@SqlType("char(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
    {
        return leftTrim(slice, codePointsToTrim);
    }

    @Description("Remove the longest string containing only given characters from the end of a string")
    @ScalarFunction("rtrim")
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice rightTrim(@SqlType("varchar(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
    {
        return SliceUtf8.rightTrim(slice, codePointsToTrim);
    }

    @Description("Remove the longest string containing only given characters from the end of a string")
    @ScalarFunction("rtrim")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charRightTrim(@SqlType("char(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
    {
        return trimTrailingSpaces(rightTrim(slice, codePointsToTrim));
    }

    @Description("Remove the longest string containing only given characters from the beginning and end of a string")
    @ScalarFunction("trim")
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice trim(@SqlType("varchar(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
    {
        return SliceUtf8.trim(slice, codePointsToTrim);
    }

    @Description("Remove the longest string containing only given characters from the beginning and end of a string")
    @ScalarFunction("trim")
    @LiteralParameters("x")
    @SqlType("char(x)")
    public static Slice charTrim(@SqlType("char(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
    {
        return trimTrailingSpaces(trim(slice, codePointsToTrim));
    }

    @ScalarOperator(OperatorType.CAST)
    @LiteralParameters("x")
    @SqlType(CodePointsType.NAME)
    publi
...[10670 characters omitted]...
lType(StandardTypes.BIGINT) long replacementCodePoint)
    {
        if (replacementCodePoint > MAX_CODE_POINT || Character.getType((int) replacementCodePoint) == SURROGATE) {
            throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "Invalid replacement character");
        }
        return SliceUtf8.fixInvalidUtf8(slice, OptionalInt.of((int) replacementCodePoint));
    }

    @Description("Encodes the string to UTF-8")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType(StandardTypes.VARBINARY)
    public static Slice toUtf8(@SqlType("varchar(x)") Slice slice)
    {
        return slice;
    }

    // TODO: implement N arguments char concat
    @Description("Concatenates given character strings")
    @ScalarFunction
    @LiteralParameters({"x", "y", "u"})
    @Constraint(variable = "u", expression = "x + y")
    @SqlType("char(u)")
    public static Slice concat(@LiteralParameter("x") Long x, @SqlType("char(x)") Slice left, @SqlType("char(y)") Slice right)
    {
        int rightLength = right.length();
        if (rightLength == 0) {
            return left;
        }

        Slice paddedLeft = padSpaces(left, x.intValue());
        int leftLength = paddedLeft.length();

        Slice result = Slices.allocate(leftLength + rightLength);
        result.setBytes(0, paddedLeft);
        result.setBytes(leftLength, right);

        return result;
    }
}
54:    public void setUp()
81:    public void testChr()
93:    public void testCodepoint()
108:    public void testConcat()
133:    public void testLength()
146:    public void testCharLength()
164:    public void testLevenshteinDistance()
197:    public void testHammingDistance()
223:    public void testReplace()
251:    public void testReverse()
268:    public void testStringPosition()
343:    public void testSubstring()
380:    public void testCharSubstring()
420:    public void testSplit()
453:    public void testSplitToMap()
487:    public void testSplitToMultimap()
539:    public void testSplitPart()
588:    public void testSplitPartInvalid()
594:    public void testLeftTrim()
610:    public void testCharLeftTrim()
625:    public void testRightTrim()
641:    public void testCharRightTrim()
656:    public void testTrim()
673:    public void testCharTrim()
689:    public void testLeftTrimParametrized()
718:    public void testCharLeftTrimParametrized()
747:    public void testRightTrimParametrized()
776:    public void testCharRightTrimParametrized()
796:    public void testTrimParametrized()
827:    public void testCharTrimParametrized()
848:    public void testVarcharToVarcharX()
854:    public void testLower()
869:    public void testCharLower()
879:    public void testUpper()
893:    public void testCharUpper()
903:    public void testLeftPad()
934:    public void testRightPad()
965:    public void testNormalize()
978:    public void testFromLiteralParameter()
1001:    public void testFromUtf8()
1017:    public void testCharConcat()
package io.prestosql.operator.scalar;

import com.google.common.base.Joiner;
import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableMap;
import io.airlift.slice.Slice;
import io.prestosql.spi.function.Description;
import io.prestosql.spi.function.LiteralParameter;
import io.prestosql.spi.function.LiteralParameters;
import io.prestosql.spi.function.ScalarFunction;
import io.prestosql.spi.function.SqlType;
import io.prestosql.spi.type.ArrayType;
import io.prestosql.spi.type.MapType;
import io.prestosql.spi.type.SqlVarbinary;
import io.prestosql.spi.type.StandardTypes;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import static com.google.common.base.Strings.repeat;
import static io.prestosql.spi.StandardErrorCode.FUNCTION_NOT_FOUND;
import static io.prestosql.spi.StandardErrorCode.INVALID_FUNCTION_ARGUMENT;
import static io.prestosql.spi.StandardErrorCode.TOO_MANY_ARGUMENTS;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.BooleanType.BOOLEAN;
import static io.prestosql.spi.type.CharType.createCharType;
import static io.prestosql.spi.type.IntegerType.INTEGER;
import static io.prestosql.spi.type.VarbinaryType.VARBINARY;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static io.prestosql.spi.type.VarcharType.createUnboundedVarcharType;
import static io.prestosql.spi.type.VarcharType.createVarcharType;
import static io.prestosql.testing.SqlVarbinaryTestingUtil.sqlVarbinary;
import static io.prestosql.testing.SqlVarbinaryTestingUtil.sqlVarbinaryFromIso;
import static io.prestosql.util.StructuralTestUtil.mapType;
import static java.lang.String.format;
import static java.util.Collections.nCopies;

public class TestStringFunctions
        extends AbstractTestFunctions
{
    @BeforeClass
    public void setUp()
    {
        registerScalar(getClass());
    }

    @Description("Varchar length")
    @ScalarFunction(value = "vl", deterministic = true)
    @LiteralParameters("x")
    @SqlType(StandardTypes.BIGINT)
    public static long varcharLength(@LiteralParameter("x") Long param, @SqlType("varchar(x)") Slice slice)
    {
        return param;
    }

    @ScalarFunction(value = "utf8", deterministic = false)
    @SqlType(StandardTypes.VARCHAR)
    public static Slice convertBinaryToVarchar(@SqlType(StandardTypes.VARBINARY) Slice binary)
    {
        return binary;
    }

    public static String padRight(String s, int n)
268:    public void testStringPosition()
269-    {
270-        testStrPosAndPosition("high", "ig", 2L);
271-        testStrPosAndPosition("high", "igx", 0L);
272-        testStrPosAndPosition("Quadratically", "a", 3L);
273-        testStrPosAndPosition("foobar", "foobar", 1L);
274-        testStrPosAndPosition("foobar", "obar", 3L);
275-        testStrPosAndPosition("zoo!", "!", 4L);
276-        testStrPosAndPosition("x", "", 1L);
277-        testStrPosAndPosition("", "", 1L);
278-
279-        testStrPosAndPosition("\u4FE1\u5FF5,\u7231,\u5E0C\u671B", "\u7231", 4L);
280-        testStrPosAndPosition("\u4FE1\u5FF5,\u7231,\u5E0C\u671B", "\u5E0C\u671B", 6L);
281-        testStrPosAndPosition("\u4FE1\u5FF5,\u7231,\u5E0C\u671B", "nice", 0L);
282-
283-        testStrPosAndPosition(null, "", null);
284-        testStrPosAndPosition("", null, null);
285-        testStrPosAndPosition(null, null, null);
286-
287-        assertFunction("STRPOS(NULL, '')", BIGINT, null);
288-        assertFunction("STRPOS('', NULL)", BIGINT, null);
289-        assertFunction("STRPOS(NULL, NULL)", BIGINT, null);
290-        assertInvalidFunction("STRPOS('abc/xyz/foo/bar', '/', 0)", "'instance' must be a positive or negative number.");
291-        assertInvalidFunction("STRPOS('', '', 0)", "'instance' must be a positive or negative number.");
292-
293-        assertFunction("STRPOS('abc/xyz/foo/bar', '/')", BIGINT, 4L);
294-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', '\u7231')", BIGINT, 4L);
295-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', '\u5E0C\u671B')", BIGINT, 6L);
296-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', 'nice')", BIGINT, 0L);
297-
298-        assertFunction("STRPOS('high', 'ig')", BIGINT, 2L);
299-        assertFunction("STRPOS('high', 'igx')", BIGINT, 0L);
300-        assertFunction("STRPOS('Quadratically', 'a')", BIGINT, 3L);
301-        assertFunction("STRPOS('foobar', 'foobar')", BIGINT, 1L);
302-        assertFunction("STRPOS('foobar', 'obar')", BIGINT, 3L);
303-        assertFunction("STRPOS('zoo!', '!')", BIGINT, 4L);
304-        assertFunction("STRPOS('x', '')", BIGINT, 1L);
305-        assertFunction("STRPOS('', '')", BIGINT, 1L);
306-
307-        assertFunction("STRPOS('abc abc abc', 'abc', 1)", BIGINT, 1L);
308-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', 1)", BIGINT, 4L);
309-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', 2)", BIGINT, 8L);
310-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', 3)", BIGINT, 12L);
311-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', 4)", BIGINT, 0L);
312-        assertFunction("STRPOS('highhigh', 'ig', 1)", BIGINT, 2L);
313-        assertFunction("STRPOS('foobarfoo', 'fb', 1)", BIGINT, 0L);
314-        assertFunction("STRPOS('foobarfoo', 'oo', 1)", BIGINT, 2L);
315-
316-        assertFunction("STRPOS('abc abc abc', 'abc', -1)", BIGINT, 9L);
317-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', -1)", BIGINT, 12L);
318-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', -2)", BIGINT, 8L);
319-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', -3)", BIGINT, 4L);
320-        assertFunction("STRPOS('abc/xyz/foo/bar', '/', -4)", BIGINT, 0L);
321-        assertFunction("STRPOS('highhigh', 'ig', -1)", BIGINT, 6L);
322-        assertFunction("STRPOS('highhigh', 'ig', -2)", BIGINT, 2L);
323-        assertFunction("STRPOS('foobarfoo', 'fb', -1)", BIGINT, 0L);
324-        assertFunction("STRPOS('foobarfoo', 'oo', -1)", BIGINT, 8L);
325-
326-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', '\u7231', -1)", BIGINT, 4L);
327-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u7231\u671B', '\u7231', -1)", BIGINT, 7L);
328-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u7231\u671B', '\u7231', -2)", BIGINT, 4L);
329-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', '\u5E0C\u671B', -1)", BIGINT, 6L);
330-        assertFunction("STRPOS('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', 'nice', -1)", BIGINT, 0L);
331-    }
332-
333-    private void testStrPosAndPosition(String string, String substring, Long expected)
334-    {
335-        string = (string == null) ? "NULL" : ("'" + string + "'");
336-        substring = (substring == null) ? "NULL" : ("'" + substring + "'");
337-
338-        assertFunction(format("STRPOS(%s, %s)", string, substring), BIGINT, expected);
339-        assertFunction(format("POSITION(%s in %s)", substring, string), BIGINT, expected);
340-    }
341-
342-    @Test
343-    public void testSubstring()

~~~

#### 4. bash

~~~
cd /testbed; cat presto-docs/src/main/sphinx/functions/string.rst; grep -n "Pos\|str\b\|split_part\|sqrt\|stddev\|sp\|ST_St\|sta" presto-docs/src/main/sphinx/functions/list.rst; cat presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.*; ls presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/; grep -rn "strpos\|starts_with" presto-tests/src presto-parser/src presto-teradata-functions/src presto-docs/src/main/sphinx/release/release-325.rst presto-docs/src/main/sphinx/functions/teradata.rst; ls presto-docs/src/main/sphinx/release | sort -V | tail -3; ls presto-docs/src/main/sphinx/release.rst; grep -rlE "io.prestosql.operator.scalar.StringFunctions|StringFunctions\." --include=*.java . ; git log --oneline -8 -- presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java; ls ~/.m2/repository/io/airlift/slice
~~~

**Result 4**

~~~
exit code 0, 0.7s
==============================
String Functions and Operators
==============================

String Operators
----------------

The ``||`` operator performs concatenation.

The ``LIKE`` statement can be used for pattern matching and is documented in
:ref:`like_operator`.

String Functions
----------------

.. note::

    These functions assume that the input strings contain valid UTF-8 encoded
    Unicode code points.  There are no explicit checks for valid UTF-8 and
    the functions may return incorrect results on invalid UTF-8.
    Invalid UTF-8 data can be corrected with :func:`from_utf8`.

    Additionally, the functions operate on Unicode code points and not user
    visible *characters* (or *grapheme clusters*).  Some languages combine
    multiple code points into a single user-perceived *character*, the basic
    unit of a writing system for a language, but the functions will treat each
    code point as a separate unit.

    The :func:`lower` and :func:`upper` functions do not perform
    locale-sensitive, context-sensitive, or one-to-many mappings required for
    some languages. Specifically, this will return incorrect results for
    Lithuanian, Turkish and Azeri.

.. function:: chr(n) -> varchar

    Returns the Unicode code point ``n`` as a single character string.

.. function:: codepoint(string) -> integer

    Returns the Unicode code point of the only character of ``string``.

.. function:: concat(string1, ..., stringN) -> varchar

    Returns the concatenation of ``string1``, ``string2``, ``...``, ``stringN``.
    This function provides the same functionality as the
    SQL-standard concatenation operator (``||``).

.. function:: hamming_distance(string1, string2) -> bigint

    Returns the Hamming distance of ``string1`` and ``string2``,
    i.e. the number of positions at which the corresponding characters are different.
    Note that the two strings must have the same length.

.. function:: length(string) -> bigint

    Returns the length of ``string`` in characters.

.. function:: levenshtein_distance(string1, string2) -> bigint

    Returns the Levenshtein edit distance of ``string1`` and ``string2``,
    i.e. the minimum number of single-character edits (insertions,
    deletions or substitutions) needed to change ``string1`` into ``string2``.

.. function:: lower(string) -> varchar

    Converts ``string`` to lowercase.

.. function:: lpad(string, size, padstring) -> varchar

    Left pads ``string`` to ``size`` characters with ``padstring``.
    If ``size`` is less than the length of ``string``, the result is
    truncated to ``size`` characters. ``size`` must not be negative
    and ``padstring`` must be non-empty.

.. function:: ltrim(string) -> varchar

    Removes leading whitespace from ``string``.

.. function:: replace(string, search) -> varchar

    Removes all instances of ``search`` from ``string``.

.. function:: replace(string, search, replace) -> varchar

    Replaces all instances of ``search`` with ``replace`` in ``string``.

.. function:: reverse(string) -> varchar

    Returns ``string`` with the characters in reverse order.

.. function:: rpad(string, size, padstring) -> varchar

    Right pads ``string`` to ``size`` characters with ``padstring``.
    If ``size`` is less than the length of ``string``, the result is
    truncated to ``size`` characters. ``size`` must not be negative
    and ``padstring`` must be non-empty.

.. function:: rtrim(string) -> varchar

    Removes trailing whitespace from ``string``.

.. function:: split(string, delimiter) -> array(varchar)

    Splits ``string`` on ``delimiter`` and returns an array.

.. function:: split(string, delimiter, limit) -> array(varchar)

    Splits ``string`` on ``delimiter`` and returns an array of size at most
    ``limit``. The last element in the array always contain everything
    left in the ``string``. ``limit`` must be a positive number.

.. function:: split_part(string, delimiter, index) -> varchar

    Splits ``string`` on ``delimiter`` and returns the field ``index``.
    Field indexes start with ``1``. If the index is larger than than
    the number of fields, then null is returned.

.. function:: split_to_map(string, entryDelimiter, keyValueDelimiter) -> map<varchar, varchar>

    Splits ``string`` by ``entryDelimiter`` and ``keyValueDelimiter`` and returns a map.
    ``entryDelimiter`` splits ``string`` into key-value pairs. ``keyValueDelimiter`` splits
    each pair into key and value.

.. function:: split_to_multimap(string, entryDelimiter, keyValueDelimiter) -> map(varchar, array(varchar))

    Splits ``string`` by ``entryDelimiter`` and ``keyValueDelimiter`` and returns a map
    containing an array of values for each unique key. ``entryDelimiter`` splits ``string``
    into key-value pairs. ``keyValueDelimiter`` splits each pair into key and value. The
    values for each key will be in the same order as they appeared in ``string``.

.. function:: strpos(string, substring) -> bigint

    Returns the starting position of the first instance of ``substring`` in
    ``string``. Positions start with ``1``. If not found, ``0`` is returned.

.. function:: strpos(string, substring, instance) -> bigint

    Returns the position of the N-th ``instance`` of ``substring`` in ``string``.
    When ``instance`` is a negative number the search will start from the end of ``string``.
    Positions start with ``1``. If not found, ``0`` is returned.

.. function:: position(substring IN string) -> bigint

    Returns the starting position of the first instance of ``substring`` in
    ``string``. Positions start with ``1``. If not found, ``0`` is returned.

.. function:: substr(string, start) -> varchar

    Returns the rest of ``string`` from the starting position ``start``.
    Positions start with ``1``. A negative starting position is interpreted
    as being relative to the end of the string.

.. function:: substr(string, start, length) -> varchar

    Returns a substring from ``string`` of length ``length`` from the starting
    position ``start``. Positions start with ``1``. A negative starting
    position is interpreted as being relative to the end of the string.

.. function:: trim(string) -> varchar

    Removes leading and trailing whitespace from ``string``.

.. function:: upper(string) -> varchar

    Converts ``string`` to uppercase.

.. function:: word_stem(word) -> varchar

    Returns the stem of ``word`` in the English language.

.. function:: word_stem(word, lang) -> varchar

    Returns the stem of ``word`` in the ``lang`` language.

Unicode Functions
-----------------

.. function:: normalize(string) -> varchar

    Transforms ``string`` with NFC normalization form.

.. function:: normalize(string, form) -> varchar

    Transforms ``string`` with the specified normalization form.
    ``form`` must be be one of the following keywords:

    ======== ===========
    Form     Description
    ======== ===========
    ``NFD``  Canonical Decomposition
    ``NFC``  Canonical Decomposition, followed by Canonical Composition
    ``NFKD`` Compatibility Decomposition
    ``NFKC`` Compatibility Decomposition, followed by Canonical Composition
    ======== ===========

    .. note::

        This SQL-standard function has special syntax and requires
        specifying ``form`` as a keyword, not as a string.

.. function:: to_utf8(string) -> varbinary

    Encodes ``string`` into a UTF-8 varbinary representation.

.. function:: from_utf8(binary) -> varchar

    Decodes a UTF-8 encoded string from ``binary``. Invalid UTF-8 sequences
    are replaced with the Unicode replacement character ``U+FFFD``.

.. function:: from_utf8(binary, replace) -> varchar

    Decodes a UTF-8 encoded string from ``binary``. Invalid UTF-8 sequences
    are replaced with ``replace``. The replacement string ``replace`` must either
    be a single character or empty (in which case invalid characters are
    removed).
105:- :data:`current_timestamp`
153:- :func:`from_iso8601_timestamp`
165:- :func:`great_circle_distance`
170:- :func:`hamming_distance`
217:- :func:`levenshtein_distance`
222:- :data:`localtimestamp`
303:- :func:`regexp_split`
330:- :func:`split`
331:- :func:`split_part`
332:- :func:`split_to_map`
333:- :func:`split_to_multimap`
334:- :func:`spooky_hash_v2_32`
335:- :func:`spooky_hash_v2_64`
336:- :func:`sqrt`
350:- :func:`ST_Distance`
382:- :func:`ST_StartPoint`
393:- :func:`stddev`
394:- :func:`stddev_pop`
395:- :func:`stddev_samp`
397:- :func:`substr`
420:- :func:`to_spherical_geography`
421:- :func:`to_timestamp`
-- delimiter: |; ignoreOrder: true; ignoreExcessRows: true; trimValues:true
 chr | varchar(1) | bigint | scalar | true | Convert Unicode code point to a string |
 concat | varchar | varchar | scalar | true | Concatenates given strings |
 length | bigint | varchar(x) | scalar | true | Count of code points of the given string |
 lower | varchar(x)| varchar(x)| scalar | true | Converts the string to lower case |
 ltrim | varchar(x)| varchar(x)| scalar | true | Removes whitespace from the beginning of a string |
 replace | varchar(x) | varchar(x), varchar(y) | scalar | true | Greedily removes occurrences of a pattern in a string |
 replace | varchar(u) | varchar(x), varchar(y), varchar(z) | scalar | true | Greedily replaces occurrences of a pattern with a string |
 reverse | varchar(x) | varchar(x) | scalar | true | Reverse all code points in a given string |
 rtrim | varchar(x) | varchar(x) | scalar | true | Removes whitespace from the end of a string |
 split | array(varchar(x)) | varchar(x), varchar(y) | scalar | true | |
 split | array(varchar(x)) | varchar(x), varchar(y), bigint | scalar | true | |
 split_part | varchar(x) | varchar(x), varchar(y), bigint | scalar | true | Splits a string by a delimiter and returns the specified field (counting from one) |
 strpos | bigint | varchar(x), varchar(y) | scalar | true | Returns index of first occurrence of a substring (or 0 if not found) |
 strpos | bigint | varchar(x), varchar(y), bigint | scalar | true | Returns index of n-th occurrence of a substring (or 0 if not found) |
 substr | varchar(x) | varchar(x), bigint | scalar | true | Suffix starting at given index |
 substr | varchar(x) | varchar(x), bigint, bigint | scalar | true | Substring of given length starting at an index |
 trim | varchar(x) | varchar(x) | scalar | true | Removes whitespace from the beginning and end of a string |
 upper | varchar(x) | varchar(x) | scalar | true | Converts the string to upper case |
-- database: presto; groups: qe, string_functions, functions
show functions
checkStringFunctionsRegistered.result
checkStringFunctionsRegistered.sql
likeOperatorWorks.result
likeOperatorWorks.sql
presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java:1460:        return new FunctionCall(getLocation(context), QualifiedName.of("strpos"), arguments);
presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:208:                .isEqualTo(new FunctionCall(location(1, 0), QualifiedName.of("strpos"), ImmutableList.of(
presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:213:                .isEqualTo(new FunctionCall(location(1, 0), QualifiedName.of("strpos"), ImmutableList.of(
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java:42:                    name = "strpos",
presto-docs/src/main/sphinx/release/release-325.rst:22:* Add variant of :func:`strpos` that returns the Nth occurrence of a substring. (:issue:`1811`)
presto-docs/src/main/sphinx/functions/teradata.rst:16:    Alias for :func:`strpos` function.
release-330.rst
release-331.rst
release-332.rst
presto-docs/src/main/sphinx/release.rst
./presto-main/src/main/java/io/prestosql/operator/scalar/ColorFunctions.java
./presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java
./presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkStringFunctions.java
./presto-main/src/test/java/io/prestosql/operator/scalar/TestJsonExtract.java
./presto-main/src/test/java/io/prestosql/sql/planner/TestLiteralEncoder.java
./presto-main/src/test/java/io/prestosql/sql/gen/TestExpressionCompiler.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStartFromEnd_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkRightTrim_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkLength_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStartLength_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStart_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStartLengthFromEnd_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkTrim_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkLower_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkUpper_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkReverse_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_WhitespaceData_jmhType_B1.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkLeftTrim_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_BenchmarkData_jmhType_B1.java
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataFunctionsPlugin.java
6ab516a9dc Make the first characters of function description capitalized
29db896359 Support narrowing type coercions during INSERT
cbd415a072 Search any occurrence of substring in STRPOS function
4b6a52d80b Move @LiteralParameter to SPI
c74b775e10 Repackage as io.prestosql (step 3 of 4)
6c0ff741af Repackage as io.prestosql (step 2 of 4)
53d140c56d Repackage as io.prestosql (step 1 of 4)
0.38

~~~

**Assistant**

~~~
Next I'll write the tests: the issue's own query, the `strpos` sibling cases, and null, empty, longer-prefix and multibyte inputs.
~~~

#### 5. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java",
 "old": "    @Test\n    public void testSubstring()",
 "new": "    @Test\n    public void testStartsWith()\n    {\n        assertFunction(\"STARTS_WITH('/v1/info', '/v1/')\", BOOLEAN, true);\n        assertFunction(\"STARTS_WITH('/v1/node', '/v1/')\", BOOLEAN, true);\n        assertFunction(\"STARTS_WITH('/v2/node', '/v1/')\", BOOLEAN, false);\n\n        assertFunction(\"STARTS_WITH('foo', 'foo')\", BOOLEAN, true);\n        assertFunction(\"STARTS_WITH('foo', 'foobar')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH('foo', 'bar')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH('foobar', 'bar')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH('foobar', 'FOO')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH(' foo', 'foo')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH('foo', 'foo ')\", BOOLEAN, false);\n\n        // the prefix is literal text, not a LIKE pattern\n        assertFunction(\"STARTS_WITH('foo', '%')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH('foo', 'f_')\", BOOLEAN, false);\n\n        assertFunction(\"STARTS_WITH('foo', '')\", BOOLEAN, true);\n        assertFunction(\"STARTS_WITH('', '')\", BOOLEAN, true);\n        assertFunction(\"STARTS_WITH('', 'foo')\", BOOLEAN, false);\n\n        assertFunction(\"STARTS_WITH(CAST('foobar' AS VARCHAR), CAST('foo' AS VARCHAR))\", BOOLEAN, true);\n\n        assertFunction(\"STARTS_WITH('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B', '\\u4FE1\\u5FF5')\", BOOLEAN, true);\n        assertFunction(\"STARTS_WITH('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B', '\\u5FF5')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B', '\\u4FE1\\u7231')\", BOOLEAN, false);\n        assertFunction(\"STARTS_WITH('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B', 'nice')\", BOOLEAN, false);\n\n        assertFunction(\"STARTS_WITH(NULL, '')\", BOOLEAN, null);\n        assertFunction(\"STARTS_WITH('', NULL)\", BOOLEAN, null);\n        assertFunction(\"STARTS_WITH(NULL, NULL)\", BOOLEAN, null);\n    }\n\n    @Test\n    public void testSubstring()"
}
~~~

**Result 5**

~~~
Edited presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl presto-main test -Dtest=TestStringFunctions -DfailIfNoTests=false 2>&1 | tail -40); sed -n 318,400p presto-docs/src/main/sphinx/functions/list.rst; head -20 presto-docs/src/main/sphinx/release/release-332.rst; grep -m3 \"<version>\" pom.xml; grep -n \"show functions\\|SHOW FUNCTIONS\" -r presto-tests/src presto-main/src/test | head",
 "timeout_s": 1500
}
~~~

**Result 6**

~~~
exit code 0, 7.2s
[ERROR] Failed to execute goal on project presto-main: Could not resolve dependencies for project io.prestosql:presto-main:jar:333-SNAPSHOT
[ERROR] dependency: io.prestosql:presto-geospatial-toolkit:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-geospatial-toolkit:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-spi:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-spi:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-array:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-array:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-client:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-client:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-parser:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-parser:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-matching:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-matching:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-memory-context:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-memory-context:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-plugin-toolkit:jar:333-SNAPSHOT (compile)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-plugin-toolkit:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-tpch:jar:333-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-tpch:jar:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-parser:jar:tests:333-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-parser:jar:tests:333-SNAPSHOT has not been downloaded from it before.
[ERROR] dependency: io.prestosql:presto-spi:jar:tests:333-SNAPSHOT (test)
[ERROR] 	Cannot access sonatype-nexus-snapshots (https://oss.sonatype.org/content/repositories/snapshots) in offline mode and the artifact io.prestosql:presto-spi:jar:tests:333-SNAPSHOT has not been downloaded from it before.
[ERROR]
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
- :func:`second`
- :func:`sequence`
- :func:`sha1`
- :func:`sha256`
- :func:`sha512`
- :func:`shuffle`
- :func:`sign`
- :func:`simplify_geometry`
- :func:`sin`
- :func:`slice`
- :func:`skewness`
- :ref:`SOME <quantified_comparison_predicates>`
- :func:`split`
- :func:`split_part`
- :func:`split_to_map`
- :func:`split_to_multimap`
- :func:`spooky_hash_v2_32`
- :func:`spooky_hash_v2_64`
- :func:`sqrt`
- :func:`ST_Area`
- :func:`ST_AsBinary`
- :func:`ST_AsText`
- :func:`ST_Boundary`
- :func:`ST_Buffer`
- :func:`ST_Centroid`
- :func:`ST_Contains`
- :func:`ST_ConvexHull`
- :func:`ST_CoordDim`
- :func:`ST_Crosses`
- :func:`ST_Difference`
- :func:`ST_Dimension`
- :func:`ST_Disjoint`
- :func:`ST_Distance`
- :func:`ST_EndPoint`
- :func:`ST_Envelope`
- :func:`ST_EnvelopeAsPts`
- :func:`ST_Equals`
- :func:`ST_ExteriorRing`
- :func:`ST_Geometries`
- :func:`ST_GeometryN`
- :func:`ST_GeometryFromText`
- :func:`ST_GeometryType`
- :func:`ST_GeomFromBinary`
- :func:`ST_InteriorRingN`
- :func:`ST_InteriorRings`
- :func:`ST_Intersection`
- :func:`ST_Intersects`
- :func:`ST_IsClosed`
- :func:`ST_IsEmpty`
- :func:`ST_IsSimple`
- :func:`ST_IsRing`
- :func:`ST_IsValid`
- :func:`ST_Length`
- :func:`ST_LineFromText`
- :func:`ST_LineString`
- :func:`ST_MultiPoint`
- :func:`ST_NumGeometries`
- :func:`ST_NumPoints`
- :func:`ST_Overlaps`
- :func:`ST_Point`
- :func:`ST_PointN`
- :func:`ST_Points`
- :func:`ST_Polygon`
- :func:`ST_Relate`
- :func:`ST_StartPoint`
- :func:`ST_SymDifference`
- :func:`ST_Touches`
- :func:`ST_Union`
- :func:`ST_Within`
- :func:`ST_X`
- :func:`ST_XMax`
- :func:`ST_XMin`
- :func:`ST_Y`
- :func:`ST_YMax`
- :func:`ST_YMin`
- :func:`stddev`
- :func:`stddev_pop`
- :func:`stddev_samp`
- :func:`strpos`
- :func:`substr`
- :func:`substring`
- :func:`sum`

=========================
Release 332 (08 Apr 2020)
=========================

General Changes
---------------

* Fix query failure during planning phase for certain queries involving multiple joins. (:issue:`3149`)
* Fix execution failure for queries involving large ``IN`` predicates on decimal values with precision larger than 18. (:issue:`3191`)
* Fix prepared statements or view creation for queries containing certain nested aliases or ``TABLESAMPLE`` clauses. (:issue:`3250`)
* Fix rare query failure. (:issue:`2981`)
* Ignore trailing whitespace when loading configuration files such as
  ``etc/event-listener.properties`` or ``etc/group-provider.properties``.
  Trailing whitespace in ``etc/config.properties`` and catalog properties
  files files was already ignored. (:issue:`3231`)
* Reduce overhead for internal communication requests. (:issue:`3215`)
* Include filters over all table columns in output of ``EXPLAIN (TYPE IO)``. (:issue:`2743`)
* Support configuring multiple event listeners. The properties files for all the event listeners
  can be specified using the ``event-listener.config-files`` configuration property. (:issue:`3128`)
* Add ``CREATE SCHEMA ... AUTHORIZATION`` syntax to create a schema with specified owner. (:issue:`3066`).
        <version>99</version>
    <version>333-SNAPSHOT</version>
                <version>${project.version}</version>
presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:3545:        MaterializedResult result = computeActual("SHOW FUNCTIONS");
presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java:49:        assertions.assertQuery("SHOW FUNCTIONS LIKE 'split%'",
presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java:61:        assertions.assertQuery("SHOW FUNCTIONS LIKE 'split$_to$_%' ESCAPE '$'",

~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -Dtest=TestStringFunctions -DfailIfNoTests=false 2>&1 | cut -c1-250 | tail -40; git status --short",
 "timeout_s": 1800
}
~~~

**Result 7**

~~~
exit code 0, 213.6s
	at io.prestosql.operator.scalar.AbstractTestFunctions.assertFunction(AbstractTestFunctions.java:90)
	at io.prestosql.operator.scalar.TestStringFunctions.testStartsWith(TestStringFunctions.java:345)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at org.testng.internal.MethodInvocationHelper.invokeMethod(MethodInvocationHelper.java:104)
	at org.testng.internal.Invoker.invokeMethod(Invoker.java:645)
	at org.testng.internal.Invoker.invokeTestMethod(Invoker.java:851)
	at org.testng.internal.Invoker.invokeTestMethods(Invoker.java:1177)
	at org.testng.internal.TestMethodWorker.invokeTestMethods(TestMethodWorker.java:129)
	at org.testng.internal.TestMethodWorker.run(TestMethodWorker.java:112)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:628)
	at java.base/java.lang.Thread.run(Thread.java:829)
Caused by: io.prestosql.spi.PrestoException: Function 'starts_with' not registered
	at io.prestosql.metadata.FunctionResolver.resolveFunction(FunctionResolver.java:136)
	at io.prestosql.metadata.MetadataManager.lambda$resolveFunction$19(MetadataManager.java:1359)
	at java.base/java.util.Optional.orElseGet(Optional.java:369)
	at io.prestosql.metadata.MetadataManager.resolveFunction(MetadataManager.java:1359)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:911)
	... 32 more

[ERROR] Failures:
[ERROR]   TestStringFunctions.testStartsWith:345->AbstractTestFunctions.assertFunction:90 ? Presto
[ERROR] Tests run: 41, Failures: 1, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.0:test (default-test) on project presto-main: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/presto-main/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date]-jvmRun[N].dump, [date].dumpstream and [date]-jvmRun[N].dumpstream.
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :presto-main
 M presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java

~~~

**Assistant**

~~~
The new test fails for the issue's reason: `starts_with` isn't registered. Now the implementation, docs and the registered-functions listing.
~~~

#### 8. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "    @Description(\"Suffix starting at given index\")\n    @ScalarFunction\n    @LiteralParameters(\"x\")\n    @SqlType(\"varchar(x)\")\n    public static Slice substr(",
 "new": "    @Description(\"Determines whether a string starts with a prefix\")\n    @ScalarFunction\n    @LiteralParameters({\"x\", \"y\"})\n    @SqlType(StandardTypes.BOOLEAN)\n    public static boolean startsWith(@SqlType(\"varchar(x)\") Slice string, @SqlType(\"varchar(y)\") Slice prefix)\n    {\n        return string.length() >= prefix.length() && string.equals(0, prefix.length(), prefix, 0, prefix.length());\n    }\n\n    @Description(\"Suffix starting at given index\")\n    @ScalarFunction\n    @LiteralParameters(\"x\")\n    @SqlType(\"varchar(x)\")\n    public static Slice substr("
}
~~~

**Result 8**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "presto-docs/src/main/sphinx/functions/string.rst",
 "old": ".. function:: strpos(string, substring) -> bigint\n",
 "new": ".. function:: starts_with(string, prefix) -> boolean\n\n    Returns whether ``string`` starts with ``prefix``. The comparison is\n    case-sensitive, and an empty ``prefix`` matches any string.\n\n.. function:: strpos(string, substring) -> bigint\n"
}
~~~

**Result 9**

~~~
Edited presto-docs/src/main/sphinx/functions/string.rst (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "presto-docs/src/main/sphinx/functions/list.rst",
 "old": "- :func:`stddev`\n",
 "new": "- :func:`starts_with`\n- :func:`stddev`\n"
}
~~~

**Result 10**

~~~
Edited presto-docs/src/main/sphinx/functions/list.rst (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result",
 "old": " strpos | bigint | varchar(x), varchar(y) | scalar |",
 "new": " starts_with | boolean | varchar(x), varchar(y) | scalar | true | Determines whether a string starts with a prefix |\n strpos | bigint | varchar(x), varchar(y) | scalar |"
}
~~~

**Result 11**

~~~
Edited presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl presto-main -am test -Dtest='TestStringFunctions,TestShowQueries,TestFunctionRegistry,TestGlobalFunctionCatalog,TestMetadataManager' -DfailIfNoTests=false 2>&1 | cut -c1-250 | tail -30; grep -h \"tests=\" presto-main/target/surefire-reports/TEST-*.xml | grep -o '<testsuite .*' | cut -c1-400; git status --short; git diff",
 "timeout_s": 1800
}
~~~

**Result 12**

~~~
exit code 0, 321.8s
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="TestSuite" time="93.955" tests="60" errors="0" skipped="0" failures="0">
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="io.prestosql.operator.scalar.TestStringFunctions" time="82.409" tests="41" errors="0" skipped="0" failures="1">
<testsuite xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://maven.apache.org/surefire/maven-surefire-plugin/xsd/surefire-test-report.xsd" name="io.prestosql.tests.TestVerifyPrestoMainTestSetup" time="1.091" tests="1" errors="0" skipped="0" failures="0">
 M presto-docs/src/main/sphinx/functions/list.rst
 M presto-docs/src/main/sphinx/functions/string.rst
 M presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
 M presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
 M presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result
diff --git a/presto-docs/src/main/sphinx/functions/list.rst b/presto-docs/src/main/sphinx/functions/list.rst
index 3a5760b3f4..bf48a25742 100644
--- a/presto-docs/src/main/sphinx/functions/list.rst
+++ b/presto-docs/src/main/sphinx/functions/list.rst
@@ -390,6 +390,7 @@ S
 - :func:`ST_Y`
 - :func:`ST_YMax`
 - :func:`ST_YMin`
+- :func:`starts_with`
 - :func:`stddev`
 - :func:`stddev_pop`
 - :func:`stddev_samp`
diff --git a/presto-docs/src/main/sphinx/functions/string.rst b/presto-docs/src/main/sphinx/functions/string.rst
index 0f823e1438..158a01c627 100644
--- a/presto-docs/src/main/sphinx/functions/string.rst
+++ b/presto-docs/src/main/sphinx/functions/string.rst
@@ -128,6 +128,11 @@ String Functions
     into key-value pairs. ``keyValueDelimiter`` splits each pair into key and value. The
     values for each key will be in the same order as they appeared in ``string``.

+.. function:: starts_with(string, prefix) -> boolean
+
+    Returns whether ``string`` starts with ``prefix``. The comparison is
+    case-sensitive, and an empty ``prefix`` matches any string.
+
 .. function:: strpos(string, substring) -> bigint

     Returns the starting position of the first instance of ``substring`` in
diff --git a/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java b/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
index eb1297c29b..30aceac599 100644
--- a/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
+++ b/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
@@ -268,6 +268,15 @@ public final class StringFunctions
         return index + 1;
     }

+    @Description("Determines whether a string starts with a prefix")
+    @ScalarFunction
+    @LiteralParameters({"x", "y"})
+    @SqlType(StandardTypes.BOOLEAN)
+    public static boolean startsWith(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice prefix)
+    {
+        return string.length() >= prefix.length() && string.equals(0, prefix.length(), prefix, 0, prefix.length());
+    }
+
     @Description("Suffix starting at given index")
     @ScalarFunction
     @LiteralParameters("x")
diff --git a/presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java b/presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
index 49b6562709..8eb1d860f3 100644
--- a/presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
+++ b/presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
@@ -339,6 +339,41 @@ public class TestStringFunctions
         assertFunction(format("POSITION(%s in %s)", substring, string), BIGINT, expected);
     }

+    @Test
+    public void testStartsWith()
+    {
+        assertFunction("STARTS_WITH('/v1/info', '/v1/')", BOOLEAN, true);
+        assertFunction("STARTS_WITH('/v1/node', '/v1/')", BOOLEAN, true);
+        assertFunction("STARTS_WITH('/v2/node', '/v1/')", BOOLEAN, false);
+
+        assertFunction("STARTS_WITH('foo', 'foo')", BOOLEAN, true);
+        assertFunction("STARTS_WITH('foo', 'foobar')", BOOLEAN, false);
+        assertFunction("STARTS_WITH('foo', 'bar')", BOOLEAN, false);
+        assertFunction("STARTS_WITH('foobar', 'bar')", BOOLEAN, false);
+        assertFunction("STARTS_WITH('foobar', 'FOO')", BOOLEAN, false);
+        assertFunction("STARTS_WITH(' foo', 'foo')", BOOLEAN, false);
+        assertFunction("STARTS_WITH('foo', 'foo ')", BOOLEAN, false);
+
+        // the prefix is literal text, not a LIKE pattern
+        assertFunction("STARTS_WITH('foo', '%')", BOOLEAN, false);
+        assertFunction("STARTS_WITH('foo', 'f_')", BOOLEAN, false);
+
+        assertFunction("STARTS_WITH('foo', '')", BOOLEAN, true);
+        assertFunction("STARTS_WITH('', '')", BOOLEAN, true);
+        assertFunction("STARTS_WITH('', 'foo')", BOOLEAN, false);
+
+        assertFunction("STARTS_WITH(CAST('foobar' AS VARCHAR), CAST('foo' AS VARCHAR))", BOOLEAN, true);
+
+        assertFunction("STARTS_WITH('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', '\u4FE1\u5FF5')", BOOLEAN, true);
+        assertFunction("STARTS_WITH('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', '\u5FF5')", BOOLEAN, false);
+        assertFunction("STARTS_WITH('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', '\u4FE1\u7231')", BOOLEAN, false);
+        assertFunction("STARTS_WITH('\u4FE1\u5FF5,\u7231,\u5E0C\u671B', 'nice')", BOOLEAN, false);
+
+        assertFunction("STARTS_WITH(NULL, '')", BOOLEAN, null);
+        assertFunction("STARTS_WITH('', NULL)", BOOLEAN, null);
+        assertFunction("STARTS_WITH(NULL, NULL)", BOOLEAN, null);
+    }
+
     @Test
     public void testSubstring()
     {
diff --git a/presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result b/presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result
index 7251e35b51..eec2c41b91 100644
--- a/presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result
+++ b/presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result
@@ -11,6 +11,7 @@
  split | array(varchar(x)) | varchar(x), varchar(y) | scalar | true | |
  split | array(varchar(x)) | varchar(x), varchar(y), bigint | scalar | true | |
  split_part | varchar(x) | varchar(x), varchar(y), bigint | scalar | true | Splits a string by a delimiter and returns the specified field (counting from one) |
+ starts_with | boolean | varchar(x), varchar(y) | scalar | true | Determines whether a string starts with a prefix |
  strpos | bigint | varchar(x), varchar(y) | scalar | true | Returns index of first occurrence of a substring (or 0 if not found) |
  strpos | bigint | varchar(x), varchar(y), bigint | scalar | true | Returns index of n-th occurrence of a substring (or 0 if not found) |
  substr | varchar(x) | varchar(x), bigint | scalar | true | Suffix starting at given index |

~~~

**Assistant**

~~~
The suite report shows 0 failures, but the per-class `TestStringFunctions` file still shows 1. I'll check whether that file is left over from the pre-fix run.
~~~

#### 13. bash

~~~
cd /testbed/presto-main/target/surefire-reports; ls -l --time-sort=yes TEST-*.xml 2>/dev/null || ls -lt TEST-*.xml; date; grep -A1 'name="testStartsWith"' TEST-TestSuite.xml; grep -o 'classname="[^"]*"' TEST-TestSuite.xml | sort | uniq -c
~~~

**Result 13**

~~~
exit code 0, 0.6s
-rw-r--r-- 1 root root 40079 Dec 23 02:04 TEST-TestSuite.xml
-rw-r--r-- 1 root root 41425 Dec 23 01:58 TEST-io.prestosql.operator.scalar.TestStringFunctions.xml
-rw-r--r-- 1 root root 33658 Dec 20 15:36 TEST-io.prestosql.tests.TestVerifyPrestoMainTestSetup.xml
Wed Dec 23 02:04:45 UTC 2026
  <testcase name="testStartsWith" classname="io.prestosql.operator.scalar.TestStringFunctions" time="0.608"/>
  <testcase name="testSubstring" classname="io.prestosql.operator.scalar.TestStringFunctions" time="2.098"/>
     13 classname="io.prestosql.metadata.TestFunctionRegistry"
     41 classname="io.prestosql.operator.scalar.TestStringFunctions"
      6 classname="io.prestosql.sql.query.TestShowQueries"

~~~

**Assistant**

~~~
I added `starts_with(string, prefix) -> boolean`, so you can now write `WHERE starts_with(path, '/v1/')` instead of `position('/v1/' in path) = 1`. All 60 tests in the string function, function registry and `SHOW` query test classes pass. I didn't run the rest of the test suite, the product tests or a docs build.

**Behaviour**
- It compares only the first bytes of the string with the prefix, so it doesn't search the whole string or need the `= BIGINT '1'` comparison. I didn't benchmark it against `position`.
- An empty prefix matches any string, the same as `strpos(x, '') = 1`.
- A prefix longer than the string returns false, and a NULL argument returns NULL.
- Matching is case-sensitive, and `%` and `_` are treated as ordinary characters.

**Files changed**
- **Function:** it is in `StringFunctions.java`, next to `strpos`. Like `strpos`, it is declared for `varchar` arguments only.
- **Docs:** I added it to the string functions page and the alphabetical function list.
- **Product tests:** I added it to the expected `show functions` output.
- **Unit tests:** `testStartsWith` in `TestStringFunctions` covers the issue's three paths, the behaviour above and multibyte text. It failed with "Function 'starts_with' not registered" before the change. As a test file change, it won't be part of the patch.

I didn't add a release note, because there is no page for version 333 yet.
~~~

Session completed.
