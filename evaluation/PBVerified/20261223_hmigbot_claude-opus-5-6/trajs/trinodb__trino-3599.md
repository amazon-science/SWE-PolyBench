# trinodb__trino-3599

Local evaluation result: resolved.

Submitted patch SHA-256: `6781a5f4e933ad3a5d519a447ba3ecb4e7972ec2fdecccb8fc4e80dace5e0adf`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rnil "substr" --include=*.java --include=*.rst --include=*.md --include=*.sql . | head -80; grep -n -i "char(\|LiteralParameters\|ScalarFunction\|SqlType\|public static" $(find . -name StringFunctions.java | grep main)
~~~

#### 2. bash

~~~
cd /testbed; f=$(find . -name StringFunctions.java | grep main); echo $f; grep -n -i -A45 "substr" $f | head -230; grep -rn -i "substr" --include=TestStringFunctions.java . | head -80; grep -n -i -B3 -A8 substr $(find . -name string.rst)
~~~

**Result 1**

~~~
exit code 0, 1.2s
ca8922eaeb Update statistics on insert to empty table in Hive connector
9905ef833c Provide backward-compatibility mode for clients
21e3ddf55a Implement parametric timestamp type
./presto-tpch/src/main/java/io/prestosql/plugin/tpch/TpchMetadata.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/state/StateCompiler.java
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpReplaceLambdaFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpReplaceLambdaFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java
./presto-main/src/main/java/io/prestosql/operator/scalar/DataSizeFunctions.java
./presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
./presto-main/src/main/java/io/prestosql/operator/scalar/JsonPathTokenizer.java
./presto-main/src/main/java/io/prestosql/execution/scheduler/FileBasedNetworkTopology.java
./presto-main/src/main/java/io/prestosql/execution/Lifespan.java
./presto-main/src/main/java/io/prestosql/metadata/Signature.java
./presto-main/src/main/java/io/prestosql/dispatcher/DispatchManager.java
./presto-main/src/main/java/io/prestosql/sql/planner/plan/StatisticAggregationsDescriptor.java
./presto-main/src/main/java/io/prestosql/sql/planner/SymbolAllocator.java
./presto-main/src/main/java/io/prestosql/sql/planner/planprinter/PlanPrinter.java
./presto-main/src/main/java/io/prestosql/sql/gen/RowExpressionCompiler.java
./presto-main/src/main/java/io/prestosql/util/DateTimeUtils.java
./presto-main/src/main/java/io/prestosql/server/security/JsonWebTokenAuthenticator.java
./presto-main/src/main/java/io/prestosql/server/security/BasicAuthCredentials.java
./presto-main/src/main/java/io/prestosql/server/PluginDiscovery.java
./presto-main/src/main/java/io/prestosql/server/PrefixObjectNameGeneratorModule.java
./presto-main/src/test/java/io/prestosql/operator/MockExchangeRequestProcessor.java
./presto-main/src/test/java/io/prestosql/operator/BenchmarkScanFilterAndProjectOperator.java
./presto-main/src/test/java/io/prestosql/operator/scalar/TestMapTransformKeysFunction.java
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java
./presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkStringFunctions.java
./presto-main/src/test/java/io/prestosql/operator/scalar/TestArrayMatchFunctions.java
./presto-main/src/test/java/io/prestosql/operator/scalar/TestArrayFilterFunction.java
./presto-main/src/test/java/io/prestosql/operator/window/AbstractTestWindowFunction.java
./presto-main/src/test/java/io/prestosql/sql/gen/BenchmarkPageProcessor2.java
./presto-main/src/test/java/io/prestosql/sql/gen/TestExpressionCompiler.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStartFromEnd_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStartLength_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStart_jmhTest.java
./presto-main/target/generated-test-sources/test-annotations/io/prestosql/operator/scalar/generated/BenchmarkStringFunctions_benchmarkSubstringStartLengthFromEnd_jmhTest.java
./presto-client/src/main/java/io/prestosql/client/KerberosUtil.java
./presto-client/src/main/java/io/prestosql/client/IntervalYearMonth.java
./presto-client/src/main/java/io/prestosql/client/IntervalDayTime.java
./presto-spi/src/main/java/io/prestosql/spi/HostAddress.java
./presto-spi/src/main/java/io/prestosql/spi/type/Decimals.java
./presto-spi/src/main/java/io/prestosql/spi/type/TimeZoneKey.java
./presto-plugin-toolkit/src/main/java/io/prestosql/plugin/base/jmx/ConnectorObjectNameGeneratorModule.java
./presto-plugin-toolkit/src/main/java/io/prestosql/plugin/base/jmx/PrefixObjectNameGeneratorModule.java
./presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java
./presto-parser/src/test/resources/tpch/queries/22.sql
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseListener.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseVisitor.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseParser.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseBaseVisitor.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseBaseListener.java
./presto-parser/target/generated-sources/antlr4/io/prestosql/sql/parser/SqlBaseLexer.java
./presto-parser/target/test-classes/tpch/queries/22.sql
./presto-bigquery/src/main/java/io/prestosql/plugin/bigquery/BigQueryType.java
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpch/q22.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q08.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q85.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q62.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q99.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q15.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q23_2.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q79.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q19.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q45.sql
./presto-benchto-benchmarks/src/main/resources/sql/presto/tpcds/q23_1.sql
./presto-cassandra/src/main/java/io/prestosql/plugin/cassandra/Cassand
...[457 characters omitted]...
-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/storage/FileStorageService.java
./presto-raptor-legacy/src/main/java/io/prestosql/plugin/raptor/legacy/systemtables/ColumnRangesSystemTable.java
./presto-raptor-legacy/src/test/java/io/prestosql/plugin/raptor/legacy/metadata/TestDatabaseShardManager.java
./presto-pinot/src/main/java/io/prestosql/pinot/query/DynamicTableBuilder.java
./presto-pinot/src/main/java/io/prestosql/pinot/query/FilterToPqlConverter.java
./presto-kudu/src/main/java/io/prestosql/plugin/kudu/schema/SchemaEmulationByTableNameConvention.java
27:import io.prestosql.spi.function.LiteralParameters;
29:import io.prestosql.spi.function.ScalarFunction;
32:import io.prestosql.spi.function.SqlType;
69:    @ScalarFunction
70:    @SqlType("varchar(1)")
71:    public static Slice chr(@SqlType(StandardTypes.BIGINT) long codepoint)
82:    @ScalarFunction("codepoint")
83:    @SqlType(StandardTypes.INTEGER)
84:    public static long codepoint(@SqlType("varchar(1)") Slice slice)
92:    @ScalarFunction
93:    @LiteralParameters("x")
94:    @SqlType(StandardTypes.BIGINT)
95:    public static long length(@SqlType("varchar(x)") Slice slice)
101:    @ScalarFunction("length")
102:    @LiteralParameters("x")
103:    @SqlType(StandardTypes.BIGINT)
104:    public static long charLength(@LiteralParameter("x") long x, @SqlType("char(x)") Slice slice)
110:    @ScalarFunction(value = "$space_trimmed_length", hidden = true)
111:    @SqlType(StandardTypes.BIGINT)
112:    public static long spaceTrimmedLength(@SqlType("varchar") Slice slice)
118:    @ScalarFunction
119:    @LiteralParameters({"x", "y"})
120:    @SqlType("varchar(x)")
121:    public static Slice replace(@SqlType("varchar(x)") Slice str, @SqlType("varchar(y)") Slice search)
127:    @ScalarFunction
128:    @LiteralParameters({"x", "y", "z", "u"})
130:    @SqlType("varchar(u)")
131:    public static Slice replace(@SqlType("varchar(x)") Slice str, @SqlType("varchar(y)") Slice search, @SqlType("varchar(z)") Slice replace)
194:    @ScalarFunction
195:    @LiteralParameters("x")
196:    @SqlType("varchar(x)")
197:    public static Slice reverse(@SqlType("varchar(x)") Slice slice)
203:    @ScalarFunction("strpos")
204:    @LiteralParameters({"x", "y"})
205:    @SqlType(StandardTypes.BIGINT)
206:    public static long stringPosition(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice substring)
212:    @ScalarFunction("strpos")
213:    @LiteralParameters({"x", "y"})
214:    @SqlType(StandardTypes.BIGINT)
215:    public static long stringPosition(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice substring, @SqlType(StandardTypes.BIGINT) long instance)
272:    @ScalarFunction
273:    @LiteralParameters("x")
274:    @SqlType("varchar(x)")
275:    public static Slice substr(@SqlType("varchar(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
310:    @ScalarFunction("substr")
311:    @LiteralParameters("x")
312:    @SqlType("char(x)")
313:    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
319:    @ScalarFunction
320:    @LiteralParameters("x")
321:    @SqlType("varchar(x)")
322:    public static Slice substr(@SqlType("varchar(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
368:    @ScalarFunction("substr")
369:    @LiteralParameters("x")
370:    @SqlType("char(x)")
371:    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
376:    @ScalarFunction
377:    @LiteralParameters({"x", "y"})
378:    @SqlType("array(varchar(x))")
379:    public static Block split(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice delimiter)
384:    @ScalarFunction
385:    @LiteralParameters({"x", "y"})
386:    @SqlType("array(varchar(x))")
387:    public static Block split(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice delimiter, @SqlType(StandardTypes.BIGINT) long limit)
423:    @ScalarFunction
424:    @LiteralParameters({"x", "y"})
425:    @SqlType("varchar(x)")
426:    public static Slice splitPart(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice delimiter, @SqlType(StandardTypes.BIGINT) long index)
472:    @ScalarFunction("ltrim")
473:    @LiteralParameters("x")
474:    @SqlType("varchar(x)")
475:    public static Slice leftTrim(@SqlType("varchar(x)") Slice slice)
481:    @ScalarFunction("ltrim")
482:    @LiteralParameters("x")
483:    @SqlType("char(x)")
484:    public static Slice charLeftTrim(@SqlType("char(x)") Slice slice)
490:    @ScalarFunction("rtrim")
491:    @LiteralParameters("x")
492:    @SqlType("varchar(x)")
493:    public static Slice rightTrim(@SqlType("varchar(x)") Slice slice)
499:    @ScalarFunction("rtrim")
500:    @LiteralParameters("x")
501:    @SqlType("char(x)")
502:    public static Slice charRightTrim(@SqlType("char(x)") Slice slice)
508:    @ScalarFunction
509:    @LiteralParameters("x")
510:    @SqlType("varchar(x)")
511:    public static Slice trim(@SqlType("varchar(x)") Slice slice)
517:    @ScalarFunction("trim")
518:    @LiteralParameters("x")
519:    @SqlType("char(x)")
520:    public static Slice charTrim(@SqlType("char(x)") Slice slice)
526:    @ScalarFunction("ltrim")
527:    @LiteralParameters("x")
528:    @SqlType("varchar(x)")
529:    public static Slice leftTrim(@SqlType("varchar(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
535:    @ScalarFunction("ltrim")
536:    @LiteralParameters("x")
537:    @SqlType("char(x)")
538:    public static Slice charLeftTrim(@SqlType("char(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
544:    @ScalarFunction("rtrim")
545:    @LiteralParameters("x")
546:    @SqlType("varchar(x)")
547:    public static Slice rightTrim(@SqlType("varchar(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
553:    @ScalarFunction("rtrim")
554:    @LiteralParameters("x")
555:    @SqlType("char(x)")
556:    public static Slice charRightTrim(@SqlType("char(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
562:    @ScalarFunction("trim")
563:    @LiteralParameters("x")
564:    @SqlType("varchar(x)")
565:    public static Slice trim(@SqlType("varchar(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
571:    @ScalarFunction("trim")
572:    @LiteralParameters("x")
573:    @SqlType("char(x)")
574:    public static Slice charTrim(@SqlType("char(x)") Slice slice, @SqlType(CodePointsType.NAME) int[] codePointsToTrim)
580:    @LiteralParameters("x")
581:    @SqlType(CodePointsType.NAME)
582:    public static int[] castVarcharToCodePoints(@SqlType("varchar(x)") Slice slice)
588:    @SqlType(CodePointsType.NAME)
589:    @LiteralParameters("x")
590:    public static int[] castCharToCodePoints(@LiteralParameter("x") Long charLength, @SqlType("char(x)") Slice slice)
621:    @ScalarFunction
622:    @LiteralParameters("x")
623:    @SqlType("varchar(x)")
624:    public static Slice lower(@SqlType("varchar(x)") Slice slice)
630:    @ScalarFunction("lower")
631:    @LiteralParameters("x")
632:    @SqlType("char(x)")
633:    public static Slice charLower(@SqlType("char(x)") Slice slice)
639:    @ScalarFunction
640:    @LiteralParameters("x")
641:    @SqlType("varchar(x)")
642:    public static Slice upper(@SqlType("varchar(x)") Slice slice)
648:    @ScalarFunction("upper")
649:    @LiteralParameters("x")
650:    @SqlType("char(x)")
651:    public static Slice charUpper(@SqlType("char(x)") Slice slice)
710:    @ScalarFunction("lpad")
711:    @LiteralParameters({"x", "y"})
712:    @SqlType(StandardTypes.VARCHAR)
713:    public static Slice leftPad(@SqlType("varchar(x)") Slice text, @SqlType(StandardTypes.BIGINT) long targetLength, @SqlType("varchar(y)") Slice padString)
719:    @ScalarFunction("rpad")
720:    @LiteralParameters({"x", "y"})
721:    @SqlType(StandardTypes.VARCHAR)
722:    public static Slice rightPad(@SqlType("varchar(x)") Slice text, @SqlType(StandardTypes.BIGINT) long targetLength, @SqlType("varchar(y)") Slice padString)
728:    @ScalarFunction
729:    @LiteralParameters({"x", "y"})
730:    @SqlType(StandardTypes.BIGINT)
731:    public static long levenshteinDistance(@SqlType("varchar(x)") Slice left, @SqlType("varchar(y)") Slice right)
780:    @ScalarFunction
781:    @LiteralParameters({"x", "y"})
782:    @SqlType(StandardTypes.BIGINT)
783:    public static long hammingDistance(@SqlType("varchar(x)") Slice left, @SqlType("varchar(y)") Slice right)
811:    @ScalarFunction
812:    @LiteralParameters({"x", "y"})
813:    @SqlType(StandardTypes.VARCHAR)
814:    public static Slice normalize(@SqlType("varchar(x)") Slice slice, @SqlType("varchar(y)") Slice form)
827:    @ScalarFunction
828:    @SqlType(StandardTypes.VARCHAR)
829:    public static Slice fromUtf8(@SqlType(StandardTypes.VARBINARY) Slice slice)
835:    @ScalarFunction
836:    @LiteralParameters("x")
837:    @SqlType(StandardTypes.VARCHAR)
838:    public static Slice fromUtf8(@SqlType(StandardTypes.VARBINARY) Slice slice, @SqlType("varchar(x)") Slice replacementCharacter)
861:    @ScalarFunction
862:    @SqlType(StandardTypes.VARCHAR)
863:    public static Slice fromUtf8(@SqlType(StandardTypes.VARBINARY) Slice slice, @SqlType(StandardTypes.BIGINT) long replacementCodePoint)
872:    @ScalarFunction
873:    @LiteralParameters("x")
874:    @SqlType(StandardTypes.VARBINARY)
875:    public static Slice toUtf8(@SqlType("varchar(x)") Slice slice)
882:    @ScalarFunction
883:    @LiteralParameters({"x", "y", "u"})
885:    @SqlType("char(u)")
886:    public static Slice concat(@LiteralParameter("x") Long x, @SqlType("char(x)") Slice left, @SqlType("char(y)") Slice right)
904:    @ScalarFunction
905:    @LiteralParameters({"x", "y"})
906:    @SqlType(StandardTypes.BOOLEAN)
907:    public static boolean startsWith(@SqlType("varchar(x)") Slice source, @SqlType("varchar(y)") Slice prefix)

~~~

**Result 2**

~~~
exit code 0, 0.2s
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
202:    @Description("Returns index of first occurrence of a substring (or 0 if not found)")
203-    @ScalarFunction("strpos")
204-    @LiteralParameters({"x", "y"})
205-    @SqlType(StandardTypes.BIGINT)
206:    public static long stringPosition(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice substring)
207-    {
208:        return stringPosition(string, substring, 1);
209-    }
210-
211:    @Description("Returns index of n-th occurrence of a substring (or 0 if not found)")
212-    @ScalarFunction("strpos")
213-    @LiteralParameters({"x", "y"})
214-    @SqlType(StandardTypes.BIGINT)
215:    public static long stringPosition(@SqlType("varchar(x)") Slice string, @SqlType("varchar(y)") Slice substring, @SqlType(StandardTypes.BIGINT) long instance)
216-    {
217-        if (instance < 0) {
218:            return stringPositionFromEnd(string, substring, abs(instance));
219-        }
220:        return stringPositionFromStart(string, substring, instance);
221-    }
222-
223:    private static long stringPositionFromStart(Slice string, Slice substring, long instance)
224-    {
225-        if (instance <= 0) {
226-            throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "'instance' must be a positive or negative number.");
227-        }
228:        if (substring.length() == 0) {
229-            return 1;
230-        }
231-
232-        int foundInstances = 0;
233-        int index = -1;
234-        do {
235-            // step forwards through string
236:            index = string.indexOf(substring, index + 1);
237-            if (index < 0) {
238-                return 0;
239-            }
240-            foundInstances++;
241-        }
242-        while (foundInstances < instance);
243-
244-        return countCodePoints(string, 0, index) + 1;
245-    }
246-
247:    private static long stringPositionFromEnd(Slice string, Slice substring, long instance)
248-    {
249-        if (instance <= 0) {
250-            throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "'instance' must be a positive or negative number.");
251-        }
252:        if (substring.length() == 0) {
253-            return 1;
254-        }
255-
256-        int foundInstances = 0;
257-        int index = string.length();
258-        do {
259-            // step backwards through string
260:            index = string.toStringUtf8().lastIndexOf(substring.toStringUtf8(), index - 1);
261-            if (index < 0) {
262-                return 0;
263-            }
264-            foundInstances++;
265-        }
266-        while (foundInstances < instance);
267-
268-        return index + 1;
269-    }
270-
271-    @Description("Suffix starting at given index")
272-    @ScalarFunction
273-    @LiteralParameters("x")
274-    @SqlType("varchar(x)")
275:    public static Slice substr(@SqlType("varchar(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
276-    {
277-        if ((start == 0) || utf8.length() == 0) {
278-            return Slices.EMPTY_SLICE;
279-        }
280-
281-        int startCodePoint = Ints.saturatedCast(start);
282-
283-        if (startCodePoint > 0) {
284-            int indexStart = offsetOfCodePoint(utf8, startCodePoint - 1);
285-            if (indexStart < 0) {
286-                // before beginning of string
287-                return Slices.EMPTY_SLICE;
288-            }
289-            int indexEnd = utf8.length();
290-
291-            return utf8.slice(indexStart, indexEnd - indexStart);
292-        }
293-
294-        // negative start is relative to end of string
295-        int codePoints = countCodePoints(utf8);
296-        startCodePoint += codePoints;
297-
298-        // before beginning of string
299-        if (startCodePoint < 0) {
300-            return Slices.EMPTY_SLICE;
301-        }
302-
303-        int indexStart = offsetOfCodePoint(utf8, startCodePoint);
304-        int indexEnd = utf8.length();
305-
306-        return utf8.slice(indexStart, indexEnd - indexStart);
307-    }
308-
309-    @Description("Suffix starting at given index")
310:    @ScalarFunction("substr")
311-    @LiteralParameters("x")
312-    @SqlType("char(x)")
313:    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
314-    {
315:        return substr(utf8, start);
316-    }
317-
318:    @Description("Substring of given length starting at an index")
319-    @ScalarFunction
320-    @LiteralParameters("x")
321-    @SqlType("varchar(x)")
322:    public static Slice substr(@SqlType("varchar(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
323-    {
324-        if (start == 0 || (length <= 0) || (utf8.length() == 0)) {
325-            return Slices.EMPTY_SLICE;
326-        }
327-
328-        int startCodePoint = Ints.saturatedCast(start);
329-        int lengthCodePoints = Ints.saturatedCast(length);
330-
331-        if (startCodePoint > 0) {
332-            int indexStart = offsetOfCodePoint(utf8, startCodePoint - 1);
333-            if (indexStart < 0) {
334-                // before beginning of string
335-                return Slices.EMPTY_SLICE;
336-            }
337-            int indexEnd = offsetOfCodePoint(utf8, indexStart, lengthCodePoints);
338-            if (indexEnd < 0) {
339-                // after end of string
340-                indexEnd = utf8.length();
341-            }
342-
343-            return utf8.slice(indexStart, indexEnd - indexStart);
344-        }
345-
346-        // negative start is relative to end of string
347-        int codePoints = countCodePoints(utf8);
348-        startCodePoint += codePoints;
349-
350-        // before beginning of string
351-        if (startCodePoint < 0) {
352-            return Slices.EMPTY_SLICE;
353-        }
354-
355-        int indexStart = offsetOfCodePoint(utf8, startCodePoint);
356-        int indexEnd;
357-        if (startCodePoi
...[7258 characters omitted]...
alar/TestStringFunctions.java:376:        assertFunction("SUBSTRING('Quadratically' FROM 0)", createVarcharType(13), "");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:378:        assertFunction("SUBSTRING('Quadratically' FROM 5 FOR 6)", createVarcharType(13), "ratica");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:379:        assertFunction("SUBSTRING('Quadratically' FROM 5 FOR 50)", createVarcharType(13), "ratically");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:381:        // Test SUBSTRING for non-ASCII
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:382:        assertFunction("SUBSTRING('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' FROM 1 FOR 1)", createVarcharType(7), "\u4FE1");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:383:        assertFunction("SUBSTRING('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' FROM 3 FOR 5)", createVarcharType(7), ",\u7231,\u5E0C\u671B");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:384:        assertFunction("SUBSTRING('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' FROM 4)", createVarcharType(7), "\u7231,\u5E0C\u671B");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:385:        assertFunction("SUBSTRING('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' FROM -2)", createVarcharType(7), "\u5E0C\u671B");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:386:        assertFunction("SUBSTRING('\uD801\uDC2Dend' FROM 1 FOR 1)", createVarcharType(4), "\uD801\uDC2D");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:387:        assertFunction("SUBSTRING('\uD801\uDC2Dend' FROM 2 FOR 3)", createVarcharType(4), "end");
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:391:    public void testCharSubstring()
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:393:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5)", createCharType(13), padRight("ratically", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:394:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 50)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:395:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -5)", createCharType(13), padRight("cally", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:396:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -50)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:397:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 0)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:399:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 6)", createCharType(13), padRight("ratica", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:400:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 10)", createCharType(13), padRight("ratically", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:401:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 50)", createCharType(13), padRight("ratically", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:402:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 50, 10)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:403:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 4)", createCharType(13), padRight("call", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:404:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 40)", createCharType(13), padRight("cally", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:405:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -50, 4)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:406:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 0, 4)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:407:        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 0)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:409:        assertFunction("SUBSTR(CAST('abc def' AS CHAR(7)), 1, 4)", createCharType(7), padRight("abc", 7));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:411:        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5)", createCharType(13), padRight("ratically", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:412:        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 50)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:413:        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -5)", createCharType(13), padRight("cally", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:414:        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -50)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:415:        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 0)", createCharType(13), padRight("", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:417:        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 6)", createCharType(13), padRight("ratica", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:418:        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 50)", createCharType(13), padRight("ratically", 13));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:420:        // Test SUBSTRING for non-ASCII
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:421:        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM 1 FOR 1)", createCharType(7), padRight("\u4FE1", 7));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:422:        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM 3 FOR 5)", createCharType(7), padRight(",\u7231,\u5E0C\u671B", 7));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:423:        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM 4)", createCharType(7), padRight("\u7231,\u5E0C\u671B", 7));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:424:        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM -2)", createCharType(7), padRight("\u5E0C\u671B", 7));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:425:        assertFunction("SUBSTRING(CAST('\uD801\uDC2Dend' AS CHAR(4)) FROM 1 FOR 1)", createCharType(4), padRight("\uD801\uDC2D", 4));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:426:        assertFunction("SUBSTRING(CAST('\uD801\uDC2Dend' AS CHAR(4)) FROM 2 FOR 3)", createCharType(4), padRight("end", 4));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:427:        assertFunction("SUBSTRING(CAST('\uD801\uDC2Dend' AS CHAR(40)) FROM 2 FOR 3)", createCharType(40), padRight("end", 40));
128-    into key-value pairs. ``keyValueDelimiter`` splits each pair into key and value. The
129-    values for each key will be in the same order as they appeared in ``string``.
130-
131:.. function:: strpos(string, substring) -> bigint
132-
133:    Returns the starting position of the first instance of ``substring`` in
134-    ``string``. Positions start with ``1``. If not found, ``0`` is returned.
135-
136:.. function:: strpos(string, substring, instance) -> bigint
137-
138:    Returns the position of the N-th ``instance`` of ``substring`` in ``string``.
139-    When ``instance`` is a negative number the search will start from the end of ``string``.
140-    Positions start with ``1``. If not found, ``0`` is returned.
141-
142:.. function:: position(substring IN string) -> bigint
143-
144:    Returns the starting position of the first instance of ``substring`` in
145-    ``string``. Positions start with ``1``. If not found, ``0`` is returned.
146-
147:.. function:: starts_with(string, substring) -> boolean
148-
149:    Tests whether ``substring`` is a prefix of ``string``.
150-
151:.. function:: substr(string, start) -> varchar
152-
153-    Returns the rest of ``string`` from the starting position ``start``.
154-    Positions start with ``1``. A negative starting position is interpreted
155-    as being relative to the end of the string.
156-
157:.. function:: substr(string, start, length) -> varchar
158-
159:    Returns a substring from ``string`` of length ``length`` from the starting
160-    position ``start``. Positions start with ``1``. A negative starting
161-    position is interpreted as being relative to the end of the string.
162-
163-.. function:: trim(string) -> varchar
164-
165-    Removes leading and trailing whitespace from ``string``.
166-
167-.. function:: upper(string) -> varchar

~~~

#### 3. bash

~~~
cd /testbed; f=presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java; sed -n 14,108p $f; sed -n 355,375p $f; sed -n 578,620p $f; sed -n 880,905p $f; cat presto-main/src/main/java/io/prestosql/type/CharOperators.java presto-main/src/main/java/io/prestosql/type/VarcharOperators.java| grep -n -i -A12 "CAST"; grep -rn "charToVarchar\|CHAR_TO_VARCHAR" --include=*.java . | head; cat presto-spi/src/main/java/io/prestosql/spi/type/Chars.java | sed -n 30,200p
~~~

**Result 3**

~~~
exit code 0, 0.3s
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


    @ScalarOperator(OperatorType.CAST)
    @LiteralParameters("x")
    @SqlType(CodePointsType.NAME)
    public static int[] castVarcharToCodePoints(@SqlType("varchar(x)") Slice slice)
    {
        return castToCodePoints(slice);
    }

    @ScalarOperator(OperatorType.CAST)
    @SqlType(CodePointsType.NAME)
    @LiteralParameters("x")
    public static int[] castCharToCodePoints(@LiteralParameter("x") Long charLength, @SqlType("char(x)") Slice slice)
    {
        return castToCodePoints(padSpaces(slice, charLength.intValue()));
    }

    private static int[] castToCodePoints(Slice slice)
    {
        int[] codePoints = new int[safeCountCodePoints(slice)];
        int position = 0;
        for (int index = 0; index < codePoints.length; index++) {
            codePoints[index] = getCodePointAt(slice, position);
            position += lengthOfCodePoint(slice, position);
        }
        return codePoints;
    }

    private static int safeCountCodePoints(Slice slice)
    {
        int codePoints = 0;
        for (int position = 0; position < slice.length(); ) {
            int codePoint = tryGetCodePointAt(slice, position);
            if (codePoint < 0) {
                throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "Invalid UTF-8 encoding in characters: " + slice.toStringUtf8());
            }
            position += lengthOfCodePoint(codePoint);
            codePoints++;
        }
        return codePoints;
    }

    @Description("Converts the string to lower case")
    // TODO: implement N arguments
...[2757 characters omitted]...
99-
--
301:    @ScalarOperator(CAST)
302-    @SqlType(StandardTypes.DOUBLE)
303:    public static double castToDouble(@SqlType("varchar(x)") Slice slice)
304-    {
305-        try {
306-            return Double.parseDouble(slice.toStringUtf8());
307-        }
308-        catch (Exception e) {
309:            throw new PrestoException(INVALID_CAST_ARGUMENT, format("Cannot cast '%s' to DOUBLE", slice.toStringUtf8()));
310-        }
311-    }
312-
313-    @LiteralParameters("x")
314:    @ScalarOperator(CAST)
315-    @SqlType(StandardTypes.REAL)
316:    public static long castToFloat(@SqlType("varchar(x)") Slice slice)
317-    {
318-        try {
319-            return Float.floatToIntBits(Float.parseFloat(slice.toStringUtf8()));
320-        }
321-        catch (Exception e) {
322:            throw new PrestoException(INVALID_CAST_ARGUMENT, format("Cannot cast '%s' to REAL", slice.toStringUtf8()));
323-        }
324-    }
325-
326-    @LiteralParameters("x")
327:    @ScalarOperator(CAST)
328-    @SqlType(StandardTypes.BIGINT)
329:    public static long castToBigint(@SqlType("varchar(x)") Slice slice)
330-    {
331-        try {
332-            return Long.parseLong(slice.toStringUtf8());
333-        }
334-        catch (Exception e) {
335:            throw new PrestoException(INVALID_CAST_ARGUMENT, format("Cannot cast '%s' to BIGINT", slice.toStringUtf8()));
336-        }
337-    }
338-
339-    @LiteralParameters("x")
340:    @ScalarOperator(CAST)
341-    @SqlType(StandardTypes.INTEGER)
342:    public static long castToInteger(@SqlType("varchar(x)") Slice slice)
343-    {
344-        try {
345-            return Integer.parseInt(slice.toStringUtf8());
346-        }
347-        catch (Exception e) {
348:            throw new PrestoException(INVALID_CAST_ARGUMENT, format("Cannot cast '%s' to INT", slice.toStringUtf8()));
349-        }
350-    }
351-
352-    @LiteralParameters("x")
353:    @ScalarOperator(CAST)
354-    @SqlType(StandardTypes.SMALLINT)
355:    public static long castToSmallint(@SqlType("varchar(x)") Slice slice)
356-    {
357-        try {
358-            return Short.parseShort(slice.toStringUtf8());
359-        }
360-        catch (Exception e) {
361:            throw new PrestoException(INVALID_CAST_ARGUMENT, format("Cannot cast '%s' to SMALLINT", slice.toStringUtf8()));
362-        }
363-    }
364-
365-    @LiteralParameters("x")
366:    @ScalarOperator(CAST)
367-    @SqlType(StandardTypes.TINYINT)
368:    public static long castToTinyint(@SqlType("varchar(x)") Slice slice)
369-    {
370-        try {
371-            return Byte.parseByte(slice.toStringUtf8());
372-        }
373-        catch (Exception e) {
374:            throw new PrestoException(INVALID_CAST_ARGUMENT, format("Cannot cast '%s' to TINYINT", slice.toStringUtf8()));
375-        }
376-    }
377-
378-    @LiteralParameters("x")
379:    @ScalarOperator(CAST)
380-    @SqlType(StandardTypes.VARBINARY)
381:    public static Slice castToBinary(@SqlType("varchar(x)") Slice slice)
382-    {
383-        return slice;
384-    }
385-
386-    @LiteralParameters("x")
387-    @ScalarOperator(HASH_CODE)
388-    @SqlType(StandardTypes.BIGINT)
389-    public static long hashCode(@SqlType("varchar(x)") Slice value)
390-    {
391-        return xxHash64(value);
392-    }
393-
./presto-main/src/main/java/io/prestosql/operator/scalar/CharacterStringCasts.java:47:    public static Slice varcharToVarcharCast(@LiteralParameter("x") Long x, @LiteralParameter("y") Long y, @SqlType("varchar(x)") Slice slice)
./presto-main/src/main/java/io/prestosql/operator/scalar/CharacterStringCasts.java:81:    public static Slice charToVarcharCast(@LiteralParameter("x") Long x, @LiteralParameter("y") Long y, @SqlType("char(x)") Slice slice)
./presto-main/src/test/java/io/prestosql/type/TestCharacterStringCasts.java:30:    public void testVarcharToVarcharCast()
./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java:859:    public void testVarcharToVarcharX()
./presto-main/src/test/java/io/prestosql/metadata/TestPolymorphicScalarFunction.java:33:import static io.prestosql.metadata.TestPolymorphicScalarFunction.TestMethods.VARCHAR_TO_VARCHAR_RETURN_VALUE;
./presto-main/src/test/java/io/prestosql/metadata/TestPolymorphicScalarFunction.java:145:                        .implementation(methodsGroup -> methodsGroup.methods("varcharToVarcharCreateSliceWithExtraParameterLength"))
./presto-main/src/test/java/io/prestosql/metadata/TestPolymorphicScalarFunction.java:171:                        .implementation(methodsGroup -> methodsGroup.methods("varcharToVarchar")))
./presto-main/src/test/java/io/prestosql/metadata/TestPolymorphicScalarFunction.java:176:        assertEquals(slice, VARCHAR_TO_VARCHAR_RETURN_VALUE);
./presto-main/src/test/java/io/prestosql/metadata/TestPolymorphicScalarFunction.java:195:                        .implementation(methodsGroup -> methodsGroup.methods("varcharToVarchar")))
./presto-main/src/test/java/io/prestosql/metadata/TestPolymorphicScalarFunction.java:200:        assertEquals(slice, VARCHAR_TO_VARCHAR_RETURN_VALUE);
        return type instanceof CharType;
    }

    public static Slice padSpaces(Slice slice, CharType charType)
    {
        requireNonNull(charType, "charType is null");
        return padSpaces(slice, charType.getLength());
    }

    public static Slice padSpaces(Slice slice, int length)
    {
        int textLength = countCodePoints(slice);

        if (textLength > length) {
            throw new IllegalArgumentException("pad length is smaller than slice length");
        }

        if (textLength == length) {
            return slice;
        }

        int bufferSize = slice.length() + length - textLength;
        Slice buffer = Slices.allocate(bufferSize);

        buffer.setBytes(0, slice);

        for (int i = slice.length(); i < bufferSize; ++i) {
            buffer.setByte(i, ' ');
        }

        return buffer;
    }

    /**
     * Pads String with spaces to given {@code CharType}'s length in code points.
     * <p>
     * Note: unlike {@code com.google.common.base.Strings#padEnd(java.lang.String, int, char)},
     * this respects code points encoded as UTF-16 surrogate pairs.
     */
    public static String padSpaces(String value, CharType charType)
    {
        int length = charType.getLength();
        int textLength = value.codePointCount(0, value.length());

        if (textLength > length) {
            throw new IllegalArgumentException("pad length is smaller than text length");
        }

        if (textLength == length) {
            return value;
        }

        StringBuilder builder = new StringBuilder(value.length() + (length - textLength));
        builder.append(value);
        for (int i = textLength; i < length; i++) {
            builder.append(' ');
        }

        return builder.toString();
    }

    public static Slice truncateToLengthAndTrimSpaces(Slice slice, Type type)
    {
        requireNonNull(type, "type is null");
        if (!isCharType(type)) {
            throw new IllegalArgumentException("type must be the instance of CharType");
        }
        return truncateToLengthAndTrimSpaces(slice, CharType.class.cast(type));
    }

    public static Slice truncateToLengthAndTrimSpaces(Slice slice, CharType charType)
    {
        requireNonNull(charType, "charType is null");
        return truncateToLengthAndTrimSpaces(slice, charType.getLength());
    }

    public static Slice truncateToLengthAndTrimSpaces(Slice slice, int maxLength)
    {
        requireNonNull(slice, "slice is null");
        if (maxLength < 0) {
            throw new IllegalArgumentException("Max length must be greater or equal than zero");
        }
        return trimTrailingSpaces(truncateToLength(slice, maxLength));
    }

    public static Slice trimTrailingSpaces(Slice slice)
    {
        requireNonNull(slice, "slice is null");
        return slice.slice(0, byteCountWithoutTrailingSpace(slice, 0, slice.length()));
    }

    public static int byteCountWithoutTrailingSpace(Slice slice, int offset, int length)
    {
        requireNonNull(slice, "slice is null");
        if (length < 0) {
            throw new IllegalArgumentException("length must be greater than or equal to zero");
        }
        if (offset < 0 || offset + length > slice.length()) {
            throw new IllegalArgumentException("invalid offset/length");
        }
        for (int i = length + offset; i > offset; i--) {
            if (slice.getByte(i - 1) != ' ') {
                return i - offset;
            }
        }
        return 0;
    }

    public static int byteCountWithoutTrailingSpace(Slice slice, int offset, int length, int codePointCount)
    {
        int truncatedLength = byteCount(slice, offset, length, codePointCount);
        return byteCountWithoutTrailingSpace(slice, offset, truncatedLength);
    }

    public static int compareChars(Slice left, Slice right)
    {
        if (left.length() < right.length()) {
            return compareCharsShorterToLonger(left, right);
        }
        else {
            return -compareCharsShorterToLonger(right, left);
        }
    }

    private static int compareCharsShorterToLonger(Slice shorter, Slice longer)
    {
        for (int i = 0; i < shorter.length(); ++i) {
            int result = compareUnsignedBytes(shorter.getByte(i), longer.getByte(i));
            if (result != 0) {
                return result;
            }
        }

        for (int i = shorter.length(); i < longer.length(); ++i) {
            int result = compareUnsignedBytes((byte) ' ', longer.getByte(i));
            if (result != 0) {
                return result;
            }
        }
        return 0;
    }

    private static int compareUnsignedBytes(byte thisByte, byte thatByte)
    {
        return unsignedByteToInt(thisByte) - unsignedByteToInt(thatByte);
    }

    private static int unsignedByteToInt(byte thisByte)
    {
        return thisByte & 0xFF;
    }
}

~~~

#### 4. bash

~~~
cd /testbed; grep -rn "charSubstr\|StringFunctions.substr\|StringFunctions\.\*" --include=*.java . | grep -v /target/; echo ---; sed -n 385,430p presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java; echo ---; grep -rniE "substr(ing)?\(" --include=Test*.java --include=Abstract*.java --include=*.sql --include=*.sql --include=*.test --include=*.result . | grep -v /target/ | grep -v "TestStringFunctions\|benchto" | grep -v "\.substring(" | cut -c1-260| head -80; echo; grep -rn -i "substr" presto-parser/src/main/java/io/prestosql/sql/parser/AstBuilder.java; ls presto-docs/src/main/sphinx/release | tail -5; ls presto-docs/src/main/sphinx/release* | grep -n 33; grep -n -i "char" presto-docs/src/main/sphinx/language/types.rst
~~~

**Result 4**

~~~
exit code 0, 0.4s
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java:313:    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java:371:    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
./presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkStringFunctions.java:44:import static io.prestosql.operator.scalar.StringFunctions.substr;
./presto-main/src/test/java/io/prestosql/sql/gen/TestExpressionCompiler.java:1447:                        expected = StringFunctions.substr(utf8Slice(value), start, length).toStringUtf8();
---
        assertFunction("SUBSTRING('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' FROM -2)", createVarcharType(7), "\u5E0C\u671B");
        assertFunction("SUBSTRING('\uD801\uDC2Dend' FROM 1 FOR 1)", createVarcharType(4), "\uD801\uDC2D");
        assertFunction("SUBSTRING('\uD801\uDC2Dend' FROM 2 FOR 3)", createVarcharType(4), "end");
    }

    @Test
    public void testCharSubstring()
    {
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5)", createCharType(13), padRight("ratically", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 50)", createCharType(13), padRight("", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -5)", createCharType(13), padRight("cally", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -50)", createCharType(13), padRight("", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 0)", createCharType(13), padRight("", 13));

        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 6)", createCharType(13), padRight("ratica", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 10)", createCharType(13), padRight("ratically", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 50)", createCharType(13), padRight("ratically", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 50, 10)", createCharType(13), padRight("", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 4)", createCharType(13), padRight("call", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 40)", createCharType(13), padRight("cally", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), -50, 4)", createCharType(13), padRight("", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 0, 4)", createCharType(13), padRight("", 13));
        assertFunction("SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 0)", createCharType(13), padRight("", 13));

        assertFunction("SUBSTR(CAST('abc def' AS CHAR(7)), 1, 4)", createCharType(7), padRight("abc", 7));

        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5)", createCharType(13), padRight("ratically", 13));
        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 50)", createCharType(13), padRight("", 13));
        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -5)", createCharType(13), padRight("cally", 13));
        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -50)", createCharType(13), padRight("", 13));
        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 0)", createCharType(13), padRight("", 13));

        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 6)", createCharType(13), padRight("ratica", 13));
        assertFunction("SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 50)", createCharType(13), padRight("ratically", 13));
        //
        // Test SUBSTRING for non-ASCII
        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM 1 FOR 1)", createCharType(7), padRight("\u4FE1", 7));
        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM 3 FOR 5)", createCharType(7), padRight(",\u7231,\u5E0C\u671B", 7));
        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM 4)", createCharType(7), padRight("\u7231,\u5E0C\u671B", 7));
        assertFunction("SUBSTRING(CAST('\u4FE1\u5FF5,\u7231,\u5E0C\u671B' AS CHAR(7)) FROM -2)", createCharType(7), padRight("\u5E0C\u671B", 7));
        assertFunction("SUBSTRING(CAST('\uD801\uDC2Dend' AS CHAR(4)) FROM 1 FOR 1)", createCharType(4), padRight("\uD801\uDC2D", 4));
        assertFunction("SUBSTRING(CAST('\uD801\uDC2Dend' AS CHAR(4)) FROM 2 FOR 3)", createCharType(4), padRight("end", 4));
        assertFunction("SUBSTRING(CAST('\uD801\uDC2Dend' AS CHAR(40)) FROM 2 FOR 3)", createCharType(40), padRight("end", 40));
    }

    @Test
---
./presto-main/src/test/java/io/prestosql/operator/scalar/TestMapTransformKeysFunction.java:75:        assertInvalidFunction("transform_keys(map(ARRAY['abc1', 'cba2', 'abc3'], ARRAY [1, 2, 3]), (k, v) -> substr(k, 1, 3))", "Duplicate keys (abc) are not allowed"
./presto-main/src/test/java/io/prestosql/operator/scalar/TestMapTransformKeysFunction.java:132:                "transform_keys(map(ARRAY [25, 26, 27], ARRAY ['abc', 'def', 'xyz']), (k, v) -> to_base(k, 16) || substr(v, 1, 1))",
./presto-main/src/test/java/io/prestosql/operator/scalar/TestMapTransformKeysFunction.java:153:                "transform_keys(map(ARRAY [25.5E0, 26.5E0, 27.5E0], ARRAY ['abc', 'def', 'xyz']), (k, v) -> CAST(k AS VARCHAR) || substr(v, 1, 1))",
./presto-main/src/test/java/io/prestosql/operator/scalar/TestMapTransformKeysFunction.java:177:                "transform_keys(map(ARRAY [false, true], ARRAY ['abc', 'def']), (k, v) -> if(k, substr(v, 1, 2), substr(v, 1, 1)))",
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:369:    public void testVarbinarySubstring()
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java
...[1320 characters omitted]...
       assertFunction("SUBSTR(VARBINARY 'Quadratically', 5, 50)", VARBINARY, sqlVarbinary("ratically"));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:380:        assertFunction("SUBSTR(VARBINARY 'Quadratically', 50, 10)", VARBINARY, sqlVarbinary(""));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:381:        assertFunction("SUBSTR(VARBINARY 'Quadratically', -5, 4)", VARBINARY, sqlVarbinary("call"));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:382:        assertFunction("SUBSTR(VARBINARY 'Quadratically', -5, 40)", VARBINARY, sqlVarbinary("cally"));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:383:        assertFunction("SUBSTR(VARBINARY 'Quadratically', -50, 4)", VARBINARY, sqlVarbinary(""));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:384:        assertFunction("SUBSTR(VARBINARY 'Quadratically', 0, 4)", VARBINARY, sqlVarbinary(""));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:385:        assertFunction("SUBSTR(VARBINARY 'Quadratically', 5, 0)", VARBINARY, sqlVarbinary(""));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:387:        assertFunction("SUBSTRING(VARBINARY 'Quadratically' FROM 5)", VARBINARY, sqlVarbinary("ratically"));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:388:        assertFunction("SUBSTRING(VARBINARY 'Quadratically' FROM 50)", VARBINARY, sqlVarbinary(""));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:389:        assertFunction("SUBSTRING(VARBINARY 'Quadratically' FROM -5)", VARBINARY, sqlVarbinary("cally"));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:390:        assertFunction("SUBSTRING(VARBINARY 'Quadratically' FROM -50)", VARBINARY, sqlVarbinary(""));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:391:        assertFunction("SUBSTRING(VARBINARY 'Quadratically' FROM 0)", VARBINARY, sqlVarbinary(""));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:393:        assertFunction("SUBSTRING(VARBINARY 'Quadratically' FROM 5 FOR 6)", VARBINARY, sqlVarbinary("ratica"));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:394:        assertFunction("SUBSTRING(VARBINARY 'Quadratically' FROM 5 FOR 50)", VARBINARY, sqlVarbinary("ratically"));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:397:        assertFunction("SUBSTRING(X'4FE15FF5' FROM 1 FOR 1)", VARBINARY, sqlVarbinary(0x4F));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:398:        assertFunction("SUBSTRING(X'4FE15FF5' FROM 2 FOR 2)", VARBINARY, sqlVarbinary(0xE1, 0x5F));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:399:        assertFunction("SUBSTRING(X'4FE15FF5' FROM 3)", VARBINARY, sqlVarbinary(0x5F, 0xF5));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestVarbinaryFunctions.java:400:        assertFunction("SUBSTRING(X'4FE15FF5' FROM -2)", VARBINARY, sqlVarbinary(0x5F, 0xF5));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestArrayMatchFunctions.java:27:        assertFunction("all_match(ARRAY ['abc', 'ade', 'afg'], x -> substr(x, 1, 1) = 'a')", BooleanType.BOOLEAN, true);
./presto-main/src/test/java/io/prestosql/operator/scalar/TestArrayMatchFunctions.java:41:        assertFunction("any_match(ARRAY ['abc', 'def', 'ghi'], x -> substr(x, 1, 1) = 'a')", BooleanType.BOOLEAN, true);
./presto-main/src/test/java/io/prestosql/operator/scalar/TestArrayMatchFunctions.java:55:        assertFunction("none_match(ARRAY ['abc', 'def', 'ghi'], x -> substr(x, 1, 1) = 'a')", BooleanType.BOOLEAN, false);
./presto-main/src/test/java/io/prestosql/operator/scalar/TestArrayFilterFunction.java:61:        assertFunction("filter(ARRAY ['abc', 'def', NULL], x -> substr(x, 1, 1) = 'a' OR x IS NULL)", new ArrayType(createVarcharType(3)), asList("abc", null));
./presto-main/src/test/java/io/prestosql/operator/scalar/TestArrayFilterFunction.java:74:        assertFunction("filter(ARRAY ['abc', 'def', 'ayz'], x -> substr(x, 1, 1) = 'a')", new ArrayType(createVarcharType(3)), ImmutableList.of("abc", "ayz"));
./presto-main/src/test/java/io/prestosql/sql/gen/TestExpressionCompiler.java:1447:                        expected = StringFunctions.substr(utf8Slice(value), start, length).toStringUtf8();
./presto-main/src/test/java/io/prestosql/sql/gen/TestExpressionCompiler.java:1451:                    assertExecute(generateExpression("substr(%s, %s, %s)", value, start, length), expectedType, expected);
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:815:        assertStatement(format("SELECT substring('%s' FROM 2)", givenString),
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:819:        assertStatement(format("SELECT substring('%s' FROM 2 FOR 3)", givenString),
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:828:        assertStatement(format("SELECT substring('%s', 2)", givenString),
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:832:        assertStatement(format("SELECT substring('%s', 2, 3)", givenString),
./presto-parser/src/test/resources/tpch/queries/22.sql:14:			substring(c_phone from 1 for 2) as cntrycode,
./presto-parser/src/test/resources/tpch/queries/22.sql:19:			substring(c_phone from 1 for 2) in
./presto-parser/src/test/resources/tpch/queries/22.sql:28:					and substring(c_phone from 1 for 2) in
./presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:1927:        assertQuery("SELECT SUBSTR('Quadratically', 5, 6)");
./presto-tests/src/test/java/io/prestosql/tests/AbstractTestEngineOnlyQueries.java:3228:                "ON (substr(cast(a.ds AS VARCHAR), 6, 2) = substr(cast(o.orderdate AS VARCHAR), 6, 2) AND a.orderkey = o.orderkey)");
./presto-product-tests/src/main/java/io/prestosql/tests/TestFunctions.java:28:    public void testSubstring()
./presto-product-tests/src/main/java/io/prestosql/tests/TestFunctions.java:30:        assertThat(onPresto().executeQuery("SELECT SUBSTRING('ala ma kota' from 2 for 4)")).contains(row("la m"));
./presto-product-tests/src/main/java/io/prestosql/tests/TestFunctions.java:31:        assertThat(onPresto().executeQuery("SELECT SUBSTR('ala ma kota', 2, 4)")).contains(row("la m"));
./presto-product-tests/src/main/resources/sql-tests/testcases/hive_tpch/q22.sql:8:         substr(c_phone, 1, 2) AS cntrycode,
./presto-product-tests/src/main/resources/sql-tests/testcases/hive_tpch/q22.sql:13:         substr(c_phone, 1, 2) IN
./presto-product-tests/src/main/resources/sql-tests/testcases/hive_tpch/q22.sql:21:             AND substr(c_phone, 1, 2) IN
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestOrderByQueries.java:116:        queryTemplate("SELECT count(*) %output% FROM (SELECT substr(name,1,1) letter FROM nation) x GROUP BY %groupBy% ORDER BY %orderBy%")
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestJoinQueries.java:84:        assertQuery("SELECT n.nationkey, r.regionkey FROM nation n JOIN region r ON n.regionkey = r.regionkey AND length(n.name) < length(substr(r.name, 5))");
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestJoinQueries.java:116:        assertQuery("SELECT n.nationkey, r.regionkey FROM nation n JOIN region r ON n.regionkey = r.regionkey AND length(n.name) > length(substr(r.name, 5))");
./presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java:51:    public void testSubstring()
./presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java:53:        assertFunction("SUBSTRING('Quadratically', 5)", createVarcharType(13), "ratically");
./presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java:54:        assertFunction("SUBSTRING('Quadratically', 5, 6)", createVarcharType(13), "ratica");

1463:    public Node visitSubstring(SqlBaseParser.SubstringContext context)
1465:        return new FunctionCall(getLocation(context), QualifiedName.of("substr"), visit(context.valueExpression(), Expression.class));
1786:        String identifier = token.substring(1, token.length() - 1)
1816:        return new BinaryLiteral(getLocation(context), unquote(raw.substring(1)));
2095:        String rawContent = unquote(context.UNICODE_STRING().getText().substring(2));
2178:        return value.substring(1, value.length() - 1)
release-330.rst
release-331.rst
release-332.rst
release-333.rst
release-334.rst
37:release-0.133.rst
207:release-330.rst
208:release-331.rst
209:release-332.rst
210:release-333.rst
211:release-334.rst
95:``VARCHAR``
98:    Variable length character data with an optional maximum length.
100:    Example type definitions: ``varchar``, ``varchar(20)``
105:    - Unicode string with default escape character: ``U&'Hello winter \2603 !'``
106:    - Unicode string with custom escape character: ``U&'Hello winter #2603 !' UESCAPE '#'``
108:    A Unicode string is prefixed with ``U&`` and requires an escape character
109:    before any Unicode character usage with 4 digits. In the examples above
110:    ``\2603`` and ``#2603`` represent a snowman character. Long Unicode codes
114:``CHAR``
117:    Fixed length character data. A ``CHAR`` type without length specified has a default length of 1.
118:    A ``CHAR(x)`` value always has ``x`` characters. For instance, casting ``dog`` to ``CHAR(7)``
120:    ``CHAR`` values. As a result, two character values with different lengths (``CHAR(x)`` and
121:    ``CHAR(y)`` where ``x != y``) will never be equal.
123:    Example type definitions: ``char``, ``char(20)``

~~~

#### 5. bash

~~~
cd /testbed; git log --oneline -8 -- presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java; git log --oneline -S"charSubstr" | cat; git log --oneline -S"castCharToCodePoints" | cat; for c in $(git log --format=%h -S"charSubstr" ); do git show --stat $c | head -30; done; ls presto-product-tests/src/main/resources/sql-tests/testcases | head -50; grep -rlni "as char(" presto-*/src/test --include=*.java | head -40
~~~

**Result 5**

~~~
exit code 0, 15.2s
5344920384 Add starts_with function
6ab516a9dc Make the first characters of function description capitalized
29db896359 Support narrowing type coercions during INSERT
cbd415a072 Search any occurrence of substring in STRPOS function
4b6a52d80b Move @LiteralParameter to SPI
c74b775e10 Repackage as io.prestosql (step 3 of 4)
6c0ff741af Repackage as io.prestosql (step 2 of 4)
53d140c56d Repackage as io.prestosql (step 1 of 4)
173c5e97eb Add basic CHAR(x) scalar function implementations
54b0a41681 Add coercion from Char(x) to Varchar(x) (plus dependent coercions)
commit 173c5e97ebad08eed3e3ef4cfd3779f766487d15
Author: [author removed]
Date:   Thu Jul 28 14:53:24 2016 +0200

    Add basic CHAR(x) scalar function implementations

 .../presto/operator/scalar/StringFunctions.java    |  99 +++++++++++
 .../operator/scalar/TestStringFunctions.java       | 188 +++++++++++++++++++++
 2 files changed, 287 insertions(+)
aggregate
array_functions
binary_functions
catalog
color_functions
connectors
convertion_functions
csv_table.sql
csv_table_with_custom_parameters.sql
csv_tables_with_header_and_footer.sql
distinct
empty_table
functions
group-by
hive_tpch
horology_functions
insert
join
json_functions
limit
map_functions
math_functions
ml_functions
orc
order_by
regex_functions
select_no_from
set_operation
string_functions
system
tables_with_header_and_footer.sql
tpcds
tpch_connector
union
url_functions
window_functions
with_clause
presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveIntegrationSmokeTest.java
presto-jdbc/src/test/java/io/prestosql/jdbc/TestPrestoDriver.java
presto-jdbc/src/test/java/io/prestosql/jdbc/TestJdbcResultSet.java
presto-main/src/test/java/io/prestosql/type/TestCharOperators.java
presto-main/src/test/java/io/prestosql/type/TestCharacterStringCasts.java
presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
presto-main/src/test/java/io/prestosql/operator/scalar/TestFormatFunction.java
presto-main/src/test/java/io/prestosql/sql/TestLikeFunctions.java
presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java
presto-tpcds/src/test/java/io/prestosql/plugin/tpcds/statistics/TestTpcdsLocalStats.java

~~~

Transport retry by Claude Code.

#### 6. bash

~~~
cd /testbed; sed -n 40,150p presto-main/src/main/java/io/prestosql/operator/scalar/CharacterStringCasts.java; cat presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java | sed -n 30,120p; sed -n 45,75p presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java; sed -n 878,902p presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
~~~

**Result 6**

~~~
exit code 0, 0.2s
public final class CharacterStringCasts
{
    private CharacterStringCasts() {}

    @ScalarOperator(OperatorType.CAST)
    @SqlType("varchar(y)")
    @LiteralParameters({"x", "y"})
    public static Slice varcharToVarcharCast(@LiteralParameter("x") Long x, @LiteralParameter("y") Long y, @SqlType("varchar(x)") Slice slice)
    {
        if (x > y) {
            return truncateToLength(slice, y.intValue());
        }
        else {
            return slice;
        }
    }

    @ScalarOperator(OperatorType.CAST)
    @SqlType("char(y)")
    @LiteralParameters({"x", "y"})
    public static Slice charToCharCast(@LiteralParameter("x") Long x, @LiteralParameter("y") Long y, @SqlType("char(x)") Slice slice)
    {
        if (x > y) {
            return truncateToLength(slice, y.intValue());
        }
        else {
            return slice;
        }
    }

    @ScalarOperator(OperatorType.CAST)
    @SqlType("char(y)")
    @LiteralParameters({"x", "y"})
    public static Slice varcharToCharCast(@LiteralParameter("y") Long y, @SqlType("varchar(x)") Slice slice)
    {
        return truncateToLengthAndTrimSpaces(slice, y.intValue());
    }

    @ScalarOperator(OperatorType.CAST)
    @SqlType("varchar(y)")
    @LiteralParameters({"x", "y"})
    public static Slice charToVarcharCast(@LiteralParameter("x") Long x, @LiteralParameter("y") Long y, @SqlType("char(x)") Slice slice)
    {
        if (x.intValue() <= y.intValue()) {
            return padSpaces(slice, x.intValue());
        }

        return padSpaces(truncateToLength(slice, y.intValue()), y.intValue());
    }

    @ScalarOperator(OperatorType.SATURATED_FLOOR_CAST)
    @SqlType("char(y)")
    @LiteralParameters({"x", "y"})
    public static Slice varcharToCharSaturatedFloorCast(@LiteralParameter("y") long y, @SqlType("varchar(x)") Slice slice)
    {
        List<Integer> codePoints = new ArrayList<>(toCodePoints(slice));

        // if Varchar(x) value length (including spaces) is greater than y, we can just truncate it
        if (codePoints.size() >= y) {
            // char(y) slice representation doesn't contain trailing spaces
            codePoints = trimTrailing(codePoints, ' ');
            List<Integer> codePointsTruncated = codePoints.stream()
                    .limit(y)
                    .collect(toImmutableList());
            return codePointsToSliceUtf8(codePointsTruncated);
        }

        /*
         * Value length is smaller than same-represented char(y) value because input varchar has length lower than y.
         * We decrement last character in input (in fact, we decrement last non-zero character) and pad the value with
         * max code point up to y characters.
         */
        codePoints = trimTrailing(codePoints, '\0');

        if (codePoints.isEmpty()) {
            // No non-zero characters in input and input is shorter than y. Input value is smaller than any char(4) casted back to varchar, so we return the smallest char(4) possible
            return codePointsToSliceUtf8(nCopies(toIntExact(y), (int) '\0'));
        }

        codePoints = new ArrayList<>(codePoints);
        codePoints.set(codePoints.size() - 1, codePoints.get(codePoints.size() - 1) - 1);
        codePoints.addAll(nCopies(toIntExact(y) - codePoints.size(), Character.MAX_CODE_POINT));

        verify(codePoints.get(codePoints.size() - 1) != ' '); // no trailing spaces to trim

        return codePointsToSliceUtf8(codePoints);
    }

    private static List<Integer> trimTrailing(List<Integer> codePoints, int codePointToTrim)
    {
        int endIndex = codePoints.size();
        while (endIndex > 0 && codePoints.get(endIndex - 1) == codePointToTrim) {
            endIndex--;
        }
        return ImmutableList.copyOf(codePoints.subList(0, endIndex));
    }

    private static List<Integer> toCodePoints(Slice slice)
    {
        ImmutableList.Builder<Integer> codePoints = ImmutableList.builder();
        for (int offset = 0; offset < slice.length(); ) {
            int codePoint = getCodePointAt(slice, offset);
            offset += lengthOfCodePoint(slice, offset);
            codePoints.add(codePoint);
        }
        return codePoints.build();
    }

    public static Slice codePointsToSliceUtf8(List<Integer> codePoints)
    {
        int length = codePoints.stream()
import static io.prestosql.spi.StandardErrorCode.GENERIC_INTERNAL_ERROR;
import static java.nio.charset.StandardCharsets.UTF_16BE;

public final class TeradataStringFunctions
{
    private TeradataStringFunctions() {}

    @Description("Returns index of first occurrence of a substring (or 0 if not found)")
    @ScalarFunction("index")
    @SqlType(StandardTypes.BIGINT)
    public static long index(
            @FunctionDependency(
                    name = "strpos",
                    argumentTypes = {StandardTypes.VARCHAR, StandardTypes.VARCHAR})
                    MethodHandle method,
            @SqlType(StandardTypes.VARCHAR) Slice string,
            @SqlType(StandardTypes.VARCHAR) Slice substring)
    {
        try {
            return (long) method.invokeExact(string, substring);
        }
        catch (Throwable t) {
            throwIfInstanceOf(t, Error.class);
            throwIfInstanceOf(t, PrestoException.class);
            throw new PrestoException(GENERIC_INTERNAL_ERROR, t);
        }
    }

    @Description("Suffix starting at given index")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice substring(
            @FunctionDependency(
                    name = "substr",
                    argumentTypes = {"varchar(x)", StandardTypes.BIGINT})
                    MethodHandle method,
            @SqlType("varchar(x)") Slice utf8,
            @SqlType(StandardTypes.BIGINT) long start)
    {
        try {
            return (Slice) method.invokeExact(utf8, start);
        }
        catch (Throwable t) {
            throwIfInstanceOf(t, Error.class);
            throwIfInstanceOf(t, PrestoException.class);
            throw new PrestoException(GENERIC_INTERNAL_ERROR, t);
        }
    }

    @Description("Substring of given length starting at an index")
    @ScalarFunction
    @LiteralParameters("x")
    @SqlType("varchar(x)")
    public static Slice substring(
            @FunctionDependency(
                    name = "substr",
                    argumentTypes = {"varchar(x)", StandardTypes.BIGINT, StandardTypes.BIGINT})
                    MethodHandle method,
            @SqlType("varchar(x)") Slice utf8,
            @SqlType(StandardTypes.BIGINT) long start,
            @SqlType(StandardTypes.BIGINT) long length)
    {
        try {
            return (Slice) method.invokeExact(utf8, start, length);
        }
        catch (Throwable t) {
            throwIfInstanceOf(t, Error.class);
            throwIfInstanceOf(t, PrestoException.class);
            throw new PrestoException(GENERIC_INTERNAL_ERROR, t);
        }
    }

    @Description("Returns the hexadecimal representation of the UTF-16BE encoding of the argument")
    @ScalarFunction("char2hexint")
    @SqlType(StandardTypes.VARCHAR)
    public static Slice char2HexInt(@SqlType(StandardTypes.VARCHAR) Slice string)
    {
        Slice utf16 = Slices.wrappedBuffer(UTF_16BE.encode(string.toStringUtf8()));
        String encoded = BaseEncoding.base16().encode(utf16.getBytes());
        return Slices.utf8Slice(encoded);
    }
}
        assertFunction("INDEX(NULL, '')", BIGINT, null);
        assertFunction("INDEX('', NULL)", BIGINT, null);
        assertFunction("INDEX(NULL, NULL)", BIGINT, null);
    }

    @Test
    public void testSubstring()
    {
        assertFunction("SUBSTRING('Quadratically', 5)", createVarcharType(13), "ratically");
        assertFunction("SUBSTRING('Quadratically', 5, 6)", createVarcharType(13), "ratica");
    }

    @Test
    public void testChar2HexInt()
    {
        assertFunction("CHAR2HEXINT('123')", VARCHAR, "003100320033");
        assertFunction("CHAR2HEXINT('One Ring')", VARCHAR, "004F006E0065002000520069006E0067");
    }

    @Test
    public void testChar2HexIntUtf8()
    {
        assertFunction("CHAR2HEXINT('\u0105')", VARCHAR, "0105");
        assertFunction("CHAR2HEXINT('\u0ca0')", VARCHAR, "0CA0");
        assertFunction("CHAR2HEXINT('\uff71')", VARCHAR, "FF71");
        assertFunction("CHAR2HEXINT('\u0ca0\u76ca\u0ca0')", VARCHAR, "0CA076CA0CA0");
        assertFunction("CHAR2HEXINT('(\u30ce\u0ca0\u76ca\u0ca0)\u30ce\u5f61\u253b\u2501\u253b')", VARCHAR, "002830CE0CA076CA0CA0002930CE5F61253B2501253B");
    }
}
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


~~~

#### 7. bash

~~~
cd /testbed; sed -n 110,128p presto-docs/src/main/sphinx/language/types.rst; head -40 presto-docs/src/main/sphinx/release/release-334.rst; grep -m3 "<version>" pom.xml; ls presto-docs/src/main/sphinx/release | grep 335; find . -name "*CostBasedPlan*" -not -path "*/target/*" | head; grep -rn "varchar" $(find . -path "*expected*" -name "*.plan.txt" -not -path "*/target/*") | head; grep -rniE "substr(ing)? *\(" presto-product-tests/src/main/resources presto-hive/src presto-tpcds/src presto-mysql/src presto-postgresql/src| grep -v "\.substring(" | cut -c1-200 | head -40
~~~

**Result 7**

~~~
exit code 0, 0.4s
    ``\2603`` and ``#2603`` represent a snowman character. Long Unicode codes
    with 6 digits require usage of the plus symbol before the code. For example,
    you need to use ``\+01F600`` for a grinning face emoji.

``CHAR``
^^^^^^^^

    Fixed length character data. A ``CHAR`` type without length specified has a default length of 1.
    A ``CHAR(x)`` value always has ``x`` characters. For instance, casting ``dog`` to ``CHAR(7)``
    adds 4 implicit trailing spaces. Leading and trailing spaces are included in comparisons of
    ``CHAR`` values. As a result, two character values with different lengths (``CHAR(x)`` and
    ``CHAR(y)`` where ``x != y``) will never be equal.

    Example type definitions: ``char``, ``char(20)``

``VARBINARY``
^^^^^^^^^^^^^

    Variable length binary data.
=========================
Release 334 (29 May 2020)
=========================

General Changes
---------------

* Fix incorrect query results for certain queries involving comparisons of ``real`` and ``double`` types
  when values include negative zero. (:issue:`3745`)
* Fix failure when querying an empty table with late materialization enabled. (:issue:`3577`)
* Fix failure when the inputs to ``UNNEST`` are repeated. (:issue:`3587`)
* Fix failure when an aggregation is used in the arguments to :func:`format`. (:issue:`3829`)
* Fix :func:`localtime` and :func:`current_time` for session zones with DST or with historical offset changes
  in legacy (default) timestamp semantics. (:issue:`3846`, :issue:`3850`)
* Fix dynamic filter failures in complex spatial join queries. (:issue:`3694`)
* Improve performance of queries involving :func:`row_number`. (:issue:`3614`)
* Improve performance of queries containing ``LIKE`` predicate. (:issue:`3618`)
* Improve query performance when dynamic filtering is enabled. (:issue:`3632`)
* Improve performance for queries that read fields from nested structures. (:issue:`2672`)
* Add variant of :func:`random` function that produces a number in the provided range. (:issue:`1848`)
* Show distributed plan by default in :doc:`/sql/explain`. (:issue:`3724`)
* Add :doc:`/connector/oracle`. (:issue:`1959`)
* Add :doc:`/connector/pinot`. (:issue:`2028`)
* Add :doc:`/connector/prometheus`. (:issue:`2321`)
* Add support for standards compliant (:rfc:`7239`) HTTP forwarded headers. Processing of HTTP forwarded headers is now controlled by the
  ``http-server.process-forwarded`` configuration property, and the old ``http-server.authentication.allow-forwarded-https`` and
  ``dispatcher.forwarded-header`` configuration properties are no longer supported. (:issue:`3714`)
* Add pluggable :doc:`/develop/certificate-authenticator`. (:issue:`3804`)

JDBC Driver
-----------

* Implement ``toString()`` for ``java.sql.Array`` results. (:issue:`3803`)

CLI Changes
-----------

* Improve rendering of elapsed time for short queries. (:issue:`3311`)

Web UI Changes
        <version>101</version>
    <version>335-SNAPSHOT</version>
                <version>${project.version}</version>
./presto-benchto-benchmarks/src/test/java/io/prestosql/sql/planner/AbstractCostBasedPlanTest.java
./presto-benchto-benchmarks/src/test/java/io/prestosql/sql/planner/TestTpchCostBasedPlan.java
./presto-benchto-benchmarks/src/test/java/io/prestosql/sql/planner/TestTpcdsCostBasedPlan.java
/usr/bin/grep: .git/index: binary file matches
/usr/bin/grep: .git/objects/pack/pack-bf42b7abe56db34fe4e7a950c665f5f133b0bb45.pack: binary file matches
presto-tpch/src/test/java/io/prestosql/plugin/tpch/TestTpchMetadata.java:188:            //varchar and double columns
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:466:    private static NullableValue toNullableValue(String varcharValue)
presto-main/src/main/java/io/prestosql/connector/system/jdbc/ColumnJdbcTable.java:468:        return NullableValue.of(createUnboundedVarcharType(), utf8Slice(varcharValue));
presto-main/src/main/java/io/prestosql/connector/system/TransactionsSystemTable.java:105:        VarcharType varchar = createUnboundedVarcharType();
presto-main/src/main/java/io/prestosql/connector/system/TransactionsSystemTable.java:106:        BlockBuilder builder = varchar.createBlockBuilder(null, values.size());
presto-main/src/main/java/io/prestosql/connector/system/TransactionsSystemTable.java:112:                varchar.writeString(builder, value.getCatalogName());
presto-main/src/main/java/io/prestosql/type/LikeFunctions.java:74:    public static boolean likeVarchar(@SqlType("varchar(x)") Slice value, @SqlType(LikePatternType.NAME) JoniRegexp pattern)
presto-main/src/main/java/io/prestosql/type/LikeFunctions.java:94:    public static JoniRegexp likePattern(@SqlType("varchar(x)") Slice pattern)
presto-main/src/main/java/io/prestosql/type/LikeFunctions.java:115:    public static JoniRegexp likePattern(@SqlType("varchar(x)") Slice pattern, @SqlType("varchar(y)") Slice escape)
presto-main/src/main/java/io/prestosql/type/IntervalYearMonthOperators.java:168:    @SqlType("varchar(x)")
presto-product-tests/src/main/resources/sql-tests/testcases/hive_tpch/q22.sql:8:         substr(c_phone, 1, 2) AS cntrycode,
presto-product-tests/src/main/resources/sql-tests/testcases/hive_tpch/q22.sql:13:         substr(c_phone, 1, 2) IN
presto-product-tests/src/main/resources/sql-tests/testcases/hive_tpch/q22.sql:21:             AND substr(c_phone, 1, 2) IN
presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result:14: strpos | bigint | varchar(x), varchar(y) | scalar | true | Returns index of first
presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result:15: strpos | bigint | varchar(x), varchar(y), bigint | scalar | true | Returns index

~~~

#### 8. bash

~~~
cd /testbed; ls ~/.m2/repository/io/prestosql 2>/dev/null; ls presto-main/target | head -20; grep -n -A6 -i "char(" presto-main/src/test/java/io/prestosql/sql/analyzer/TestAnalyzer.java | head -20; sed -n 14,75p presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java; grep -n "padRight" presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java | tail -5
~~~

**Result 8**

~~~
exit code 0, 0.2s
presto-maven-plugin
tpch
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes
1095:        assertFails("INSERT INTO t8 (nested_bounded_varchar_column) VALUES (ROW(ROW(CAST('aa' AS varchar(10)))))")
1096-                .hasErrorCode(TYPE_MISMATCH);
1097-    }
1098-
1099-    @Test
1100-    public void testInvalidInsert()
1101-    {
--
1277:        analyze("SELECT CAST('1' as CHAR(1)) LIKE '1'");
1278-    }
1279-
1280-    @Test(enabled = false) // TODO: need to support widening conversion for numbers
1281-    public void testInWithNumericTypes()
1282-    {
1283-        analyze("SELECT * FROM t1 WHERE 1 IN (1, 2, 3.5)");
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
906:        assertFunction("UPPER(CAST('' AS CHAR(10)))", createCharType(10), padRight("", 10));
907:        assertFunction("UPPER(CAST('Hello World' AS CHAR(11)))", createCharType(11), padRight("HELLO WORLD", 11));
908:        assertFunction("UPPER(CAST('what!!' AS CHAR(6)))", createCharType(6), padRight("WHAT!!", 6));
909:        assertFunction("UPPER(CAST('\u00D6sterreich' AS CHAR(10)))", createCharType(10), padRight(upperByCodePoint("\u00D6") + "STERREICH", 10));
910:        assertFunction("UPPER(CAST('From\uD801\uDC2DTo' AS CHAR(7)))", createCharType(7), padRight("FROM" + upperByCodePoint("\uD801\uDC2D") + "TO", 7));

~~~

**Solver note**

~~~
Teradata's SUBSTRING on CHAR returns a padded value, so I expect varchar(x) from the full x-character value. I'm writing the tests first.


~~~

#### 9. bash

~~~
cd /testbed; ls presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/; grep -rn "substr" presto-product-tests/src/main/resources/sql-tests/testcases/string_functions presto-product-tests/src/main/resources/sql-tests/testcases/binary_functions; grep -n "public void\|AS CHAR\|as char" presto-main/src/test/java/io/prestosql/sql/planner/TestLogicalPlanner.java | grep -i char; grep -n "test.*[cC]har.*()" -A12 presto-hive/src/test/java/io/prestosql/plugin/hive/TestHiveIntegrationSmokeTest.java | head -40
~~~

**Result 9**

~~~
exit code 0, 0.2s
checkStringFunctionsRegistered.result
checkStringFunctionsRegistered.sql
likeOperatorWorks.result
likeOperatorWorks.sql
presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result:14: strpos | bigint | varchar(x), varchar(y) | scalar | true | Returns index of first occurrence of a substring (or 0 if not found) |
presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result:15: strpos | bigint | varchar(x), varchar(y), bigint | scalar | true | Returns index of n-th occurrence of a substring (or 0 if not found) |
presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result:16: substr | varchar(x) | varchar(x), bigint | scalar | true | Suffix starting at given index |
presto-product-tests/src/main/resources/sql-tests/testcases/string_functions/checkStringFunctionsRegistered.result:17: substr | varchar(x) | varchar(x), bigint, bigint | scalar | true | Substring of given length starting at an index |
1650:    public void testCreateTableNonSupportedVarcharColumn()
1651-    {
1652-        assertUpdate("CREATE TABLE test_create_table_non_supported_varchar_column (apple varchar(65536))");
1653-    }
1654-
1655-    @Test
1656-    public void testEmptyBucketedTable()
1657-    {
1658-        // go through all storage formats to make sure the empty buckets are correctly created
1659-        testWithAllStorageFormats(this::testEmptyBucketedTable);
1660-    }
1661-
1662-    private void testEmptyBucketedTable(Session session, HiveStorageFormat storageFormat)
--
4018:    public void testOrderByChar()
4019-    {
4020-        assertUpdate("CREATE TABLE char_order_by (c_char char(2))");
4021-        assertUpdate("INSERT INTO char_order_by (c_char) VALUES" +
4022-                "(CAST('a' as CHAR(2)))," +
4023-                "(CAST('a\0' as CHAR(2)))," +
4024-                "(CAST('a  ' as CHAR(2)))", 3);
4025-
4026-        MaterializedResult actual = computeActual(getSession(),
4027-                "SELECT * FROM char_order_by ORDER BY c_char ASC");
4028-
4029-        assertUpdate("DROP TABLE char_order_by");
4030-
--
4907:    public void testRcTextCharDecoding()
4908-    {
4909-        assertUpdate("CREATE TABLE test_table_with_char_rc WITH (format = 'RCTEXT') AS SELECT CAST('khaki' AS CHAR(7)) char_column", 1);
4910-        try {
4911-            assertQuery(
4912-                    "SELECT * FROM test_table_with_char_rc WHERE char_column = 'khaki  '",
4913-                    "VALUES (CAST('khaki' AS CHAR(7)))");
4914-        }
4915-        finally {
4916-            assertUpdate("DROP TABLE test_table_with_char_rc");
4917-        }
4918-    }

~~~

#### 10. edit

~~~
{
 "path": "/testbed/presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java",
 "old": "        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5)\", createCharType(13), padRight(\"ratically\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 50)\", createCharType(13), padRight(\"\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -5)\", createCharType(13), padRight(\"cally\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -50)\", createCharType(13), padRight(\"\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 0)\", createCharType(13), padRight(\"\", 13));\n\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 6)\", createCharType(13), padRight(\"ratica\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 10)\", createCharType(13), padRight(\"ratically\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 50)\", createCharType(13), padRight(\"ratically\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 50, 10)\", createCharType(13), padRight(\"\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 4)\", createCharType(13), padRight(\"call\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 40)\", createCharType(13), padRight(\"cally\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -50, 4)\", createCharType(13), padRight(\"\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 0, 4)\", createCharType(13), padRight(\"\", 13));\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 0)\", createCharType(13), padRight(\"\", 13));\n\n        assertFunction(\"SUBSTR(CAST('abc def' AS CHAR(7)), 1, 4)\", createCharType(7), padRight(\"abc\", 7));\n\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5)\", createCharType(13), padRight(\"ratically\", 13));\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 50)\", createCharType(13), padRight(\"\", 13));\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -5)\", createCharType(13), padRight(\"cally\", 13));\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -50)\", createCharType(13), padRight(\"\", 13));\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 0)\", createCharType(13), padRight(\"\", 13));\n\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 6)\", createCharType(13), padRight(\"ratica\", 13));\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 50)\", createCharType(13), padRight(\"ratically\", 13));\n        //\n        // Test SUBSTRING for non-ASCII\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM 1 FOR 1)\", createCharType(7), padRight(\"\\u4FE1\", 7));\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM 3 FOR 5)\", createCharType(7), padRight(\",\\u7231,\\u5E0C\\u671B\", 7));\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM 4)\", createCharType(7), padRight(\"\\u7231,\\u5E0C\\u671B\", 7));\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM -2)\", createCharType(7), padRight(\"\\u5E0C\\u671B\", 7));\n        assertFunction(\"SUBSTRING(CAST('\\uD801\\uDC2Dend' AS CHAR(4)) FROM 1 FOR 1)\", createCharType(4), padRight(\"\\uD801\\uDC2D\", 4));\n        assertFunction(\"SUBSTRING(CAST('\\uD801\\uDC2Dend' AS CHAR(4)) FROM 2 FOR 3)\", createCharType(4), padRight(\"end\", 4));\n        assertFunction(\"SUBSTRING(CAST('\\uD801\\uDC2Dend' AS CHAR(40)) FROM 2 FOR 3)\", createCharType(40), padRight(\"end\", 40));\n    }",
 "new": "        assertFunction(\"SUBSTR(CAST('abcd1234' AS CHAR(8)), 1, 4)\", createVarcharType(8), \"abcd\");\n\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5)\", createVarcharType(13), \"ratically\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 50)\", createVarcharType(13), \"\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -5)\", createVarcharType(13), \"cally\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -50)\", createVarcharType(13), \"\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 0)\", createVarcharType(13), \"\");\n\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 6)\", createVarcharType(13), \"ratica\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 10)\", createVarcharType(13), \"ratically\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 50)\", createVarcharType(13), \"ratically\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 50, 10)\", createVarcharType(13), \"\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 4)\", createVarcharType(13), \"call\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -5, 40)\", createVarcharType(13), \"cally\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), -50, 4)\", createVarcharType(13), \"\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 0, 4)\", createVarcharType(13), \"\");\n        assertFunction(\"SUBSTR(CAST('Quadratically' AS CHAR(13)), 5, 0)\", createVarcharType(13), \"\");\n\n        // spaces within the requested range are part of the CHAR(x) value\n        assertFunction(\"SUBSTR(CAST('abc def' AS CHAR(7)), 1, 4)\", createVarcharType(7), \"abc \");\n        assertFunction(\"SUBSTR(CAST('keep trailing' AS CHAR(14)), 1)\", createVarcharType(14), \"keep trailing \");\n        assertFunction(\"SUBSTR(CAST('keep trailing' AS CHAR(14)), 1, 14)\", createVarcharType(14), \"keep trailing \");\n        assertFunction(\"SUBSTR(CAST('abc' AS CHAR(5)), -3)\", createVarcharType(5), \"c  \");\n        assertFunction(\"SUBSTR(CAST('abc' AS CHAR(5)), -3, 2)\", createVarcharType(5), \"c \");\n        assertFunction(\"SUBSTR(CAST('abc' AS CHAR(5)), 5)\", createVarcharType(5), \" \");\n        assertFunction(\"SUBSTR(CAST('' AS CHAR(3)), 1)\", createVarcharType(3), \"   \");\n        assertFunction(\"SUBSTR(CAST('' AS CHAR(3)), 2, 1)\", createVarcharType(3), \" \");\n\n        assertFunction(\"SUBSTR(CAST(NULL AS CHAR(3)), 1)\", createVarcharType(3), null);\n        assertFunction(\"SUBSTR(CAST(NULL AS CHAR(3)), 1, 2)\", createVarcharType(3), null);\n\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5)\", createVarcharType(13), \"ratically\");\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 50)\", createVarcharType(13), \"\");\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -5)\", createVarcharType(13), \"cally\");\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM -50)\", createVarcharType(13), \"\");\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 0)\", createVarcharType(13), \"\");\n\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 6)\", createVarcharType(13), \"ratica\");\n        assertFunction(\"SUBSTRING(CAST('Quadratically' AS CHAR(13)) FROM 5 FOR 50)\", createVarcharType(13), \"ratically\");\n        //\n        // Test SUBSTRING for non-ASCII\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM 1 FOR 1)\", createVarcharType(7), \"\\u4FE1\");\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM 3 FOR 5)\", createVarcharType(7), \",\\u7231,\\u5E0C\\u671B\");\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM 4)\", createVarcharType(7), \"\\u7231,\\u5E0C\\u671B\");\n        assertFunction(\"SUBSTRING(CAST('\\u4FE1\\u5FF5,\\u7231,\\u5E0C\\u671B' AS CHAR(7)) FROM -2)\", createVarcharType(7), \"\\u5E0C\\u671B\");\n        assertFunction(\"SUBSTRING(CAST('\\uD801\\uDC2Dend' AS CHAR(4)) FROM 1 FOR 1)\", createVarcharType(4), \"\\uD801\\uDC2D\");\n        assertFunction(\"SUBSTRING(CAST('\\uD801\\uDC2Dend' AS CHAR(4)) FROM 2 FOR 3)\", createVarcharType(4), \"end\");\n        assertFunction(\"SUBSTRING(CAST('\\uD801\\uDC2Dend' AS CHAR(40)) FROM 2 FOR 3)\", createVarcharType(40), \"end\");\n        assertFunction(\"SUBSTRING(CAST('\\uD801\\uDC2Dend' AS CHAR(6)) FROM 2)\", createVarcharType(6), \"end  \");\n    }"
}
~~~

**Result 10**

~~~
Edited /testbed/presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java",
 "old": "        assertFunction(\"SUBSTRING('Quadratically', 5, 6)\", createVarcharType(13), \"ratica\");\n",
 "new": "        assertFunction(\"SUBSTRING('Quadratically', 5, 6)\", createVarcharType(13), \"ratica\");\n\n        assertFunction(\"SUBSTRING(CAST('abc' AS CHAR(5)), 2)\", createVarcharType(5), \"bc  \");\n        assertFunction(\"SUBSTRING(CAST('abcd1234' AS CHAR(8)), 1, 4)\", createVarcharType(8), \"abcd\");\n"
}
~~~

**Result 11**

~~~
Edited /testbed/presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; (mvn -o -q -pl presto-main,presto-teradata-functions -am test -DfailIfNoTests=false -Dtest='TestStringFunctions,TestTeradataFunctions' -Dair.check.skip-all=true -Dmaven.test.failure.ignore=true 2>&1 | grep -v \"^\\s*at \\|INFO\" | tail -40)",
 "timeout_s": 1800
}
~~~

**Result 12**

~~~
exit code 0, 198.7s
[ERROR] Tests run: 40, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 55.857 s <<< FAILURE! - in io.prestosql.operator.scalar.TestStringFunctions
[ERROR] testCharSubstring(io.prestosql.operator.scalar.TestStringFunctions)  Time elapsed: 0.17 s  <<< FAILURE!
java.lang.AssertionError: expected [varchar(8)] but found [char(8)]

[ERROR] Failures:
[ERROR]   TestStringFunctions.testCharSubstring:393->AbstractTestFunctions.assertFunction:90 expected [varchar(8)] but found [char(8)]
[ERROR] Tests run: 40, Failures: 1, Errors: 0, Skipped: 0
[ERROR] There are test failures.

Please refer to /testbed/presto-main/target/surefire-reports for the individual test results.
Please refer to dump files (if any exist) [date]-jvmRun[N].dump, [date].dumpstream and [date]-jvmRun[N].dumpstream.
[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:335-SNAPSHOT
[ERROR] dependency: org.jdbi:jdbi3-core:jar:3.4.0 (compile)
[ERROR] 	Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifact org.jdbi:jdbi3-core:jar:3.4.0 has not been downloaded from it before.
[ERROR]
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :presto-testing

~~~

**Assistant**

~~~
The test fails for the reason in the issue. Now the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "    @SqlType(\"char(x)\")\n    public static Slice charSubstr(@SqlType(\"char(x)\") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)\n    {\n        return substr(utf8, start);\n    }",
 "new": "    @SqlType(\"varchar(x)\")\n    public static Slice charSubstr(@LiteralParameter(\"x\") Long x, @SqlType(\"char(x)\") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)\n    {\n        return substr(padSpaces(utf8, x.intValue()), start);\n    }"
}
~~~

**Result 13**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "    @SqlType(\"char(x)\")\n    public static Slice charSubstr(@SqlType(\"char(x)\") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)\n    {\n        return trimTrailingSpaces(substr(utf8, start, length));\n    }",
 "new": "    @SqlType(\"varchar(x)\")\n    public static Slice charSubstr(@LiteralParameter(\"x\") Long x, @SqlType(\"char(x)\") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)\n    {\n        return substr(padSpaces(utf8, x.intValue()), start, length);\n    }"
}
~~~

**Result 14**

~~~
Edited /testbed/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; grep -n trimTrailingSpaces presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java; (mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestStringFunctions,TestExpressionCompiler,TestCharacterStringCasts,TestCharOperators,TestVarbinaryFunctions,TestLikeFunctions' -Dair.check.skip-all=true 2>&1 | grep -v \"^\\s*at \\|INFO\" | tail -40); grep -h \"tests=\" presto-main/target/surefire-reports/TEST-*.xml | grep -o 'errors=\"[0-9]*\"\\|tests=\"[0-9]*\"\\|failures=\"[0-9]*\"'",
 "timeout_s": 2400
}
~~~

#### 16. bash

~~~
cd /testbed; git diff --stat; git status --short; grep -n "" presto-teradata-functions/pom.xml | grep -i artifactId; find ~/.m2 -name "presto-*.jar" | head
~~~

**Result 15**

~~~
exit code 0, 930.3s
52:import static io.prestosql.spi.type.Chars.trimTrailingSpaces;
558:        return trimTrailingSpaces(rightTrim(slice, codePointsToTrim));
576:        return trimTrailingSpaces(trim(slice, codePointsToTrim));
tests="144"
errors="0"
failures="0"
tests="40"
errors="0"
failures="1"
tests="1"
errors="0"
failures="0"

~~~

**Result 16**

~~~
exit code 0, 2.1s
 .../prestosql/operator/scalar/StringFunctions.java | 12 ++--
 .../operator/scalar/TestStringFunctions.java       | 80 +++++++++++++---------
 .../teradata/functions/TestTeradataFunctions.java  |  3 +
 3 files changed, 56 insertions(+), 39 deletions(-)
 M presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
 M presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
 M presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java
6:        <artifactId>presto-root</artifactId>
10:    <artifactId>presto-teradata-functions</artifactId>
21:            <artifactId>concurrent</artifactId>
26:            <artifactId>guava</artifactId>
31:            <artifactId>joda-time</artifactId>
36:            <artifactId>antlr4-runtime</artifactId>
42:            <artifactId>presto-spi</artifactId>
48:            <artifactId>slice</artifactId>
54:            <artifactId>jol-core</artifactId>
61:            <artifactId>testng</artifactId>
67:            <artifactId>presto-testing</artifactId>
73:            <artifactId>presto-main</artifactId>
79:            <artifactId>presto-main</artifactId>
89:                <artifactId>antlr4-maven-plugin</artifactId>
/root/.m2/repository/io/prestosql/presto-maven-plugin/9/presto-maven-plugin-9.jar

~~~

**Assistant**

~~~
One report shows a failure, but Maven printed no error. That report may be stale, so I'll check.
~~~

#### 17. bash

~~~
cd /testbed; date; ls -la --time-style=full-iso presto-main/target/surefire-reports | cut -c20-200; ls -la --time-style=full-iso presto-main/target/classes/io/prestosql/operator/scalar/StringFunctions.class; javap -p -cp presto-main/target/classes io.prestosql.operator.scalar.StringFunctions | grep -i charSubstr; ps aux | grep -c "[s]urefire"
~~~

**Result 17**

~~~
exit code 1, 1.9s
Wed Dec 23 02:37:06 UTC 2026

oot   4096 2026-12-23 02:36:53.729401622 +0000 .
oot   4096 2026-12-23 02:36:56.078401623 +0000 ..
oot   4096 2026-12-23 02:36:51.281401621 +0000 Surefire suite
oot  49212 2026-12-23 02:36:54.524401623 +0000 TEST-TestSuite.xml
oot  39960 2026-12-23 02:21:14.524401174 +0000 TEST-io.prestosql.operator.scalar.TestStringFunctions.xml
oot  33607 2026-12-20 16:02:59.000000000 +0000 TEST-io.prestosql.tests.TestVerifyPrestoMainTestSetup.xml
oot    271 2026-12-23 02:36:53.691401622 +0000 TestSuite.txt
oot    356 2026-12-23 02:36:52.625401622 +0000 bullet_point.png
oot    157 2026-12-23 02:36:52.626401622 +0000 collapseall.gif
oot  50970 2026-12-23 02:36:51.645401621 +0000 emailable-report.html
oot    977 2026-12-23 02:36:52.621401622 +0000 failed.png
oot 202858 2026-12-23 02:36:52.652401622 +0000 index.html
oot   2529 2026-12-23 02:21:14.446401174 +0000 io.prestosql.operator.scalar.TestStringFunctions.txt
oot    345 2026-12-20 16:02:59.000000000 +0000 io.prestosql.tests.TestVerifyPrestoMainTestSetup.txt
oot  93868 2026-12-23 02:36:52.613401622 +0000 jquery-1.7.1.min.js
oot   4096 2026-12-23 02:36:52.056401621 +0000 junitreports
oot    352 2026-12-23 02:36:52.624401622 +0000 navigator-bullet.png
oot   4096 2026-12-23 02:36:51.910401621 +0000 old
oot   1019 2026-12-23 02:36:52.620401622 +0000 passed.png
oot    967 2026-12-23 02:36:52.622401622 +0000 skipped.png
oot    721 2026-12-23 02:21:14.151401174 +0000 testng-failed.xml
oot   5034 2026-12-23 02:36:52.617401622 +0000 testng-reports.css
oot   3555 2026-12-23 02:36:52.618401622 +0000 testng-reports.js
oot 106598 2026-12-23 02:36:52.813401622 +0000 testng-results.xml
oot    312 2026-12-20 16:02:59.000000000 +0000 testng.css
-rw-r--r-- 1 root root 22385 2026-12-23 02:23:01.607401225 +0000 presto-main/target/classes/io/prestosql/operator/scalar/StringFunctions.class
  public static io.airlift.slice.Slice charSubstr(java.lang.Long, io.airlift.slice.Slice, long);
  public static io.airlift.slice.Slice charSubstr(java.lang.Long, io.airlift.slice.Slice, long, long);
/usr/bin/bash: line 1: ps: command not found
0

~~~

**Assistant**

~~~
All 144 tests in the new run pass (the failing report was left over from before the fix). Maven can't resolve the Teradata module offline, so I'll run that test with javac.
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; O=$(mktemp -d); mkdir $O/m $O/gen\nCP=$(for m in presto-main presto-spi presto-parser presto-client presto-memory-context presto-geospatial-toolkit presto-array presto-plugin-toolkit presto-matching presto-tpch; do echo -n \"$PWD/$m/target/classes:$PWD/$m/target/test-classes:\"; done)\nmvn -o -q -pl presto-main -am test-compile -Dair.check.skip-all=true -X 2>/dev/null | grep -oE \"/root/.m2/repository/[^ ,:]*\\.jar\" | sort -u > $O/jars\nCP=\"$CP$(grep -vE 'maven|plexus|surefire|errorprone|/org/codehaus' $O/jars | paste -sd:)\"\nG=presto-teradata-functions\nls $G/target 2>/dev/null\njavac -proc:none -nowarn -d $O/m -cp \"$CP\" $(find $G/src/main/java -name \"TeradataStringFunctions.java\") $G/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java 2>&1 | tail -5\nmkdir $O/t; cat > $O/t/TdTest.java <<'E'\nimport io.prestosql.operator.scalar.AbstractTestFunctions;\nimport org.testng.annotations.*;\nimport static io.prestosql.spi.type.VarcharType.createVarcharType;\npublic class TdTest extends AbstractTestFunctions {\n  @BeforeClass public void setUp(){ registerScalarFunction(io.prestosql.teradata.functions.TeradataStringFunctions.class); functionAssertions.getMetadata().addFunctions(io.prestosql.metadata.FunctionExtractor.extractFunctions(java.util.List.of(io.prestosql.teradata.functions.TeradataStringFunctions.class))); }\n  @Test public void t(){\n    assertFunction(\"SUBSTRING(CAST('abc' AS CHAR(5)), 2)\", createVarcharType(5), \"bc  \");\n    assertFunction(\"SUBSTRING(CAST('abcd1234' AS CHAR(8)), 1, 4)\", createVarcharType(8), \"abcd\");\n  }\n}\nE\nsed -i 's/registerScalarFunction([^;]*); //' $O/t/TdTest.java\njavac -proc:none -nowarn -d $O/m -cp \"$O/m:$CP\" $O/t/TdTest.java 2>&1 | tail\ncd $O && java -cp \"$O/m:$CP\" org.testng.TestNG -testclass TdTest 2>&1 | tail -15\nls /testbed/presto-benchto-benchmarks/target 2>&1 | head -3; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 45.4s
Exception in thread "main" java.lang.UnsupportedClassVersionError: TdTest has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0
	at java.base/java.lang.ClassLoader.defineClass1(Native Method)
	at java.base/java.lang.ClassLoader.defineClass(ClassLoader.java:1022)
	at java.base/java.security.SecureClassLoader.defineClass(SecureClassLoader.java:174)
	at java.base/jdk.internal.loader.BuiltinClassLoader.defineClass(BuiltinClassLoader.java:800)
	at java.base/jdk.internal.loader.BuiltinClassLoader.findClassOnClassPathOrNull(BuiltinClassLoader.java:698)
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClassOrNull(BuiltinClassLoader.java:621)
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:579)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:178)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:527)
	at org.testng.internal.ClassHelper.forName(ClassHelper.java:99)
	at org.testng.internal.ClassHelper.fileToClass(ClassHelper.java:501)
	at org.testng.TestNG.configure(TestNG.java:1463)
	at org.testng.TestNG.privateMain(TestNG.java:1424)
	at org.testng.TestNG.main(TestNG.java:1403)
ls: cannot access '/testbed/presto-benchto-benchmarks/target': No such file or directory
 M presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
 M presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
 M presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java

~~~

**Assistant**

~~~
Compiled with `javac` 17, but the runtime is 11. I'll rebuild with `--release 11`.
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; O=$(ls -dt /tmp/tmp.*/ | head -1); CP=$(for m in presto-main presto-spi presto-parser presto-client presto-memory-context presto-geospatial-toolkit presto-array presto-plugin-toolkit presto-matching presto-tpch; do echo -n \"$PWD/$m/target/classes:$PWD/$m/target/test-classes:\"; done)$(grep -vE 'maven|plexus|surefire|errorprone|/org/codehaus' $O/jars | paste -sd:)\nrm -rf $O/m/*; javac --release 11 -proc:none -nowarn -d $O/m -cp \"$CP\" presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java $O/t/TdTest.java 2>&1 | tail\ncd $O && java -cp \"$O/m:$CP\" org.testng.TestNG -testclass TdTest 2>&1 | tail -15; rm -rf $O",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 6.9s
[TestNG] Running:
  Command line suite

FATAL: Test class TdTest's name should start with Test
JVM will be terminated

~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; O=$(mktemp -d); mkdir $O/m\nmvn -o -q -pl presto-main -am test-compile -Dair.check.skip-all=true -X 2>/dev/null | grep -oE \"/root/.m2/repository/[^ ,:]*\\.jar\" | sort -u > $O/jars\nCP=$(for m in presto-main presto-spi presto-parser presto-client presto-memory-context presto-geospatial-toolkit presto-array presto-plugin-toolkit presto-matching presto-tpch; do echo -n \"$PWD/$m/target/classes:$PWD/$m/target/test-classes:\"; done)$(grep -vE 'maven|plexus|surefire|errorprone|/org/codehaus' $O/jars | paste -sd:)\ncat > $O/TestTd.java <<'E'\nimport io.prestosql.operator.scalar.AbstractTestFunctions;\nimport org.testng.annotations.*;\nimport static io.prestosql.spi.type.VarcharType.createVarcharType;\npublic class TestTd extends AbstractTestFunctions {\n  @BeforeClass public void setUp(){ functionAssertions.getMetadata().addFunctions(io.prestosql.metadata.FunctionExtractor.extractFunctions(java.util.List.of(io.prestosql.teradata.functions.TeradataStringFunctions.class))); }\n  @Test public void testT(){\n    assertFunction(\"SUBSTRING(CAST('abc' AS CHAR(5)), 2)\", createVarcharType(5), \"bc  \");\n    assertFunction(\"SUBSTRING(CAST('abcd1234' AS CHAR(8)), 1, 4)\", createVarcharType(8), \"abcd\");\n  }\n}\nE\njavac --release 11 -proc:none -nowarn -d $O/m -cp \"$CP\" presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java $O/TestTd.java 2>&1 | tail\ncd $O && java -cp \"$O/m:$CP\" org.testng.TestNG -testclass TestTd 2>&1 | tail -15; cd /testbed; rm -rf $O; git status --short; git diff presto-main/src/main",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 62.2s
[TestNG] Running:
  Command line suite


===============================================
Command line suite
Total tests run: 1, Failures: 0, Skips: 1
Configuration Failures: 1, Skips: 1
===============================================

 M presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
 M presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java
 M presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java
diff --git a/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java b/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
index 2fb86d047f..983b141883 100644
--- a/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
+++ b/presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
@@ -309,10 +309,10 @@ public final class StringFunctions
     @Description("Suffix starting at given index")
     @ScalarFunction("substr")
     @LiteralParameters("x")
-    @SqlType("char(x)")
-    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
+    @SqlType("varchar(x)")
+    public static Slice charSubstr(@LiteralParameter("x") Long x, @SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start)
     {
-        return substr(utf8, start);
+        return substr(padSpaces(utf8, x.intValue()), start);
     }

     @Description("Substring of given length starting at an index")
@@ -367,10 +367,10 @@ public final class StringFunctions
     @Description("Substring of given length starting at an index")
     @ScalarFunction("substr")
     @LiteralParameters("x")
-    @SqlType("char(x)")
-    public static Slice charSubstr(@SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
+    @SqlType("varchar(x)")
+    public static Slice charSubstr(@LiteralParameter("x") Long x, @SqlType("char(x)") Slice utf8, @SqlType(StandardTypes.BIGINT) long start, @SqlType(StandardTypes.BIGINT) long length)
     {
-        return trimTrailingSpaces(substr(utf8, start, length));
+        return substr(padSpaces(utf8, x.intValue()), start, length);
     }

     @ScalarFunction

~~~

**Assistant**

~~~
The harness's setup failed, so that run checked nothing. I'll get the actual error.
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; O=$(mktemp -d); mkdir $O/m\nmvn -o -q -pl presto-main -am test-compile -Dair.check.skip-all=true -X 2>/dev/null | grep -oE \"/root/.m2/repository/[^ ,:]*\\.jar\" | sort -u > $O/jars\nCP=$(for m in presto-main presto-spi presto-parser presto-client presto-memory-context presto-geospatial-toolkit presto-array presto-plugin-toolkit presto-matching presto-tpch; do echo -n \"$PWD/$m/target/classes:$PWD/$m/target/test-classes:\"; done)$(grep -vE 'maven|plexus|surefire|errorprone|/org/codehaus' $O/jars | paste -sd:)\ncat > $O/TestTd.java <<'E'\nimport io.prestosql.operator.scalar.AbstractTestFunctions;\nimport static io.prestosql.spi.type.VarcharType.createVarcharType;\npublic class TestTd extends AbstractTestFunctions {\n  public static void main(String[] a) throws Exception { try { TestTd t = new TestTd(); t.initTestFunctions();\n    t.functionAssertions.getMetadata().addFunctions(io.prestosql.metadata.FunctionExtractor.extractFunctions(java.util.List.of(io.prestosql.teradata.functions.TeradataStringFunctions.class)));\n    t.assertFunction(\"SUBSTRING(CAST('abc' AS CHAR(5)), 2)\", createVarcharType(5), \"bc  \");\n    t.assertFunction(\"SUBSTRING(CAST('abcd1234' AS CHAR(8)), 1, 4)\", createVarcharType(8), \"abcd\");\n    System.out.println(\"PASSED\"); System.exit(0);\n  } catch (Throwable e) { e.printStackTrace(); System.exit(1); } }\n}\nE\njavac --release 11 -proc:none -nowarn -d $O/m -cp \"$CP\" presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java $O/TestTd.java 2>&1 | tail\ncd $O && java -cp \"$O/m:$CP\" TestTd 2>&1 | grep -v \"^\\s*at java\" | tail -30; rm -rf $O",
 "timeout_s": 900
}
~~~

**Result 21**

~~~
exit code 0, 47.9s
java.lang.NoClassDefFoundError: org/codehaus/plexus/PlexusContainerException
	at io.prestosql.server.PluginManagerConfig.<init>(PluginManagerConfig.java:30)
	at io.prestosql.testing.LocalQueryRunner.<init>(LocalQueryRunner.java:364)
	at io.prestosql.testing.LocalQueryRunner$Builder.build(LocalQueryRunner.java:933)
	at io.prestosql.operator.scalar.FunctionAssertions.<init>(FunctionAssertions.java:226)
	at io.prestosql.operator.scalar.AbstractTestFunctions.initTestFunctions(AbstractTestFunctions.java:78)
	at TestTd.main(TestTd.java:4)
Caused by: java.lang.ClassNotFoundException: org.codehaus.plexus.PlexusContainerException
	... 6 more

~~~

**Assistant**

~~~
My filter for the classpath removed `plexus`, which the test needs. I'll loosen it.
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; O=$(mktemp -d); mkdir $O/m\nmvn -o -q -pl presto-main -am test-compile -Dair.check.skip-all=true -X 2>/dev/null | grep -oE \"/root/.m2/repository/[^ ,:]*\\.jar\" | sort -u > $O/jars\nCP=$(for m in presto-main presto-spi presto-parser presto-client presto-memory-context presto-geospatial-toolkit presto-array presto-plugin-toolkit presto-matching presto-tpch; do echo -n \"$PWD/$m/target/classes:$PWD/$m/target/test-classes:\"; done)$(grep -vE 'surefire|errorprone|-plugin' $O/jars | paste -sd:)\ncat > $O/TestTd.java <<'E'\nimport io.prestosql.operator.scalar.AbstractTestFunctions;\nimport static io.prestosql.spi.type.VarcharType.createVarcharType;\npublic class TestTd extends AbstractTestFunctions {\n  public static void main(String[] a) throws Exception { try { TestTd t = new TestTd(); t.initTestFunctions();\n    t.functionAssertions.getMetadata().addFunctions(io.prestosql.metadata.FunctionExtractor.extractFunctions(java.util.List.of(io.prestosql.teradata.functions.TeradataStringFunctions.class)));\n    t.assertFunction(\"SUBSTRING(CAST('abc' AS CHAR(5)), 2)\", createVarcharType(5), \"bc  \");\n    t.assertFunction(\"SUBSTRING(CAST('abcd1234' AS CHAR(8)), 1, 4)\", createVarcharType(8), \"abcd\");\n    System.out.println(\"PASSED\"); System.exit(0);\n  } catch (Throwable e) { e.printStackTrace(); System.exit(1); } }\n}\nE\njavac --release 11 -proc:none -nowarn -d $O/m -cp \"$CP\" presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java $O/TestTd.java 2>&1 | tail\ncd $O && java -cp \"$O/m:$CP\" TestTd 2>&1 | grep -v \"^\\s*at java\" | tail -30; rm -rf $O",
 "timeout_s": 900
}
~~~

**Result 22**

~~~
exit code 0, 47.2s
io.prestosql.spi.PrestoException: line 1:1: Unexpected parameters (char(5), integer) for function substring. Expected: substring(varchar(x), bigint, bigint) , substring(varchar(x), bigint)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:946)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:333)
	at io.prestosql.sql.tree.FunctionCall.accept(FunctionCall.java:110)
	at io.prestosql.sql.tree.StackableAstVisitor.process(StackableAstVisitor.java:27)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.process(ExpressionAnalyzer.java:356)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer.analyze(ExpressionAnalyzer.java:294)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer.analyzeExpressions(ExpressionAnalyzer.java:1617)
	at io.prestosql.sql.planner.TypeAnalyzer.getTypes(TypeAnalyzer.java:52)
	at io.prestosql.sql.planner.TypeAnalyzer.getTypes(TypeAnalyzer.java:57)
	at io.prestosql.sql.planner.DesugarLikeRewriter.rewrite(DesugarLikeRewriter.java:53)
	at io.prestosql.sql.ExpressionTestUtils.lambda$planExpression$0(ExpressionTestUtils.java:111)
	at io.prestosql.transaction.TransactionBuilder.execute(TransactionBuilder.java:150)
	at io.prestosql.sql.ExpressionTestUtils.planExpression(ExpressionTestUtils.java:109)
	at io.prestosql.sql.ExpressionTestUtils.createExpression(ExpressionTestUtils.java:97)
	at io.prestosql.operator.scalar.FunctionAssertions.executeProjectionWithAll(FunctionAssertions.java:474)
	at io.prestosql.operator.scalar.FunctionAssertions.selectUniqueValue(FunctionAssertions.java:289)
	at io.prestosql.operator.scalar.FunctionAssertions.selectSingleValue(FunctionAssertions.java:284)
	at io.prestosql.operator.scalar.FunctionAssertions.assertFunction(FunctionAssertions.java:247)
	at io.prestosql.operator.scalar.AbstractTestFunctions.assertFunction(AbstractTestFunctions.java:90)
	at TestTd.main(TestTd.java:6)
Caused by: io.prestosql.spi.PrestoException: Unexpected parameters (char(5), integer) for function substring. Expected: substring(varchar(x), bigint, bigint) , substring(varchar(x), bigint)
	at io.prestosql.metadata.FunctionResolver.resolveFunction(FunctionResolver.java:136)
	at io.prestosql.metadata.MetadataManager.lambda$resolveFunction$24(MetadataManager.java:1433)
	at io.prestosql.metadata.MetadataManager.resolveFunction(MetadataManager.java:1433)
	at io.prestosql.sql.analyzer.ExpressionAnalyzer$Visitor.visitFunctionCall(ExpressionAnalyzer.java:934)
	... 19 more

~~~

**Solver note**

~~~
Teradata's SUBSTRING rejects CHAR input outright, so I'm removing those test cases, since the issue doesn't cover that; the spaces rule still holds from the CHAR to VARCHAR cast, length and the docs.


~~~

#### 23. edit

~~~
{
 "path": "/testbed/presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java",
 "old": "\n\n        assertFunction(\"SUBSTRING(CAST('abc' AS CHAR(5)), 2)\", createVarcharType(5), \"bc  \");\n        assertFunction(\"SUBSTRING(CAST('abcd1234' AS CHAR(8)), 1, 4)\", createVarcharType(8), \"abcd\");\n",
 "new": "\n"
}
~~~

**Result 23**

~~~
Edited /testbed/presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
cd /testbed; git status --short; git diff --check
~~~

**Result 24**

~~~
exit code 0, 0.6s
 M presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
 M presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java

~~~

**Assistant**

~~~
`substr` on a `CHAR(n)` column now returns an unpadded `varchar(n)`. The issue's example, `substr(col1, 1, 4)` on `abcd1234`, gives `abcd`. `SUBSTRING(x FROM a FOR b)` uses the same function, so it is fixed too.

**Fix:** in `StringFunctions.java`, both CHAR versions of `substr` (with and without a length) now return `varchar(x)` instead of `char(x)`.

**Behaviour to know about:**
- **Real spaces are kept:** a `CHAR(x)` value always has x characters, so spaces inside the requested range stay in the result. `substr(CAST('abc def' AS CHAR(7)), 1, 4)` gives `'abc '`.
- **Negative starts count the padding:** they are measured from the full CHAR length, so on `'abc'` as `CHAR(5)`, a start of -3 gives `'c  '`. This matches `length()`, the documentation, and casting CHAR to VARCHAR.

**Tests:**
- I changed `testCharSubstring` in `TestStringFunctions`, because it expected the old padded `char` results. The existing version of that test will fail against this fix. I also added the issue's example, plus cases for trailing spaces, negative starts, empty strings and NULL.
- The new cases failed before the fix. After it, all 144 tests in the six `presto-main` classes I ran pass, covering string, cast, CHAR, `LIKE`, varbinary and expression compiler tests. I skipped the build's style checks and did not run the full test suite.

The Teradata plugin's separate `substring(x, start)` function rejects CHAR input with an error. The issue doesn't cover that, so I left it alone.
~~~

Session completed.
