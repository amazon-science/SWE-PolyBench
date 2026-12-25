# trinodb__trino-2707

Local evaluation result: unresolved.

Submitted patch SHA-256: `1c6c69824987ef940a227a8c36738b8d7485d42eeae392dccf87e0a3e7508e80`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn "@Description(" --include=*.java . | wc -l; grep -rn "@Description(" --include=*.java . | grep -v '/src/test/' | sed 's/:[0-9]*:.*@Description/: @Description/' | awk -F: '{print $1}' | cut -d/ -f2-3 | sort | uniq -c; grep -rln "io.trino.spi.function.Description\|\.description(\|getDescription()" --include=*.java . | grep -v "^./plugin.*Config" | wc -l; grep -rniE "@Description|description" docs/src/main/sphinx/develop/functions.* .github/DEVELOPMENT.md README.md | head -20
~~~

#### 2. bash

~~~
cd /testbed; grep -rn "@Description(" --include=*.java . | grep -E '@Description\("[a-z]|\.\s*"\)|@Description\((|[^"].*)$|@Description\(" |  | "\)'
~~~

**Result 1**

~~~
exit code 0, 1.4s
2dd60c71da Remove redundant else
e3615c1e5e Compare enums with ==
51eb44eef7 Prevent IntelliJ from aligning in javadoc
479
     86 presto-geospatial/src
    346 presto-main/src
      2 presto-mongodb/src
      7 presto-teradata-functions/src
23
/usr/bin/grep: docs/src/main/sphinx/develop/functions.*: No such file or directory
/usr/bin/grep: .github/DEVELOPMENT.md: No such file or directory

~~~

**Result 2**

~~~
exit code 0, 0.2s
./presto-main/src/main/java/io/prestosql/type/UuidOperators.java:55:    @Description("generates a random UUID")
./presto-main/src/main/java/io/prestosql/operator/aggregation/VarianceAggregation.java:55:    @Description("Returns the sample variance of the argument")
./presto-main/src/main/java/io/prestosql/operator/aggregation/VarianceAggregation.java:71:    @Description("Returns the population variance of the argument")
./presto-main/src/main/java/io/prestosql/operator/aggregation/VarianceAggregation.java:87:    @Description("Returns the sample standard deviation of the argument")
./presto-main/src/main/java/io/prestosql/operator/aggregation/VarianceAggregation.java:104:    @Description("Returns the population standard deviation of the argument")
./presto-main/src/main/java/io/prestosql/operator/aggregation/CentralMomentsAggregation.java:56:    @Description("Returns the skewness of the argument")
./presto-main/src/main/java/io/prestosql/operator/aggregation/CentralMomentsAggregation.java:72:    @Description("Returns the (excess) kurtosis of the argument")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:51:    @Description("returns whether the pattern is contained within the string")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:78:    @Description("removes substrings matching a regular expression")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:87:    @Description("replaces substrings matching a regular expression by given string")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:200:    @Description("string(s) extracted using the given pattern")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:209:    @Description("group(s) extracted using the given pattern")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:242:    @Description("string extracted using the given pattern")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:252:    @Description("returns regex group of extracted string with a pattern")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:280:    @Description("returns array of strings split by pattern")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:315:    @Description("returns the index of the matched substring")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:324:    @Description("returns the index of the matched substring starting from the specified position")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:335:    @Description("returns the index of the n-th matched substring starting from the specified position")
./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java:378:    @Description("returns the number of times that a pattern occurs in a string")
./presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMapFunction.java:38:@Description("creates a map using entryDelimiter and keyValueDelimiter")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:90:    @Description("current date")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:103:    @Description("current time with time zone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:122:    @Description("current time without time zone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:134:    @Description("current time zone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:142:    @Description("current timestamp with time zone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:150:    @Description("current timestamp without time zone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:316:    @Description("truncate to the specified precision in the session timezone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:326:    @Description("truncate to the specified precision in the session timezone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:340:    @Description("truncate to the specified precision")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:350:    @Description("truncate to the specified precision in the session timezone")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:364:    @Description("truncate to the specified precision")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:374:    @Description("add the specified amount of date to the given date")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:384:    @Description("add the specified amount of time to the given time")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:398:    @Description("add the specified amount of time to the given time")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:412:    @Description("add the specified amount of time to the given timestamp")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:429:    @Description("add the specified amount of time to the given timestamp")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:442:    @Description("difference of the given dates in the given unit")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:451:    @Description("difference of the given times in the given unit")
./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java:466:    @Description("difference of the given times in the given unit")
./presto-main/src/main/java/io/prestos
...[54114 characters omitted]...
tring to the given Point, as a fraction of total 2d line length.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:648:    @Description("Returns a Point interpolated along a LineString at the fraction given.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:665:    @Description("Returns an array of Points interpolated along a LineString.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:734:    @Description("Returns X maxima of a bounding box of a Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:747:    @Description("Returns Y maxima of a bounding box of a Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:760:    @Description("Returns X minima of a bounding box of a Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:773:    @Description("Returns Y minima of a bounding box of a Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:786:    @Description("Returns the cardinality of the collection of interior rings of a polygon")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:800:    @Description("Returns an array of interior rings of a polygon")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:819:    @Description("Returns the cardinality of the geometry collection")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:835:    @Description("Returns a geometry that represents the point set union of the input geometries.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:843:    @Description("Returns a geometry that represents the point set union of the input geometries.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:898:    @Description("Returns the geometry element at the specified index (indices started with 1)")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:923:    @Description("Returns the vertex of a linestring at the specified index (indices started with 1) ")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:939:    @Description("Returns an array of geometries in the specified collection")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:965:    @Description("Returns the interior ring element at the specified index (indices start at 1)")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:980:    @Description("Returns the number of points in a Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:989:    @Description("Returns TRUE if and only if the line is closed and simple")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1001:    @Description("Returns the first point of a LINESTRING geometry as a Point")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1016:    @Description("Returns a \"simplified\" version of the given geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1037:    @Description("Returns the last point of a LINESTRING geometry as a Point")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1053:    @Description("Returns an array of points in a geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1094:    @Description("Return the X coordinate of the point")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1108:    @Description("Return the Y coordinate of the point")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1121:    @Description("Returns the closure of the combinatorial boundary of this Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1134:    @Description("Returns the bounding rectangular polygon of a Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1147:    @Description("Returns the lower left and upper right corners of bounding rectangular polygon of a Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1164:    @Description("Returns the Geometry value that represents the point set difference of two geometries")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1176:    @Description("Returns the 2-dimensional cartesian minimum distance (based on spatial ref) between two geometries in projected units")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1188:    @Description("Returns a line string representing the exterior ring of the POLYGON")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1201:    @Description("Returns the Geometry value that represents the point set intersection of two Geometries")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1236:    @Description("Returns the Geometry value that represents the point set symmetric difference of two Geometries")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1248:    @Description("Returns TRUE if and only if no points of right lie in the exterior of left, and at least one point of the interior of left lies in the interior of right")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1263:    @Description("Returns TRUE if the supplied geometries have some, but not all, interior points in common")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1278:    @Description("Returns TRUE if the Geometries do not spatially intersect - if they do not share any space together")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1293:    @Description("Returns TRUE if the given geometries represent the same geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1305:    @Description("Returns TRUE if the Geometries spatially intersect in 2D - (share any portion of space) and FALSE if they don't (they are Disjoint)")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1320:    @Description("Returns TRUE if the Geometries share space, are of the same dimension, but are not completely contained by each other")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1335:    @Description("Returns TRUE if this Geometry is spatially related to another Geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1347:    @Description("Returns TRUE if the geometries have at least one point in common, but their interiors do not intersect")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1362:    @Description("Returns TRUE if the geometry A is completely inside geometry B")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1376:    @Description("Returns the type of the geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1386:    @Description("Returns an array of spatial partition IDs for a given geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1401:    @Description("Returns an array of spatial partition IDs for a geometry representing a set of points within specified distance from the input geometry")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1458:    @Description("Calculates the great-circle distance between two points on the Earth's surface in kilometers")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1697:    @Description("Returns the great-circle distance in meters between two SphericalGeography points.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1727:    @Description("Returns the area of a geometry on the Earth's surface using spherical model")
./presto-tests/src/test/java/io/prestosql/execution/DeprecatedFunctionsPlugin.java:40:        @Description("Returns TRUE")
./presto-tests/src/test/java/io/prestosql/execution/DeprecatedFunctionsPlugin.java:48:        @Description("Returns TRUE")
./presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java:189:        @Description(EXPECTED_WARNING_MSG)
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataDateFunctions.java:62:    @Description("Formats a timestamp")
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataDateFunctions.java:77:    @Description("Converts a string to a DATE data type")
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataDateFunctions.java:93:    @Description("Converts a string to a TIMESTAMP data type")
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java:37:    @Description("Returns index of first occurrence of a substring (or 0 if not found)")
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java:58:    @Description("suffix starting at given index")
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java:80:    @Description("substring of given length starting at an index")
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java:103:    @Description("Returns the hexadecimal representation of the UTF-16BE encoding of the argument")

~~~

#### 3. bash

~~~
cd /testbed; grep -rnE "\.description\(|FunctionMetadata\(" --include=*.java core lib plugin testing | grep -v /target/ | head -80; cat core/trino-spi/src/main/java/io/trino/spi/function/Description.java | tail -20; git log --oneline -S'@Description("' -8 -- core/trino-main/src/test
~~~

**Result 3**

~~~
exit code 0, 0.4s
/usr/bin/grep: core: No such file or directory
/usr/bin/grep: lib: No such file or directory
/usr/bin/grep: plugin: No such file or directory
/usr/bin/grep: testing: No such file or directory
cat: core/trino-spi/src/main/java/io/trino/spi/function/Description.java: No such file or directory

~~~

**Assistant**

~~~
The repository is still on the `prestosql` layout. Next I'll check where descriptions come from other than the annotation, and what the tests assert.
~~~

#### 4. bash

~~~
cd /testbed; ls; cat presto-spi/src/main/java/io/prestosql/spi/function/Description.java | tail -15; grep -rlE "new FunctionMetadata\(" --include=*.java . ; echo; grep -rnA14 "new FunctionMetadata(" --include=*.java presto-*/src/main | grep -E '"[^"]*"|escription'; echo ---; grep -rn "getDescription()\|Description.class\|parseDescription" --include=*.java presto-main presto-spi presto-geospatial presto-ml presto-tests presto-mongodb | grep -v /target/
~~~

**Result 4**

~~~
exit code 0, 0.5s
CONTRIBUTING.md
LICENSE
README.md
bin
docker
mvnw
pom.xml
presto-accumulo
presto-array
presto-atop
presto-base-jdbc
presto-benchmark
presto-benchmark-driver
presto-benchto-benchmarks
presto-blackhole
presto-cassandra
presto-cli
presto-client
presto-docs
presto-elasticsearch
presto-example-http
presto-geospatial
presto-geospatial-toolkit
presto-google-sheets
presto-hive
presto-hive-hadoop2
presto-iceberg
presto-jdbc
presto-jmx
presto-kafka
presto-kinesis
presto-kudu
presto-local-file
presto-main
presto-matching
presto-memory
presto-memory-context
presto-memsql
presto-ml
presto-mongodb
presto-mysql
presto-noop
presto-orc
presto-parquet
presto-parser
presto-password-authenticators
presto-phoenix
presto-plugin-toolkit
presto-postgresql
presto-product-tests
presto-product-tests-launcher
presto-proxy
presto-raptor-legacy
presto-rcfile
presto-record-decoder
presto-redis
presto-redshift
presto-resource-group-managers
presto-server
presto-server-rpm
presto-session-property-managers
presto-spi
presto-sqlserver
presto-teradata-functions
presto-testing
presto-testing-server-launcher
presto-tests
presto-thrift
presto-thrift-api
presto-thrift-testing-server
presto-tpcds
presto-tpch
presto-verifier
src
package io.prestosql.spi.function;

import java.lang.annotation.Retention;
import java.lang.annotation.Target;

import static java.lang.annotation.ElementType.METHOD;
import static java.lang.annotation.ElementType.TYPE;
import static java.lang.annotation.RetentionPolicy.RUNTIME;

@Retention(RUNTIME)
@Target({METHOD, TYPE})
public @interface Description
{
    String value();
}
./presto-main/src/main/java/io/prestosql/operator/aggregation/MapAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/DecimalAverageAggregation.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/ArbitraryAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/DecimalSumAggregation.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/AbstractMinMaxBy.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/AbstractMinMaxByNAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/ChecksumAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/CountColumn.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/arrayagg/ArrayAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/AbstractMinMaxNAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/RealAverageAggregation.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/multimapagg/MultimapAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/ParametricAggregation.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/ReduceAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/AbstractMinMaxAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/QuantileDigestAggregationFunction.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/histogram/Histogram.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/MapUnionAggregation.java
./presto-main/src/main/java/io/prestosql/operator/aggregation/MergeQuantileDigestFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ElementToArrayConcatFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayToElementConcatFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/MapZipWithFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformKeysFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ApplyFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ConcatFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/JsonStringToRowCast.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayConstructor.java
./presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformValuesFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/InvokeFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/MapFilterFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayJoin.java
./presto-main/src/main/java/io/prestosql/operator/scalar/JsonStringToArrayCast.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ZipFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/TryCastFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/AbstractGreatestLeast.java
./presto-main/src/main/java/io/prestosql/operator/scalar/MapElementAtFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayTransformFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFlattenFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/JsonStringToMapCast.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ParametricScalar.java
./presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayConcatFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/MapConcatFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/MapConstructor.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReduceFunction.java
./presto-main/src/main/java/io/prestosql/operator/scalar/ZipWithFunction.java
./presto-main/src/main/java/io/prestosql/operator/window/SqlWindowFunction.java
./presto-main/src/main/java/io/prestosql/metadata/SqlOperator.java
./presto-main/src/main/java/io/prestosql/metadata/PolymorphicScalarFunctionBuilder.java
./presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java
./presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
./presto-main/src/test/java/io/prestosql/opera
...[30882 characters omitted]...
ul_sleeping_sum",
presto-testing/src/main/java/io/prestosql/testing/StatefulSleepingSum.java-50-                        ImmutableList.of(typeVariable("bigint")),
---
presto-main/src/main/java/io/prestosql/connector/system/AbstractPropertiesSystemTable.java:89:                        propertyMetadata.getDescription());
presto-main/src/main/java/io/prestosql/operator/aggregation/AggregationFromAnnotationsParser.java:45:import static io.prestosql.operator.annotations.FunctionsParserHelper.parseDescription;
presto-main/src/main/java/io/prestosql/operator/aggregation/AggregationFromAnnotationsParser.java:143:                parseDescription(aggregationDefinition),
presto-main/src/main/java/io/prestosql/operator/aggregation/AggregationFromAnnotationsParser.java:157:                                parseDescription(aggregationDefinition, toParse),
presto-main/src/main/java/io/prestosql/operator/aggregation/ParametricAggregation.java:70:                        details.getDescription().orElse(""),
presto-main/src/main/java/io/prestosql/operator/aggregation/AggregationHeader.java:42:    public Optional<String> getDescription()
presto-main/src/main/java/io/prestosql/operator/annotations/FunctionsParserHelper.java:267:    public static Optional<String> parseDescription(AnnotatedElement base, AnnotatedElement override)
presto-main/src/main/java/io/prestosql/operator/annotations/FunctionsParserHelper.java:269:        Optional<String> overrideDescription = parseDescription(override);
presto-main/src/main/java/io/prestosql/operator/annotations/FunctionsParserHelper.java:274:        return parseDescription(base);
presto-main/src/main/java/io/prestosql/operator/annotations/FunctionsParserHelper.java:277:    public static Optional<String> parseDescription(AnnotatedElement base)
presto-main/src/main/java/io/prestosql/operator/annotations/FunctionsParserHelper.java:279:        Description description = base.getAnnotation(Description.class);
presto-main/src/main/java/io/prestosql/operator/scalar/ScalarHeader.java:31:    public Optional<String> getDescription()
presto-main/src/main/java/io/prestosql/operator/scalar/annotations/ScalarImplementationHeader.java:31:import static io.prestosql.operator.annotations.FunctionsParserHelper.parseDescription;
presto-main/src/main/java/io/prestosql/operator/scalar/annotations/ScalarImplementationHeader.java:76:        Optional<String> description = parseDescription(annotated);
presto-main/src/main/java/io/prestosql/operator/scalar/annotations/ScalarImplementationHeader.java:108:    public Optional<String> getDescription()
presto-main/src/main/java/io/prestosql/operator/scalar/annotations/ScalarImplementationHeader.java:110:        return header.getDescription();
presto-main/src/main/java/io/prestosql/operator/scalar/ParametricScalar.java:55:                details.getDescription().orElse(""),
presto-main/src/main/java/io/prestosql/operator/window/ReflectionWindowFunctionSupplier.java:105:        Description description = annotatedElement.getAnnotation(Description.class);
presto-main/src/main/java/io/prestosql/operator/window/WindowFunctionSupplier.java:25:    String getDescription();
presto-main/src/main/java/io/prestosql/operator/window/AbstractWindowFunctionSupplier.java:43:    public final String getDescription()
presto-main/src/main/java/io/prestosql/operator/window/SqlWindowFunction.java:44:                nullToEmpty(supplier.getDescription()),
presto-main/src/main/java/io/prestosql/metadata/SessionPropertyManager.java:145:                    property.getDescription(),
presto-main/src/main/java/io/prestosql/metadata/SessionPropertyManager.java:165:                        property.getDescription(),
presto-main/src/main/java/io/prestosql/metadata/SessionPropertyManager.java:394:        public String getDescription()
presto-main/src/main/java/io/prestosql/metadata/FunctionMetadata.java:111:    public String getDescription()
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java:1419:                functionMetadata.getDescription(),
presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:548:                            new StringLiteral(nullToEmpty(function.getDescription()))))
presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java:615:                        new StringLiteral(sessionProperty.getDescription()),
presto-main/src/main/java/io/prestosql/sql/analyzer/ExpressionAnalyzer.java:955:                                functionMetadata.getDescription())));
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:113:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple exact aggregate description");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:306:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Aggregate with Decomposable=false");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:383:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple aggregate with two generic implementations");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:454:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple aggregate with @BlockPosition usage");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:540:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple implicit specialized aggregate");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:631:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple explicit specialized aggregate");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:711:        assertEquals(aggregation1.getFunctionMetadata().getDescription(), "Simple multi output function aggregate specialized description");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:716:        assertEquals(aggregation2.getFunctionMetadata().getDescription(), "Simple multi output function aggregate generic description");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:786:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple aggregate with operator injected");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:866:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple aggregate with type injected");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:944:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple aggregate with type literal");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:1018:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Parametric aggregate with parametric type returned");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:1093:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple aggregate with fixed parameter type injected");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForAggregates.java:1158:        assertEquals(aggregation.getFunctionMetadata().getDescription(), "Simple aggregate with fixed parameter type injected");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:96:        assertEquals(functionMetadata.getDescription(), "Simple scalar with single implementation based on class");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:182:        assertEquals(functionMetadata.getDescription(), "Simple scalar with nullable primitive");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:220:        assertEquals(functionMetadata.getDescription(), "Simple scalar with nullable complex type");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:256:        assertEquals(functionMetadata.getDescription(), "Simple scalar with single implementation based on method");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:303:        assertEquals(functionMetadata1.getDescription(), "Simple scalar with single implementation based on method 1");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:309:        assertEquals(functionMetadata2.getDescription(), "Simple scalar with single implementation based on method 2");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:351:        assertEquals(functionMetadata.getDescription(), "Parametric scalar description");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:401:        assertEquals(functionMetadata.getDescription(), "Parametric scalar with exact and generic implementations");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:443:        assertEquals(functionMetadata.getDescription(), "Parametric scalar with literal injected");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:505:        assertEquals(functionMetadata.getDescription(), "Parametric scalar with type injected though constructor");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:541:        assertEquals(functionMetadata.getDescription(), "Parametric scalar that uses TypeParameter with fixed type");
presto-main/src/test/java/io/prestosql/operator/TestAnnotationEngineForScalars.java:583:        assertEquals(functionMetadata.getDescription(), "Parametric scalar that uses TypeParameter with partially fixed type");
presto-spi/src/main/java/io/prestosql/spi/session/PropertyMetadata.java:88:    public String getDescription()

~~~

#### 5. bash

~~~
cd /testbed; grep -rnE "SHOW FUNCTIONS" --include=*.java --include=*.sql --include=*.result --include=*.rst . | grep -v /target/; python3 --version; cat > /dev/null; grep -rhoE '@Description\(.*' --include=*.java . | grep -vE '^@Description\(".*"\)$'; echo ---multi; grep -rnA3 -E '@Description\(("[^"]*" \+)?$|@Description\([^)]*$' --include=*.java .; echo; git log --oneline -8 -S'escription' -- '*src/test/java*Function*'
~~~

#### 6. bash

~~~
cd /testbed; grep -rnE '@Description\("([^A-Z]|.*[. ]"\))' --include=*.java . | sed -E 's/^\.\/([^:]*\/)([^:\/]*:[0-9]+):\s*/\2 /' | head -150
~~~

#### 7. bash

~~~
cd /testbed; grep -rnE '@Description\("([^A-Z]|.*[. ]"\))' --include=*.java . | sed -E 's/^\.\/([^:]*\/)([^:\/]*:[0-9]+):\s*/\2 /' | tail -n +151
~~~

**Result 5**

~~~
exit code 0, 2.0s
./presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java:49:        assertions.assertQuery("SHOW FUNCTIONS LIKE 'split%'",
./presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java:61:        assertions.assertQuery("SHOW FUNCTIONS LIKE 'split$_to$_%' ESCAPE '$'",
./presto-parser/src/main/java/io/prestosql/sql/SqlFormatter.java:761:            builder.append("SHOW FUNCTIONS");
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:803:        assertStatement("SHOW FUNCTIONS", new ShowFunctions(Optional.empty(), Optional.empty()));
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:804:        assertStatement("SHOW FUNCTIONS LIKE '%'", new ShowFunctions(Optional.of("%"), Optional.empty()));
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParser.java:805:        assertStatement("SHOW FUNCTIONS LIKE '%' ESCAPE '$'", new ShowFunctions(Optional.of("%"), Optional.of("$")));
./presto-parser/src/test/java/io/prestosql/sql/parser/TestSqlParserErrorHandling.java:142:                {"SHOW FUNCTIONS LIKE '%$_%' ESCAPE",
./presto-docs/src/main/sphinx/release/release-0.190.rst:17:* Ignore case when sorting the output of ``SHOW FUNCTIONS``.
./presto-docs/src/main/sphinx/release/release-325.rst:15:* Add support for ``LIKE`` predicate to ``SHOW SESSION`` and ``SHOW FUNCTIONS``. (:issue:`1688`, :issue:`1692`)
./presto-docs/src/main/sphinx/sql/show-functions.rst:2:SHOW FUNCTIONS
./presto-docs/src/main/sphinx/sql/show-functions.rst:10:    SHOW FUNCTIONS [ LIKE pattern ]
./presto-cli/src/main/java/io/prestosql/cli/Help.java:30:                "SHOW FUNCTIONS\n" +
./presto-cli/src/main/java/io/prestosql/cli/TableNameCompleter.java:68:        return queryMetadata("SHOW FUNCTIONS");
./presto-cli/src/main/java/io/prestosql/cli/Completion.java:31:            "SHOW FUNCTIONS",
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:2634:        MaterializedResult result = computeActual("SHOW FUNCTIONS");
./presto-testing/src/main/java/io/prestosql/testing/AbstractTestDistributedQueries.java:285:        assertExplainAnalyze("EXPLAIN ANALYZE SHOW FUNCTIONS");
Python 3.9.23
@Description("Given a (latitude, longitude) point, a radius in kilometers and a zoom level, " +
@Description(EXPECTED_WARNING_MSG)
---multi
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:199:    @Description("Given a (latitude, longitude) point, a radius in kilometers and a zoom level, " +
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java-200-            "returns a minimum set of Bing tiles at specified zoom level that cover a circle of " +
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java-201-            "specified radius around the specified point.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java-202-    @ScalarFunction("bing_tiles_around")

8e242e803d Add deprecated function warning
72b70c53ff Add function metadata
269000132b Add Kinesis connector
731eb9a97c Add convex_hull_agg function
e13a99d10e Introduce yield signals to operators
6ae5918fc6 Use a builder for WindowNode matching
801f025846 Add LiteralParameter as ScalarImplementation dependency.
77897d3e9b Introduce most specific function selection algorithm

~~~

**Result 6**

~~~
exit code 0, 0.2s
UuidOperators.java:55 @Description("generates a random UUID")
JoniRegexpFunctions.java:51 @Description("returns whether the pattern is contained within the string")
JoniRegexpFunctions.java:78 @Description("removes substrings matching a regular expression")
JoniRegexpFunctions.java:87 @Description("replaces substrings matching a regular expression by given string")
JoniRegexpFunctions.java:200 @Description("string(s) extracted using the given pattern")
JoniRegexpFunctions.java:209 @Description("group(s) extracted using the given pattern")
JoniRegexpFunctions.java:242 @Description("string extracted using the given pattern")
JoniRegexpFunctions.java:252 @Description("returns regex group of extracted string with a pattern")
JoniRegexpFunctions.java:280 @Description("returns array of strings split by pattern")
JoniRegexpFunctions.java:315 @Description("returns the index of the matched substring")
JoniRegexpFunctions.java:324 @Description("returns the index of the matched substring starting from the specified position")
JoniRegexpFunctions.java:335 @Description("returns the index of the n-th matched substring starting from the specified position")
JoniRegexpFunctions.java:378 @Description("returns the number of times that a pattern occurs in a string")
SplitToMapFunction.java:38 @Description("creates a map using entryDelimiter and keyValueDelimiter")
DateTimeFunctions.java:90 @Description("current date")
DateTimeFunctions.java:103 @Description("current time with time zone")
DateTimeFunctions.java:122 @Description("current time without time zone")
DateTimeFunctions.java:134 @Description("current time zone")
DateTimeFunctions.java:142 @Description("current timestamp with time zone")
DateTimeFunctions.java:150 @Description("current timestamp without time zone")
DateTimeFunctions.java:316 @Description("truncate to the specified precision in the session timezone")
DateTimeFunctions.java:326 @Description("truncate to the specified precision in the session timezone")
DateTimeFunctions.java:340 @Description("truncate to the specified precision")
DateTimeFunctions.java:350 @Description("truncate to the specified precision in the session timezone")
DateTimeFunctions.java:364 @Description("truncate to the specified precision")
DateTimeFunctions.java:374 @Description("add the specified amount of date to the given date")
DateTimeFunctions.java:384 @Description("add the specified amount of time to the given time")
DateTimeFunctions.java:398 @Description("add the specified amount of time to the given time")
DateTimeFunctions.java:412 @Description("add the specified amount of time to the given timestamp")
DateTimeFunctions.java:429 @Description("add the specified amount of time to the given timestamp")
DateTimeFunctions.java:442 @Description("difference of the given dates in the given unit")
DateTimeFunctions.java:451 @Description("difference of the given times in the given unit")
DateTimeFunctions.java:466 @Description("difference of the given times in the given unit")
DateTimeFunctions.java:478 @Description("difference of the given times in the given unit")
DateTimeFunctions.java:495 @Description("difference of the given times in the given unit")
DateTimeFunctions.java:567 @Description("parses the specified date/time by the given format")
DateTimeFunctions.java:596 @Description("formats the given time by the given format")
DateTimeFunctions.java:642 @Description("formats the given time by the given format")
DateTimeFunctions.java:717 @Description("millisecond of the second of the given timestamp")
DateTimeFunctions.java:728 @Description("millisecond of the second of the given timestamp")
DateTimeFunctions.java:737 @Description("millisecond of the second of the given time")
DateTimeFunctions.java:748 @Description("millisecond of the second of the given time")
DateTimeFunctions.java:757 @Description("millisecond of the second of the given interval")
DateTimeFunctions.java:765 @Description("second of the minute of the given timestamp")
DateTimeFunctions.java:776 @Description("second of the minute of the given timestamp")
DateTimeFunctions.java:785 @Description("second of the minute of the given time")
DateTimeFunctions.java:796 @Description("second of the minute of the given time")
DateTimeFunctions.java:805 @Description("second of the minute of the given interval")
DateTimeFunctions.java:813 @Description("minute of the hour of the given timestamp")
DateTimeFunctions.java:826 @Description("minute of the hour of the given timestamp")
DateTimeFunctions.java:834 @Description("minute of the hour of the given time")
DateTimeFunctions.java:847 @Description("minute of the hour of the given time")
DateTimeFunctions.java:855 @Description("minute of the hour of the given interval")
DateTimeFunctions.java:863 @Description("hour of the day of the given timestamp")
DateTimeFunctions.java:876 @Description("hour of the day of the given timestamp")
DateTimeFunctions.java:884 @Description("hour of the day of the given time")
DateTimeFunctions.java:897 @Description("hour of the day of the given time")
DateTimeFunctions.java:905 @Description("hour of the day of the given interval")
DateTimeFunctions.java:913 @Description("day of the week of the given timestamp")
DateTimeFunctions.java:926 @Description("day of the week of the given timestamp")
DateTimeFunctions.java:934 @Description("day of the week of the given date")
DateTimeFunctions.java:942 @Description("day of the month of the given timestamp")
DateTimeFunctions.java:955 @Description("day of the month of the given timestamp")
DateTimeFunctions.java:963 @Description("day of the month of the given date")
DateTimeFunctions.java:971 @Description("day of the month of the given interval")
DateTimeFunctions.java:979 @Description("last day of the month of the given timestamp")
DateTimeFunctions.java:989 @Description("last day of the month of the given timestamp")
DateTimeFunctions.java:1002 @Description("last day of the month of the given date")
DateTimeFunctions.java:1011 @Description("day of the year of the given timestamp")
DateTimeFunctions.java:1024 @Description("day of the year of the given timestamp")
DateTimeFunctions.java:1032 @Description("day of the year of the given date")
DateTimeFunctions.java:1040 @Description("week of the year of the given timestamp")
DateTimeFunctions.java:1053 @Description("week of the year of the given timestamp")
DateTimeFunctions.java:1061 @Description("week of the year of the given date")
DateTimeFunctions.java:1069 @Description("year of the ISO week of the given timestamp")
DateTimeFunctions.java:1082 @Description("year of the ISO week of the given timestamp")
DateTimeFunctions.java:1090 @Description("year of the ISO week of the given date")
DateTimeFunctions.java:1098 @Description("month of the year of the given timestamp")
DateTimeFunctions.java:1111 @Description("month of the year of the given timestamp")
DateTimeFunctions.java:1119 @Description("month of the year of the given date")
DateTimeFunctions.java:1127 @Description("month of the year of the given interval")
DateTimeFunctions.java:1135 @Description("quarter of the year of the given timestamp")
DateTimeFunctions.java:1148 @Description("quarter of the year of the given timestamp")
DateTimeFunctions.java:1156 @Description("quarter of the year of the given date")
DateTimeFunctions.java:1164 @Description("year of the given timestamp")
DateTimeFunctions.java:1177 @Description("year of the given timestamp")
DateTimeFunctions.java:1185 @Description("year of the given date")
DateTimeFunctions.java:1193 @Description("year of the given interval")
DateTimeFunctions.java:1201 @Description("time zone minute of the given timestamp")
DateTimeFunctions.java:1209 @Description("time zone hour of the given timestamp")
DateTimeFunctions.java:1342 @Description("convert duration string to an interval")
WordStemFunction.java:78 @Description("returns the stem of a word in the English language")
WordStemFunction.java:87 @Description("returns the stem of a word in the given language")
ArraySortComparatorFunction.java:38 @Description("Sorts the given array with a lambda comparator.")
JoniRegexpReplaceLambdaFunction.java:39 @Description("replaces substrings matching a regular expression using a lambda function")
ArrayFilterFunction.java:28 @Description("return array containing elements that match the given predicate")
UrlFunctions.java:51 @Description("extract protocol from url")
UrlFunctions.java:62 @Description("extract host from url")
UrlFunctions.java:73 @Description("extract port from url")
UrlFunctions.java:87 @Description("extract part from url")
UrlFunctions.java:98 @Description("extract query from url")
UrlFunctions.java:109 @Description("extract fragment from url")
UrlFunctions.java:120 @Description("extract query parameter from url")
UrlFunctions.java:149 @Description("escape a string for use in URL query parameter names and values")
UrlFunctions.java:160 @Description("unescape a URL-encoded string")
Re2JRegexpReplaceLambdaFunction.java:36 @Description("replaces substrings matching a regular expression using a lambda function")
QuantileDigestFunctions.java:42 @Description("Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
QuantileDigestFunctions.java:50 @Description("Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
QuantileDigestFunctions.java:58 @Description("Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
QuantileDigestFunctions.java:66 @Description("For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
QuantileDigestFunctions.java:79 @Description("For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
QuantileDigestFunctions.java:92 @Description("For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
Re2JRegexpFunctions.java:38 @Description("returns substrings matching a regular expression")
Re2JRegexpFunctions.java:47 @Description("removes substrings matching a regular expression")
Re2JRegexpFunctions.java:56 @Description("replaces substrings matching a regular expression by given string")
Re2JRegexpFunctions.java:71 @Description("string(s) extracted using the given pattern")
Re2JRegexpFunctions.java:80 @Description("group(s) extracted using the given pattern")
Re2JRegexpFunctions.java:90 @Description("string extracted using the given pattern")
Re2JRegexpFunctions.java:100 @Description("returns regex group of extracted string with a pattern")
Re2JRegexpFunctions.java:110 @Description("returns array of strings split by pattern")
Re2JRegexpFunctions.java:119 @Description("returns the index of the matched substring.")
Re2JRegexpFunctions.java:128 @Description("returns the index of the matched substring starting from the specified position")
Re2JRegexpFunctions.java:139 @Description("returns the index of the n-th matched substring starting from the specified position")
Re2JRegexpFunctions.java:175 @Description("returns the number of times that a pattern occurs in a string")
TypeOfFunction.java:27 @Description("textual representation of expression type")
SplitToMultimapFunction.java:39 @Description("creates a multimap by splitting a string into key/value pairs")
ArrayExceptFunction.java:26 @Description("Returns an array of elements that are in the first array but not the second, without duplicates.")
MapFromEntriesFunction.java:36 @Description("construct a map from an array of entries")
ArraySortFunction.java:36 @Description("Sorts the given array in ascending order according to the natural ordering of its elements.")
MathFunctions.java:97 @Description("absolute value")
MathFunctions.java:106 @Description("absolute value")
MathFunctions.java:115 @Description("absolute value")
MathFunctions.java:124 @Description("absolute value")
MathFunctions.java:133 @Description("absolute value")
MathFunctions.java:142 @Description("absolute value")
MathFunctions.java:169 @Description("absolute value")
MathFunctions.java:177 @Description("arc cosine")
MathFunctions.java:185 @Description("arc sine")
MathFunctions.java:193 @Description("arc tangent")
MathFunctions.java:201 @Description("arc tangent of given fraction")
MathFunctions.java:209 @Description("cube root")
MathFunctions.java:217 @Description("round up to nearest integer")
MathFunctions.java:225 @Description("round up to nearest integer")
MathFunctions.java:233 @Description("round up to nearest integer")
MathFunctions.java:241 @Description("round up to nearest integer")
MathFunctions.java:249 @Description("round up to nearest integer")
MathFunctions.java:257 @Description("round up to nearest integer")
MathFunctions.java:266 @Description("round up to nearest integer")
MathFunctions.java:305 @Description("round to integer by dropping digits after decimal point")
MathFunctions.java:313 @Description("round to integer by dropping digits after decimal point")

~~~

**Result 7**

~~~
exit code 0, 0.3s
MathFunctions.java:322 @Description("cosine")
MathFunctions.java:330 @Description("hyperbolic cosine")
MathFunctions.java:338 @Description("converts an angle in radians to degrees")
MathFunctions.java:362 @Description("round down to nearest integer")
MathFunctions.java:370 @Description("round down to nearest integer")
MathFunctions.java:378 @Description("round down to nearest integer")
MathFunctions.java:386 @Description("round down to nearest integer")
MathFunctions.java:394 @Description("round down to nearest integer")
MathFunctions.java:403 @Description("round down to nearest integer")
MathFunctions.java:445 @Description("round down to nearest integer")
MathFunctions.java:453 @Description("natural logarithm")
MathFunctions.java:461 @Description("logarithm to given base")
MathFunctions.java:469 @Description("logarithm to base 2")
MathFunctions.java:477 @Description("logarithm to base 10")
MathFunctions.java:485 @Description("remainder of given quotient")
MathFunctions.java:493 @Description("remainder of given quotient")
MathFunctions.java:501 @Description("remainder of given quotient")
MathFunctions.java:509 @Description("remainder of given quotient")
MathFunctions.java:517 @Description("remainder of given quotient")
MathFunctions.java:534 @Description("remainder of given quotient")
MathFunctions.java:542 @Description("the constant Pi")
MathFunctions.java:550 @Description("value raised to the power of exponent")
MathFunctions.java:558 @Description("converts an angle in degrees to radians")
MathFunctions.java:566 @Description("a pseudo-random value")
MathFunctions.java:574 @Description("a pseudo-random number between 0 and value (exclusive)")
MathFunctions.java:583 @Description("a pseudo-random number between 0 and value (exclusive)")
MathFunctions.java:592 @Description("a pseudo-random number between 0 and value (exclusive)")
MathFunctions.java:601 @Description("a pseudo-random number between 0 and value (exclusive)")
MathFunctions.java:610 @Description("inverse of normal cdf given a mean, std, and probability")
MathFunctions.java:621 @Description("normal cdf given a mean, standard deviation, and value")
MathFunctions.java:633 @Description("inverse of Beta cdf given a, b parameters and probability")
MathFunctions.java:661 @Description("round to nearest integer")
MathFunctions.java:669 @Description("round to nearest integer")
MathFunctions.java:677 @Description("round to nearest integer")
MathFunctions.java:685 @Description("round to nearest integer")
MathFunctions.java:693 @Description("round to nearest integer")
MathFunctions.java:707 @Description("round to nearest integer")
MathFunctions.java:721 @Description("round to nearest integer")
MathFunctions.java:735 @Description("round to nearest integer")
MathFunctions.java:758 @Description("round to nearest integer")
MathFunctions.java:766 @Description("round to given number of decimal places")
MathFunctions.java:774 @Description("round to given number of decimal places")
MathFunctions.java:791 @Description("round to given number of decimal places")
MathFunctions.java:810 @Description("round to nearest integer")
MathFunctions.java:861 @Description("round to given number of decimal places")
MathFunctions.java:926 @Description("round to integer by dropping digits after decimal point")
MathFunctions.java:966 @Description("round to integer by dropping given number of digits after decimal point")
MathFunctions.java:1010 @Description("signum")
MathFunctions.java:1046 @Description("signum")
MathFunctions.java:1054 @Description("signum")
MathFunctions.java:1062 @Description("signum")
MathFunctions.java:1070 @Description("signum")
MathFunctions.java:1078 @Description("signum")
MathFunctions.java:1086 @Description("sine")
MathFunctions.java:1094 @Description("square root")
MathFunctions.java:1102 @Description("tangent")
MathFunctions.java:1110 @Description("hyperbolic tangent")
MathFunctions.java:1118 @Description("test if value is not-a-number")
MathFunctions.java:1126 @Description("test if value is finite")
MathFunctions.java:1134 @Description("test if value is infinite")
MathFunctions.java:1142 @Description("constant representing not-a-number")
MathFunctions.java:1158 @Description("convert a number to a string in the given base")
MathFunctions.java:1167 @Description("convert a string in the given base to a number")
MathFunctions.java:1265 @Description("cosine similarity between the given sparse vectors")
DataSizeFunctions.java:36 @Description("converts data size string to bytes")
TryFunction.java:35 @Description("internal try function for desugaring TRY")
WilsonInterval.java:29 @Description("binomial confidence interval lower bound using Wilson score")
WilsonInterval.java:37 @Description("binomial confidence interval upper bound using Wilson score")
MultimapFromEntriesFunction.java:38 @Description("construct a multimap from an array of entries")
HyperLogLogFunctions.java:29 @Description("compute the cardinality of a HyperLogLog instance")
HyperLogLogFunctions.java:37 @Description("an empty HyperLogLog instance")
ArrayShuffleFunction.java:29 @Description("Generates a random permutation of the given array.")
VarbinaryFunctions.java:41 @Description("length of the given binary")
VarbinaryFunctions.java:49 @Description("encode binary data as base64")
VarbinaryFunctions.java:57 @Description("decode base64 encoded binary data")
VarbinaryFunctions.java:71 @Description("decode base64 encoded binary data")
VarbinaryFunctions.java:84 @Description("encode binary data as base64 using the URL safe alphabet")
VarbinaryFunctions.java:92 @Description("decode URL safe base64 encoded binary data")
VarbinaryFunctions.java:106 @Description("decode URL safe base64 encoded binary data")
VarbinaryFunctions.java:119 @Description("encode binary data as hex")
VarbinaryFunctions.java:127 @Description("decode hex encoded binary data")
VarbinaryFunctions.java:144 @Description("encode value as a 64-bit 2's complement big endian varbinary")
VarbinaryFunctions.java:154 @Description("decode bigint value from a 64-bit 2's complement big endian varbinary")
VarbinaryFunctions.java:165 @Description("encode value as a 32-bit 2's complement big endian varbinary")
VarbinaryFunctions.java:175 @Description("decode bigint value from a 32-bit 2's complement big endian varbinary")
VarbinaryFunctions.java:186 @Description("encode value as a big endian varbinary according to IEEE 754 single-precision floating-point format")
VarbinaryFunctions.java:196 @Description("decode the 32-bit big-endian binary in IEEE 754 single-precision floating-point format")
VarbinaryFunctions.java:205 @Description("encode value as a big endian varbinary according to IEEE 754 double-precision floating-point format")
VarbinaryFunctions.java:215 @Description("decode the 64-bit big-endian binary in IEEE 754 double-precision floating-point format")
VarbinaryFunctions.java:224 @Description("compute md5 hash")
VarbinaryFunctions.java:232 @Description("compute sha1 hash")
VarbinaryFunctions.java:240 @Description("compute sha256 hash")
VarbinaryFunctions.java:248 @Description("compute sha512 hash")
VarbinaryFunctions.java:270 @Description("compute xxhash64 hash")
VarbinaryFunctions.java:280 @Description("compute SpookyHashV2 32-bit hash")
VarbinaryFunctions.java:290 @Description("compute SpookyHashV2 64-bit hash")
VarbinaryFunctions.java:300 @Description("decode hex encoded binary data")
VarbinaryFunctions.java:308 @Description("compute CRC-32")
VarbinaryFunctions.java:318 @Description("suffix starting at given index")
VarbinaryFunctions.java:326 @Description("substring of given length starting at an index")
VarbinaryFunctions.java:409 @Description("pads a varbinary on the left")
VarbinaryFunctions.java:417 @Description("pads a varbinary on the right")
StringFunctions.java:68 @Description("convert Unicode code point to a string")
StringFunctions.java:81 @Description("returns Unicode code point of a single character string")
StringFunctions.java:91 @Description("count of code points of the given string")
StringFunctions.java:100 @Description("count of code points of the given string")
StringFunctions.java:109 @Description("returns length of a character string without trailing spaces")
StringFunctions.java:117 @Description("greedily removes occurrences of a pattern in a string")
StringFunctions.java:126 @Description("greedily replaces occurrences of a pattern with a string")
StringFunctions.java:193 @Description("reverse all code points in a given string")
StringFunctions.java:202 @Description("returns index of first occurrence of a substring (or 0 if not found)")
StringFunctions.java:211 @Description("returns index of n-th occurrence of a substring (or 0 if not found)")
StringFunctions.java:271 @Description("suffix starting at given index")
StringFunctions.java:309 @Description("suffix starting at given index")
StringFunctions.java:318 @Description("substring of given length starting at an index")
StringFunctions.java:367 @Description("substring of given length starting at an index")
StringFunctions.java:422 @Description("splits a string by a delimiter and returns the specified field (counting from one)")
StringFunctions.java:471 @Description("removes whitespace from the beginning of a string")
StringFunctions.java:480 @Description("removes whitespace from the beginning of a string")
StringFunctions.java:489 @Description("removes whitespace from the end of a string")
StringFunctions.java:498 @Description("removes whitespace from the end of a string")
StringFunctions.java:507 @Description("removes whitespace from the beginning and end of a string")
StringFunctions.java:516 @Description("removes whitespace from the beginning and end of a string")
StringFunctions.java:525 @Description("remove the longest string containing only given characters from the beginning of a string")
StringFunctions.java:534 @Description("remove the longest string containing only given characters from the beginning of a string")
StringFunctions.java:543 @Description("remove the longest string containing only given characters from the end of a string")
StringFunctions.java:552 @Description("remove the longest string containing only given characters from the end of a string")
StringFunctions.java:561 @Description("remove the longest string containing only given characters from the beginning and end of a string")
StringFunctions.java:570 @Description("remove the longest string containing only given characters from the beginning and end of a string")
StringFunctions.java:620 @Description("converts the string to lower case")
StringFunctions.java:629 @Description("converts the string to lower case")
StringFunctions.java:638 @Description("converts the string to upper case")
StringFunctions.java:647 @Description("converts the string to upper case")
StringFunctions.java:709 @Description("pads a string on the left")
StringFunctions.java:718 @Description("pads a string on the right")
StringFunctions.java:727 @Description("computes Levenshtein distance between two strings")
StringFunctions.java:779 @Description("computes Hamming distance between two strings")
StringFunctions.java:810 @Description("transforms the string to normalized form")
StringFunctions.java:826 @Description("decodes the UTF-8 encoded string")
StringFunctions.java:834 @Description("decodes the UTF-8 encoded string")
StringFunctions.java:860 @Description("decodes the UTF-8 encoded string")
StringFunctions.java:871 @Description("encodes the string to UTF-8")
StringFunctions.java:881 @Description("concatenates given character strings")
BitwiseFunctions.java:28 @Description("count number of set bits in 2's complement representation")
BitwiseFunctions.java:47 @Description("bitwise NOT in 2's complement arithmetic")
BitwiseFunctions.java:55 @Description("bitwise AND in 2's complement arithmetic")
BitwiseFunctions.java:63 @Description("bitwise OR in 2's complement arithmetic")
BitwiseFunctions.java:71 @Description("bitwise XOR in 2's complement arithmetic")
ArrayReverseFunction.java:27 @Description("Returns an array which has the reversed order of the given array.")
MapEntriesFunction.java:31 @Description("construct an array of entries from a given map")
SessionFunctions.java:31 @Description("current user")
SessionFunctions.java:39 @Description("retrieve current path")
TestStringFunctions.java:59 @Description("varchar length")
BenchmarkRoundFunction.java:112 @Description("round to given number of decimal places")
ObjectIdFunctions.java:50 @Description("mongodb ObjectId")
ObjectIdFunctions.java:58 @Description("mongodb ObjectId from the given string")
GeometryUnionAgg.java:35 @Description("Returns a geometry that represents the point set union of the input geometries.")
ConvexHullAggregation.java:42 @Description("Returns a geometry that is the convex hull of all the geometries in the set.")
GeoFunctions.java:363 @Description("Converts a SphericalGeography object to a Geometry object.")
GeoFunctions.java:538 @Description("Returns the reason for why the input geometry is not valid. Returns null if the input is valid.")
GeoFunctions.java:622 @Description("Returns a float between 0 and 1 representing the location of the closest point on the LineString to the given Point, as a fraction of total 2d line length.")
GeoFunctions.java:648 @Description("Returns a Point interpolated along a LineString at the fraction given.")
GeoFunctions.java:665 @Description("Returns an array of Points interpolated along a LineString.")
GeoFunctions.java:835 @Description("Returns a geometry that represents the point set union of the input geometries.")
GeoFunctions.java:843 @Description("Returns a geometry that represents the point set union of the input geometries.")
GeoFunctions.java:923 @Description("Returns the vertex of a linestring at the specified index (indices started with 1) ")
GeoFunctions.java:1697 @Description("Returns the great-circle distance in meters between two SphericalGeography points.")
TeradataStringFunctions.java:58 @Description("suffix starting at given index")
TeradataStringFunctions.java:80 @Description("substring of given length starting at an index")

~~~

#### 8. bash

~~~
cd /testbed; sed -n 25,85p presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java; sed -n 2625,2690p presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java; sed -n 70,135p presto-main/src/main/java/io/prestosql/metadata/FunctionMetadata.java; grep -rn "class .*DeprecatedFunctionWarning" -A3 --include=*.java . | head; grep -n "EXPECTED_WARNING_MSG" -r --include=*.java presto-tests | head -3; grep -rn "split_to_map\|convert.*lower case" --include=*.java --include=*.txt . | grep '"' | grep -v "/target/" | grep -i "creates\|scalar" | head
~~~

**Result 8**

~~~
exit code 0, 0.5s
    public void init()
    {
        assertions = new QueryAssertions();
    }

    @AfterClass(alwaysRun = true)
    public void teardown()
    {
        assertions.close();
        assertions = null;
    }

    @Test
    public void testShowCatalogsLikeWithEscape()
    {
        assertions.assertFails("SHOW CATALOGS LIKE 't$_%' ESCAPE ''", "Escape string must be a single character");
        assertions.assertFails("SHOW CATALOGS LIKE 't$_%' ESCAPE '$$'", "Escape string must be a single character");
        assertions.assertQuery("SHOW CATALOGS LIKE '%$_%' ESCAPE '$'", "VALUES('testing_catalog')");
        assertions.assertQuery("SHOW CATALOGS LIKE '$_%' ESCAPE '$'", "SELECT 'testing_catalog' WHERE FALSE");
    }

    @Test
    public void testShowFunctionLike()
    {
        assertions.assertQuery("SHOW FUNCTIONS LIKE 'split%'",
                "VALUES " +
                        "(cast('split' AS VARCHAR(24)), cast('array(varchar(x))' AS VARCHAR(28)), cast('varchar(x), varchar(y)' AS VARCHAR(62)), cast('scalar' AS VARCHAR(9)), true, cast('' AS VARCHAR(131)))," +
                        "('split', 'array(varchar(x))', 'varchar(x), varchar(y), bigint', 'scalar', true, '')," +
                        "('split_part', 'varchar(x)', 'varchar(x), varchar(y), bigint', 'scalar', true, 'splits a string by a delimiter and returns the specified field (counting from one)')," +
                        "('split_to_map', 'map(varchar,varchar)', 'varchar, varchar, varchar', 'scalar', true, 'creates a map using entryDelimiter and keyValueDelimiter')," +
                        "('split_to_multimap', 'map(varchar,array(varchar))', 'varchar, varchar, varchar', 'scalar', true, 'creates a multimap by splitting a string into key/value pairs')");
    }

    @Test
    public void testShowFunctionsLikeWithEscape()
    {
        assertions.assertQuery("SHOW FUNCTIONS LIKE 'split$_to$_%' ESCAPE '$'",
                "VALUES " +
                        "(cast('split_to_map' AS VARCHAR(24)), cast('map(varchar,varchar)' AS VARCHAR(28)), cast('varchar, varchar, varchar' AS VARCHAR(62)), cast('scalar' AS VARCHAR(9)), true, cast('creates a map using entryDelimiter and keyValueDelimiter' AS VARCHAR(131)))," +
                        "('split_to_multimap', 'map(varchar,array(varchar))', 'varchar, varchar, varchar', 'scalar', true, 'creates a multimap by splitting a string into key/value pairs')");
    }

    @Test
    public void testShowSessionLike()
    {
        assertions.assertQuery(
                "SHOW SESSION LIKE '%page_row_c%'",
                "VALUES ('filter_and_project_min_output_page_row_count', cast('256' as VARCHAR(14)), cast('256' as VARCHAR(14)), 'integer', cast('Experimental: Minimum output page row count for filter and project operators' as VARCHAR(118)))");
    }

    @Test
    public void testShowSessionLikeWithEscape()
    {
        assertions.assertFails("SHOW SESSION LIKE 't$_%' ESCAPE ''", "Escape string must be a single character");
        assertions.assertFails("SHOW SESSION LIKE 't$_%' ESCAPE '$$'", "Escape string must be a single character");
        assertions.assertQuery(
                "SHOW SESSION LIKE '%page$_row$_c%' ESCAPE '$'",
                "VALUES ('filter_and_project_min_output_page_row_count', cast('256' as VARCHAR(14)), cast('256' as VARCHAR(14)), 'integer', cast('Experimental: Minimum output page row count for filter and project operators' as VARCHAR(118)))");
    }

    @Test

    private ZonedDateTime zonedDateTime(String value)
    {
        return ZONED_DATE_TIME_FORMAT.parse(value, ZonedDateTime::from);
    }

    @Test
    public void testShowFunctions()
    {
        MaterializedResult result = computeActual("SHOW FUNCTIONS");
        ImmutableMultimap<String, MaterializedRow> functions = Multimaps.index(result.getMaterializedRows(), input -> {
            assertEquals(input.getFieldCount(), 6);
            return (String) input.getField(0);
        });

        assertTrue(functions.containsKey("avg"), "Expected function names " + functions + " to contain 'avg'");
        assertEquals(functions.get("avg").asList().size(), 6);
        assertEquals(functions.get("avg").asList().get(0).getField(1), "decimal(p,s)");
        assertEquals(functions.get("avg").asList().get(0).getField(2), "decimal(p,s)");
        assertEquals(functions.get("avg").asList().get(0).getField(3), "aggregate");
        assertEquals(functions.get("avg").asList().get(1).getField(1), "double");
        assertEquals(functions.get("avg").asList().get(1).getField(2), "bigint");
        assertEquals(functions.get("avg").asList().get(1).getField(3), "aggregate");
        assertEquals(functions.get("avg").asList().get(2).getField(1), "double");
        assertEquals(functions.get("avg").asList().get(2).getField(2), "double");
        assertEquals(functions.get("avg").asList().get(2).getField(3), "aggregate");
        assertEquals(functions.get("avg").asList().get(3).getField(1), "interval day to second");
        assertEquals(functions.get("avg").asList().get(3).getField(2), "interval day to second");
        assertEquals(functions.get("avg").asList().get(3).getField(3), "aggregate");
        assertEquals(functions.get("avg").asList().get(4).getField(1), "interval year to month");
        assertEquals(functions.get("avg").asList().get(4).getField(2), "interval year to month");
        assertEquals(functions.get("avg").asList().get(4).getField(3), "aggregate");
        assertEquals(functions.get("avg").asList().get(5).getField(1), "real");
        assertEquals(functions.get("avg").asList().get(5).getField(2), "real");
        assertEquals(functions.get("avg").asList().get(5).getField(3), "aggregate");

        assertTrue(functions.containsKey("abs"), "Expected function names " + functions + " to contain 'abs'");
        assertEquals(functions.get("abs").asList().get(0).getField(3), "scalar");
        assertEquals(functions.get("abs").asList().get(0).getField(4), true);

        assertTrue(functions.containsKey("rand"), "Expected function names " + functions + " to contain 'rand'");
        assertEquals(functions.get("rand").asList().get(0).getField(3), "scalar");
        assertEquals(functions.get("rand").asList().get(0).getField(4), false);

        assertTrue(functions.containsKey("rank"), "Expected function names " + functions + " to contain 'rank'");
        assertEquals(functions.get("rank").asList().get(0).getField(3), "window");

        assertTrue(functions.containsKey("rank"), "Expected function names " + functions + " to contain 'split_part'");
        assertEquals(functions.get("split_part").asList().get(0).getField(1), "varchar(x)");
        assertEquals(functions.get("split_part").asList().get(0).getField(2), "varchar(x), varchar(y), bigint");
        assertEquals(functions.get("split_part").asList().get(0).getField(3), "scalar");

        assertFalse(functions.containsKey("like"), "Expected function names " + functions + " not to contain 'like'");
    }

    @Test
    public void testInformationSchemaFiltering()
    {
        assertQuery(
                "SELECT table_name FROM information_schema.tables WHERE table_name = 'orders' LIMIT 1",
                "SELECT 'orders' table_name");
        assertQuery(
                "SELECT table_name FROM information_schema.columns WHERE data_type = 'bigint' AND table_name = 'customer' and column_name = 'custkey' LIMIT 1",
                "SELECT 'customer' table_name");
    }

        this.functionId = requireNonNull(functionId, "functionId is null");
        this.signature = requireNonNull(signature, "signature is null");
        this.nullable = nullable;
        this.argumentDefinitions = ImmutableList.copyOf(requireNonNull(argumentDefinitions, "argumentDefinitions is null"));
        this.hidden = hidden;
        this.deterministic = deterministic;
        this.description = requireNonNull(description, "description is null");
        this.kind = requireNonNull(kind, "kind is null");
        this.deprecated = deprecated;
    }

    public FunctionId getFunctionId()
    {
        return functionId;
    }

    public Signature getSignature()
    {
        return signature;
    }

    public boolean isNullable()
    {
        return nullable;
    }

    public List<FunctionArgumentDefinition> getArgumentDefinitions()
    {
        return argumentDefinitions;
    }

    public boolean isHidden()
    {
        return hidden;
    }

    public boolean isDeterministic()
    {
        return deterministic;
    }

    public String getDescription()
    {
        return description;
    }

    public FunctionKind getKind()
    {
        return kind;
    }

    public boolean isDeprecated()
    {
        return deprecated;
    }

    @Override
    public String toString()
    {
        return signature.toString();
    }
}
./presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java:52:public class TestDeprecatedFunctionWarning
./presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java-53-{
./presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java-54-    private static final WarningCode DEPRECATED_FUNCTION_WARNING_CODE = StandardWarningCode.DEPRECATED_FUNCTION.toWarningCode();
./presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java-55-    private static final String EXPECTED_WARNING_MSG = "(DEPRECATED) Use foo() instead.";
presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java:55:    private static final String EXPECTED_WARNING_MSG = "(DEPRECATED) Use foo() instead.";
presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java:108:        if (warnings.size() != 1 || !warnings.get(0).getMessage().contains(EXPECTED_WARNING_MSG)) {
presto-tests/src/test/java/io/prestosql/execution/TestDeprecatedFunctionWarning.java:109:            fail("Expected warning: " + EXPECTED_WARNING_MSG);
./presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMapFunction.java:39:@ScalarFunction("split_to_map")
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java:620:    @Description("converts the string to lower case")
./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java:629:    @Description("converts the string to lower case")
./presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java:54:                        "('split_to_map', 'map(varchar,varchar)', 'varchar, varchar, varchar', 'scalar', true, 'creates a map using entryDelimiter and keyValueDelimiter')," +
./presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java:63:                        "(cast('split_to_map' AS VARCHAR(24)), cast('map(varchar,varchar)' AS VARCHAR(28)), cast('varchar, varchar, varchar' AS VARCHAR(62)), cast('scalar' AS VARCHAR(9)), true, cast('creates a map using entryDelimiter and keyValueDelimiter' AS VARCHAR(131)))," +

~~~

#### 9. bash

~~~
cd /testbed; for f in $(grep -rlE "new FunctionMetadata\(|extends SqlAggregationFunction|PolymorphicScalarFunctionBuilder|\.description\(|AbstractMinMax|AbstractGreatestLeast" --include=*.java */src/main); do echo "== $f"; grep -nE '"[^"]* [^"]*"|DESCRIPTION|escription' $f | grep -vE 'format\(|checkArg|requireNonNull|throw|checkState'; done
~~~

**Result 9**

~~~
exit code 0, 1.7s
== presto-main/src/main/java/io/prestosql/type/DecimalInequalityOperators.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
55:    private static final TypeSignature DECIMAL_SIGNATURE = new TypeSignature("decimal", typeVariable("a_precision"), typeVariable("a_scale"));
131:                                .methods("boxedShortShort", "boxedLongLong")
141:                                .methods("primitiveShortShort", "primitiveLongLong")
183:                                .methods("distinctShortShort", "distinctLongLong")))
277:                                .methods("betweenShortShortShort", "betweenLongLongLong")))
== presto-main/src/main/java/io/prestosql/type/UnknownType.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
== presto-main/src/main/java/io/prestosql/type/DecimalOperators.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
82:        TypeSignature decimalLeftSignature = new TypeSignature("decimal", typeVariable("a_precision"), typeVariable("a_scale"));
83:        TypeSignature decimalRightSignature = new TypeSignature("decimal", typeVariable("b_precision"), typeVariable("b_scale"));
84:        TypeSignature decimalResultSignature = new TypeSignature("decimal", typeVariable("r_precision"), typeVariable("r_scale"));
90:                        longVariableExpression("r_precision", "min(38, max(a_precision - a_scale, b_precision - b_scale) + max(a_scale, b_scale) + 1)"),
91:                        longVariableExpression("r_scale", "max(a_scale, b_scale)"))
103:                                .methods("addShortShortLong", "addLongLongLong", "addShortLongLong", "addLongShortLong")
164:        TypeSignature decimalLeftSignature = new TypeSignature("decimal", typeVariable("a_precision"), typeVariable("a_scale"));
165:        TypeSignature decimalRightSignature = new TypeSignature("decimal", typeVariable("b_precision"), typeVariable("b_scale"));
166:        TypeSignature decimalResultSignature = new TypeSignature("decimal", typeVariable("r_precision"), typeVariable("r_scale"));
172:                        longVariableExpression("r_precision", "min(38, max(a_precision - a_scale, b_precision - b_scale) + max(a_scale, b_scale) + 1)"),
173:                        longVariableExpression("r_scale", "max(a_scale, b_scale)"))
185:                                .methods("subtractShortShortLong", "subtractLongLongLong", "subtractShortLongLong", "subtractLongShortLong")
242:        TypeSignature decimalLeftSignature = new TypeSignature("decimal", typeVariable("a_precision"), typeVariable("a_scale"));
243:        TypeSignature decimalRightSignature = new TypeSignature("decimal", typeVariable("b_precision"), typeVariable("b_scale"));
244:        TypeSignature decimalResultSignature = new TypeSignature("decimal", typeVariable("r_precision"), typeVariable("r_scale"));
250:                        longVariableExpression("r_precision", "min(38, a_precision + b_precision)"),
251:                        longVariableExpression("r_scale", "a_scale + b_scale"))
260:                                .methods("multiplyShortShortShort", "multiplyShortShortLong", "multiplyLongLongLong", "multiplyShortLongLong", "multiplyLongShortLong")))
303:        TypeSignature decimalLeftSignature = new TypeSignature("decimal", typeVariable("a_precision"), typeVariable("a_scale"));
304:        TypeSignature decimalRightSignature = new TypeSignature("decimal", typeVariable("b_precision"), typeVariable("b_scale"));
305:        TypeSignature decimalResultSignature = new TypeSignature("decimal", typeVariable("r_precision"), typeVariable("r_scale"));
315:                        longVariableExpression("r_precision", "min(38, a_precision + b_scale + max(b_scale - a_scale, 0))"),
316:                        longVariableExpression("r_scale", "max(a_scale, b_scale)"))
325:                                .methods("divideShortShortShort", "divideShortLongShort", "divideLongShortShort", "divideShortShortLong", "divideLongLongLong", "divideShortLongLong", "divideLongShortLong")
466:                                .methods("modulusShortShortShort", "modulusLongLongLong", "modulusShortLongLong", "modulusShortLongShort", "modulusLongShortShort", "modulusLongShortLong")
473:        TypeSignature decimalLeftSignature = new TypeSignature("decimal", typeVariable("a_precision"), typeVariable("a_scale"));
474:        TypeSignature decimalRightSignature = new TypeSignature("decimal", typeVariable("b_precision"), typeVariable("b_scale"));
475:        TypeSignature decimalResultSignature = new TypeSignature("decimal", typeVariable("r_precision"), typeVariable("r_scale"));
479:                        longVariableExpression("r_precision", "min(b_precision - b_scale, a_precision - a_scale) + max(a_scale, b_scale)"),
480:                        longVariableExpression("r_scale", "max(a_scale, b_scale)"))
487:        long aRescale = longTenToNth(rescaleFactor(context.getLiteral("a_scale"), context.getLiteral("b_scale")));
488:        long bRescale = longTenToNth(rescaleFactor(context.getLiteral("b_scale"), context.getLiteral("a_scale")));
616:        @LiteralParameters({"p", "s"})
617:        @SqlType("decimal(p, s)")
618:        public static long negate(@SqlType("decimal(p, s)") long arg)
623:        @LiteralParameters({"p", "s"})
624:        @SqlType("decimal(p, s)")
625:        public static Slice negate(@SqlType("decimal(p, s)") Slice arg)
635:        @LiteralParameters({"p", "s"})
637:        public static long hashCode(@SqlType("decimal(p, s)") long value)
642:        @LiteralParameters({"p", "s"})
644:        public static long hashCode(@SqlType("decimal(p, s)") Slice value)
653:        @LiteralParameters({"p", "s"})
655:        public static boolean indeterminate(@SqlType("decimal(p, s)") long value, @IsNull boolean isNull)
660:        @LiteralParameters({"p", "s"})
662:        public static boolean indeterminate(@SqlType("decimal(p, s)") Slice value, @IsNull boolean isN
...[17727 characters omitted]...
            "lambda invoke function",
== presto-main/src/main/java/io/prestosql/operator/scalar/MapFilterFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
89:                        ImmutableList.of(typeVariable("K"), typeVariable("V")),
91:                        mapType(new TypeSignature("K"), new TypeSignature("V")),
93:                                mapType(new TypeSignature("K"), new TypeSignature("V")),
94:                                functionType(new TypeSignature("K"), new TypeSignature("V"), BOOLEAN.getTypeSignature())),
102:                "return map containing entries that match the given predicate",
204:                        .append(new IfStatement("if (keep != null && keep) ...")
== presto-main/src/main/java/io/prestosql/operator/scalar/ArrayJoin.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
63:    private static final String DESCRIPTION = "Concatenates the elements of the given array using a delimiter and an optional string to replace nulls";
110:                    DESCRIPTION,
137:                DESCRIPTION,
== presto-main/src/main/java/io/prestosql/operator/scalar/JsonStringToArrayCast.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
== presto-main/src/main/java/io/prestosql/operator/scalar/ZipFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
88:                "Merges the given arrays, element-wise, into a single array of rows.",
== presto-main/src/main/java/io/prestosql/operator/scalar/TryCastFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
50:                        ImmutableList.of(castableToTypeParameter("F", new TypeSignature("T")), typeVariable("T")),
== presto-main/src/main/java/io/prestosql/operator/scalar/AbstractGreatestLeast.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
75:    protected AbstractGreatestLeast(String name, OperatorType operatorType, String description)
89:                description,
126:        checkCondition(javaTypes.size() <= 127, NOT_SUPPORTED, "Too many arguments for function call %s()", signature.getName());
== presto-main/src/main/java/io/prestosql/operator/scalar/MapElementAtFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
58:                        ImmutableList.of(typeVariable("K"), typeVariable("V")),
61:                        ImmutableList.of(mapType(new TypeSignature("K"), new TypeSignature("V")), new TypeSignature("K")),
69:                "Get value for the given key, or null if it does not exist",
== presto-main/src/main/java/io/prestosql/operator/scalar/ArrayTransformFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
82:                        ImmutableList.of(typeVariable("T"), typeVariable("U")),
87:                                functionType(new TypeSignature("T"), new TypeSignature("U"))),
95:                "apply lambda to each element of the array",
194:        body.append(blockBuilder.invoke("getRegion", Block.class, subtract(blockBuilder.invoke("getPositionCount", int.class), positionCount), positionCount).ret());
== presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFlattenFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
61:                "Flattens the given array",
== presto-main/src/main/java/io/prestosql/operator/scalar/JsonStringToMapCast.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
43:                        ImmutableList.of(comparableTypeParameter("K"), typeVariable("V")),
45:                        mapType(new TypeSignature("K"), new TypeSignature("V")),
== presto-main/src/main/java/io/prestosql/operator/scalar/ParametricScalar.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
55:                details.getDescription().orElse(""),
83:                checkCondition(selectedImplementation == null, AMBIGUOUS_FUNCTION_IMPLEMENTATION, "Ambiguous implementation for %s with bindings %s", getFunctionMetadata().getSignature(), boundVariables.getTypeVariables());
93:                checkCondition(selectedImplementation == null, AMBIGUOUS_FUNCTION_IMPLEMENTATION, "Ambiguous implementation for %s with bindings %s", getFunctionMetadata().getSignature(), boundVariables.getTypeVariables());
== presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
101:                        .typeVariableConstraints(withVariadicBound("T", "row"))
109:                "formats the input arguments using a format string",
153:            String message = e.toString().replaceFirst("^java\\.util\\.(\\w+)Exception", "$1");
== presto-main/src/main/java/io/prestosql/operator/scalar/ArrayConcatFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
51:    private static final String DESCRIPTION = "Concatenates given arrays";
70:                DESCRIPTION,
== presto-main/src/main/java/io/prestosql/operator/scalar/MapConcatFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
56:    private static final String DESCRIPTION = "Concatenates given maps";
66:                        ImmutableList.of(typeVariable("K"), typeVariable("V")),
68:                        mapType(new TypeSignature("K"), new TypeSignature("V")),
69:                        ImmutableList.of(mapType(new TypeSignature("K"), new TypeSignature("V"))),
75:                DESCRIPTION,
== presto-main/src/main/java/io/prestosql/operator/scalar/MapConstructor.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
72:    private static final String DESCRIPTION = "Constructs a map from the given key/value arrays";
79:                        ImmutableList.of(comparableTypeParameter("K"), typeVariable("V")),
81:                        TypeSignature.mapType(new TypeSignature("K"), new TypeSignature("V")),
82:                        ImmutableList.of(arrayType(new TypeSignature("K")), arrayType(new TypeSignature("V"))),
90:                DESCRIPTION,
126:        checkCondition(keyBlock.getPositionCount() == valueBlock.getPositionCount(), INVALID_FUNCTION_ARGUMENT, "Key and value arrays must be the same length");
== presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReduceFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
55:                        ImmutableList.of(typeVariable("T"), typeVariable("S"), typeVariable("R")),
61:                                functionType(new TypeSignature("S"), new TypeSignature("T"), new TypeSignature("S")),
62:                                functionType(new TypeSignature("S"), new TypeSignature("R"))),
72:                "Reduce elements of the array into a single value",
== presto-main/src/main/java/io/prestosql/operator/scalar/ZipWithFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
60:                        ImmutableList.of(typeVariable("T"), typeVariable("U"), typeVariable("R")),
66:                                functionType(new TypeSignature("T"), new TypeSignature("U"), new TypeSignature("R"))),
75:                "merge two arrays, element-wise, into a single array using the lambda function",
== presto-main/src/main/java/io/prestosql/operator/window/SqlWindowFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
44:                nullToEmpty(supplier.getDescription()),
== presto-main/src/main/java/io/prestosql/metadata/SqlOperator.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
== presto-main/src/main/java/io/prestosql/metadata/PolymorphicScalarFunctionBuilder.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
47:    private String description = "";
78:    public PolymorphicScalarFunctionBuilder description(String description)
80:        this.description = description;
120:                        description,
246:                        "Explicit type is not set when null convention is BLOCK_AND_POSITION");
294:                    "The `argumentProperties` method must be invoked only once, and must be invoked before the `implementation` method");
== presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
52:                        ImmutableList.of(typeVariable("F"), typeVariable("T")),
83:                "Expected type %s to use (or can be converted into) Java type %s, but Java type is %s",
== presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
430:        verify(!tableHandle.getLayout().isPresent(), "layout should not be present");
1419:                functionMetadata.getDescription(),
== presto-main/src/main/java/io/prestosql/metadata/SqlScalarFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
== presto-main/src/main/java/io/prestosql/metadata/PolymorphicScalarFunction.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
110:                "method %s has not enough arguments: %s (should have at least %s)", method.getName(), method.getParameterCount(), resolvedTypes.size());
170:                "method %s has invalid number of arguments: %s (should have %s)", matchingMethod.getName(), matchingMethodArgumentCount, expectedArgumentsCount);
== presto-matching/src/main/java/io/prestosql/matching/DefaultPrinter.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
57:        appendLine("capturedAs(%s)", pattern.capture().description());
== presto-testing/src/main/java/io/prestosql/testing/StatefulSleepingSum.java
9: * distributed under the License is distributed on an "AS IS" BASIS,
63:                "testing not thread safe function",

~~~

#### 10. bash

~~~
cd /testbed; echo "file:letter count"; grep -rnoE '@Description\("[a-z]' --include=*.java . | sed -E 's/:[0-9]+:/ /' | sort | uniq -c; echo ---; grep -rnE '@Description\(".*[. ]"\)' --include=*.java .; echo; grep -rn "implements WindowFunctionSupplier\|extends AbstractWindowFunctionSupplier" --include=*.java . ; grep -rnE "^ *super\(.*\"[^\"]* [^\"]*\"" --include=*.java presto-main/src presto-ml/src presto-geospatial/src
~~~

**Result 10**

~~~
exit code 0, 0.5s
file:letter count
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFilterFunction.java @Description("r
      4 ./presto-main/src/main/java/io/prestosql/operator/scalar/BitwiseFunctions.java @Description("b
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/BitwiseFunctions.java @Description("c
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/DataSizeFunctions.java @Description("c
      5 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("a
      7 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("c
     15 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("d
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("f
      5 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("h
      3 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("l
     14 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("m
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("p
      3 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("q
      5 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("s
      7 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("t
      3 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("w
      7 ./presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java @Description("y
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/HyperLogLogFunctions.java @Description("a
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/HyperLogLogFunctions.java @Description("c
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java @Description("g
      9 ./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java @Description("r
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java @Description("s
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpReplaceLambdaFunction.java @Description("r
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/MapEntriesFunction.java @Description("c
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/MapFromEntriesFunction.java @Description("c
     16 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("a
      8 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("c
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("h
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("i
      3 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("l
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("n
     38 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("r
      8 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("s
      5 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("t
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java @Description("v
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/MultimapFromEntriesFunction.java @Description("c
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java @Description("g
      9 ./presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java @Description("r
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java @Description("s
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpReplaceLambdaFunction.java @Description("r
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/SessionFunctions.java @Description("c
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/SessionFunctions.java @Description("r
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMapFunction.java @Description("c
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMultimapFunction.java @Description("c
     10 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("c
      3 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("d
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("e
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("g
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("p
     17 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("r
      5 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("s
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java @Description("t
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/TryFunction.java @Description("i
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/TypeOfFunction.java @Description("t
      8 ./presto-main/src/main/java/io/prestosql/operator/scalar/UrlFunctions.java @Description("e
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/UrlFunctions.java @Description("u
      8 ./presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java @Description("c
     10 ./presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java @Description("d
      7 ./presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java @Description("e
      1 ./presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java @Description("l
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java @Description("p
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java @Description("s
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/WilsonInterval.java @Description("b
      2 ./presto-main/src/main/java/io/prestosql/operator/scalar/WordStemFunction.java @Description("r
      1 ./presto-main/src/main/java/io/prestosql/type/UuidOperators.java @Description("g
      1 ./presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkRoundFunction.java @Description("r
      1 ./presto-main/src/test/java/io/prestosql/operator/scalar/TestStringFunctions.java @Description("v
      2 ./presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java @Description("m
      2 ./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java @Description("s
---
./presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortComparatorFunction.java:38:@Description("Sorts the given array with a lambda comparator.")
./presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java:42:    @Description("Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
./presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java:50:    @Description("Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
./presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java:58:    @Description("Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
./presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java:66:    @Description("For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
./presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java:79:    @Description("For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
./presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java:92:    @Description("For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
./presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java:119:    @Description("returns the index of the matched substring.")
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayExceptFunction.java:26:@Description("Returns an array of elements that are in the first array but not the second, without duplicates.")
./presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortFunction.java:36:@Description("Sorts the given array in ascending order according to the natural ordering of its elements.")
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayShuffleFunction.java:29:@Description("Generates a random permutation of the given array.")
./presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReverseFunction.java:27:@Description("Returns an array which has the reversed order of the given array.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/GeometryUnionAgg.java:35:@Description("Returns a geometry that represents the point set union of the input geometries.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/ConvexHullAggregation.java:42:@Description("Returns a geometry that is the convex hull of all the geometries in the set.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:363:    @Description("Converts a SphericalGeography object to a Geometry object.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:538:    @Description("Returns the reason for why the input geometry is not valid. Returns null if the input is valid.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:622:    @Description("Returns a float between 0 and 1 representing the location of the closest point on the LineString to the given Point, as a fraction of total 2d line length.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:648:    @Description("Returns a Point interpolated along a LineString at the fraction given.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:665:    @Description("Returns an array of Points interpolated along a LineString.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:835:    @Description("Returns a geometry that represents the point set union of the input geometries.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:843:    @Description("Returns a geometry that represents the point set union of the input geometries.")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:923:    @Description("Returns the vertex of a linestring at the specified index (indices started with 1) ")
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java:1697:    @Description("Returns the great-circle distance in meters between two SphericalGeography points.")

./presto-main/src/main/java/io/prestosql/operator/window/ReflectionWindowFunctionSupplier.java:31:        extends AbstractWindowFunctionSupplier
./presto-main/src/main/java/io/prestosql/operator/window/AbstractWindowFunctionSupplier.java:25:        implements WindowFunctionSupplier
presto-main/src/main/java/io/prestosql/operator/aggregation/MaxNAggregationFunction.java:25:        super(NAME, t -> t::compareTo, "Returns the maximum values of the argument");
presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/MinByAggregationFunction.java:23:        super(true, "Returns the value of the first argument, associated with the minimum value of the second argument");
presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/MaxByNAggregationFunction.java:25:        super(NAME, t -> t::compareTo, "Returns the values of the first argument associated with the maximum values of the second argument");
presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/MaxByAggregationFunction.java:23:        super(false, "Returns the value of the first argument, associated with the maximum value of the second argument");
presto-main/src/main/java/io/prestosql/operator/aggregation/MaxAggregationFunction.java:25:        super(NAME, false, "Returns the maximum value of the argument");
presto-main/src/main/java/io/prestosql/operator/aggregation/MinAggregationFunction.java:25:        super(NAME, true, "Returns the minimum value of the argument");
presto-main/src/main/java/io/prestosql/operator/scalar/Least.java:25:        super("least", OperatorType.LESS_THAN, "get the smallest of the given values");
presto-main/src/main/java/io/prestosql/operator/scalar/Greatest.java:25:        super("greatest", OperatorType.GREATER_THAN, "get the largest of the given values");
presto-main/src/main/java/io/prestosql/operator/window/ReflectionWindowFunctionSupplier.java:50:        super(signature, getDescription(requireNonNull(type, "type is null")));
presto-main/src/main/java/io/prestosql/operator/unnest/ArrayOfRowsUnnester.java:50:        super(Iterables.toArray(requireNonNull(elementType, "elementType is null").getTypeParameters(), Type.class));
presto-main/src/main/java/io/prestosql/operator/PageTooLargeException.java:25:        super(PAGE_TOO_LARGE, "Remote page is too large");
presto-main/src/main/java/io/prestosql/execution/resourcegroups/QueryQueueFullException.java:30:        super(QUERY_QUEUE_FULL, format("Too many queued queries for \"%s\"", resourceGroup));
presto-main/src/main/java/io/prestosql/ExceededCpuLimitException.java:26:        super(EXCEEDED_CPU_LIMIT, "Exceeded CPU limit of " + duration.toString());
presto-main/src/main/java/io/prestosql/NotInTransactionException.java:27:        super(UNKNOWN_TRANSACTION, "Not in a transaction");
presto-main/src/main/java/io/prestosql/NotInTransactionException.java:32:        super(UNKNOWN_TRANSACTION, format("Unknown transaction ID: %s. Possibly expired? Commands ignored until end of transaction block", transactionId));
presto-main/src/main/java/io/prestosql/util/FinalizerService.java:113:            super(requireNonNull(referent, "referent is null"), requireNonNull(queue, "queue is null"));
presto-main/src/main/java/io/prestosql/server/remotetask/SimpleHttpResponseHandler.java:93:            super("Server returned SERVICE_UNAVAILABLE: " + uri);
presto-main/src/test/java/io/prestosql/operator/project/TestDictionaryAwarePageFilter.java:320:            super("value is negative: " + value);
presto-main/src/test/java/io/prestosql/operator/project/TestDictionaryAwarePageProjection.java:434:            super("value is negative: " + value);
presto-main/src/test/java/io/prestosql/server/TestServer.java:255:            super(requireNonNull(firstResults, "firstResults is null"));

~~~

#### 11. bash

~~~
cd /testbed; ls presto-main/target presto-main/target/classes 2>/dev/null | head; ls presto-main/src/test/java/io/prestosql/metadata | head -60; ls ~/.m2/repository/io/prestosql 2>/dev/null; grep -n -i "description\|style" -r README.md CONTRIBUTING.md presto-docs/src/main/sphinx/develop/functions.rst | head -20
~~~

**Result 11**

~~~
exit code 0, 0.2s
presto-main/target:
classes
generated-sources
generated-test-sources
maven-status
surefire-reports
test-classes

presto-main/target/classes:
io
AbstractMockMetadata.java
TestDiscoveryNodeManager.java
TestFunctionInvokerProvider.java
TestFunctionRegistry.java
TestInformationSchemaMetadata.java
TestInformationSchemaTableHandle.java
TestPolymorphicScalarFunction.java
TestQualifiedTablePrefix.java
TestSignature.java
TestSignatureBinder.java
TestStaticCatalogStoreConfig.java
TestSystemTableHandle.java
TestTableLayoutResult.java
presto-maven-plugin
tpch
README.md:79:### Code Style
README.md:81:We recommend you use IntelliJ as your IDE. The code style template for the project can be found in the [codestyle](https://github.com/airlift/codestyle) repository along with our general programming and Java guidelines. In addition to those you should also adhere to the following:
README.md:87:* Consider using String formatting (printf style formatting using the Java `Formatter` class): `format("Session property %s is invalid: %s", name, value)` (note that `format()` should always be statically imported). Sometimes, if you only need to append something, consider using the `+` operator.
presto-docs/src/main/sphinx/develop/functions.rst:42:about functions, including name, description, return type and parameter
presto-docs/src/main/sphinx/develop/functions.rst:50:        @Description("Returns TRUE if the argument is NULL")
presto-docs/src/main/sphinx/develop/functions.rst:87:    @Description("Returns TRUE if the argument is NULL")
presto-docs/src/main/sphinx/develop/functions.rst:127:    @Description("Returns TRUE if arguments are equal or both NULL")
presto-docs/src/main/sphinx/develop/functions.rst:160:        @Description("converts the string to alternating case")
presto-docs/src/main/sphinx/develop/functions.rst:291:uses a deprecated function. When a function is deprecated, the ``@Description``
presto-docs/src/main/sphinx/develop/functions.rst:300:        @Description("(DEPRECATED) Use good_function() instead")

~~~

**Solver note**

~~~
Most existing descriptions already start with a capital and end without a period, so I'm changing TestShowQueries, which pins the old lowercase text, and checking whether dropping the trailing period affects the VARCHAR(131) limit.


~~~

#### 12. bash

~~~
cd /testbed; echo -n "Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn." | wc -c; echo -n "For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn." | wc -c; grep -rhoE '@Description\(".*"\)' --include=*.java presto-main/src/main | awk '{print length($0)-16 ": " $0}' | sort -rn | uniq | head -5; sed -n 60,200p presto-main/src/test/java/io/prestosql/sql/query/QueryAssertions.java; sed -n 525,560p presto-main/src/main/java/io/prestosql/sql/rewrite/ShowQueriesRewrite.java
~~~

**Result 12**

~~~
exit code 0, 0.3s
131
131
131: @Description("Given an input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
131: @Description("For each input q between [0, 1], find the value whose rank in the sorted sequence of the n values represented by the qdigest is qn.")
99: @Description("encode value as a big endian varbinary according to IEEE 754 single-precision floating-point format")
99: @Description("encode value as a big endian varbinary according to IEEE 754 double-precision floating-point format")
97: @Description("remove the longest string containing only given characters from the beginning and end of a string")
        try {
            runner.execute(runner.getDefaultSession(), sql).toTestTypes();
            fail(format("Expected query to fail: %s", sql));
        }
        catch (RuntimeException exception) {
            if (!nullToEmpty(exception.getMessage()).matches(expectedMessageRegExp)) {
                fail(format("Expected exception message '%s' to match '%s' for query: %s", exception.getMessage(), expectedMessageRegExp, sql), exception);
            }
        }
    }

    public void assertQueryAndPlan(
            @Language("SQL") String actual,
            @Language("SQL") String expected,
            PlanMatchPattern pattern,
            Consumer<Plan> planValidator)
    {
        assertQuery(actual, expected);
        Plan plan = runner.createPlan(runner.getDefaultSession(), actual, WarningCollector.NOOP);
        PlanAssert.assertPlan(runner.getDefaultSession(), runner.getMetadata(), runner.getStatsCalculator(), plan, pattern);
        planValidator.accept(plan);
    }

    public void assertQuery(@Language("SQL") String actual, @Language("SQL") String expected)
    {
        assertQuery(actual, expected, false);
    }

    public void assertQueryOrdered(@Language("SQL") String actual, @Language("SQL") String expected)
    {
        assertQuery(actual, expected, true);
    }

    public void assertQuery(@Language("SQL") String actual, @Language("SQL") String expected, boolean ensureOrdering)
    {
        MaterializedResult actualResults = null;
        try {
            actualResults = execute(actual);
        }
        catch (RuntimeException ex) {
            fail("Execution of 'actual' query failed: " + actual, ex);
        }

        MaterializedResult expectedResults = null;
        try {
            expectedResults = execute(expected);
        }
        catch (RuntimeException ex) {
            fail("Execution of 'expected' query failed: " + expected, ex);
        }

        assertEquals(actualResults.getTypes(), expectedResults.getTypes(), "Types mismatch for query: \n " + actual + "\n:");

        List<MaterializedRow> actualRows = actualResults.getMaterializedRows();
        List<MaterializedRow> expectedRows = expectedResults.getMaterializedRows();

        if (ensureOrdering) {
            if (!actualRows.equals(expectedRows)) {
                assertEquals(actualRows, expectedRows, "For query: \n " + actual + "\n:");
            }
        }
        else {
            assertEqualsIgnoreOrder(actualRows, expectedRows, "For query: \n " + actual);
        }
    }

    public void assertQueryReturnsEmptyResult(@Language("SQL") String actual)
    {
        MaterializedResult actualResults = null;
        try {
            actualResults = execute(actual);
        }
        catch (RuntimeException ex) {
            fail("Execution of 'actual' query failed: " + actual, ex);
        }
        List<MaterializedRow> actualRows = actualResults.getMaterializedRows();
        assertEquals(actualRows.size(), 0);
    }

    public static void assertContains(MaterializedResult all, MaterializedResult expectedSubset)
    {
        for (MaterializedRow row : expectedSubset.getMaterializedRows()) {
            if (!all.getMaterializedRows().contains(row)) {
                fail(format("expected row missing: %s\nAll %s rows:\n    %s\nExpected subset %s rows:\n    %s\n",
                        row,
                        all.getMaterializedRows().size(),
                        Joiner.on("\n    ").join(Iterables.limit(all, 100)),
                        expectedSubset.getMaterializedRows().size(),
                        Joiner.on("\n    ").join(Iterables.limit(expectedSubset, 100))));
            }
        }
    }

    public MaterializedResult execute(@Language("SQL") String query)
    {
        MaterializedResult actualResults;
        actualResults = runner.execute(runner.getDefaultSession(), query).toTestTypes();
        return actualResults;
    }

    @Override
    public void close()
    {
        runner.close();
    }

    public QueryRunner getQueryRunner()
    {
        return runner;
    }

    protected void executeExclusively(Runnable executionBlock)
    {
        runner.getExclusiveLock().lock();
        try {
            executionBlock.run();
        }
        finally {
            runner.getExclusiveLock().unlock();
        }
    }
}

            return sqlProperties.build().entrySet().stream()
                    .map(entry -> new Property(new Identifier(entry.getKey()), entry.getValue()))
                    .collect(toImmutableList());
        }

        private static String toQualifiedName(Object objectName, Optional<String> columnName)
        {
            return columnName.map(s -> format("column %s of table %s", s, objectName))
                    .orElseGet(() -> "table " + objectName);
        }

        @Override
        protected Node visitShowFunctions(ShowFunctions node, Void context)
        {
            List<Expression> rows = metadata.listFunctions().stream()
                    .filter(function -> !function.isHidden())
                    .map(function -> row(
                            new StringLiteral(function.getSignature().getName()),
                            new StringLiteral(function.getSignature().getReturnType().toString()),
                            new StringLiteral(Joiner.on(", ").join(function.getSignature().getArgumentTypes())),
                            new StringLiteral(getFunctionType(function)),
                            function.isDeterministic() ? TRUE_LITERAL : FALSE_LITERAL,
                            new StringLiteral(nullToEmpty(function.getDescription()))))
                    .collect(toImmutableList());

            Map<String, String> columns = ImmutableMap.<String, String>builder()
                    .put("function_name", "Function")
                    .put("return_type", "Return Type")
                    .put("argument_types", "Argument Types")
                    .put("function_type", "Function Type")
                    .put("deterministic", "Deterministic")
                    .put("description", "Description")
                    .build();

            return simpleQuery(

~~~

#### 13. bash

~~~
cd /testbed; for f in $(grep -rlE "new FunctionMetadata\(|PolymorphicScalarFunctionBuilder|SqlScalarFunction.builder" --include=*.java */src); do perl -0777 -ne 'while(/new FunctionMetadata\((.*?)\)\s*[;,]\s*\n(?=\s*\n|\s*(?:true|false|\}|ImmutableList|this|Immut))/sg){my $b=$1; while($b=~/\n\s*("[^"\n]*"|\w*(?:DESCRIPTION|escription)\w*|nullToEmpty.*|.*escription\(\).*),\s*\n/g){print "$ARGV: $1\n"}}' $f; done; echo ---; grep -rnE '\.description\("' --include=*.java . ; grep -rnE 'DESCRIPTION = "' --include=*.java presto-main/src presto-geospatial/src presto-ml/src presto-testing/src; echo; grep -rnE '^\s+"[a-z][^"]* [^"]*",$' --include=*.java presto-main/src/main/java/io/prestosql/operator presto-main/src/main/java/io/prestosql/metadata presto-main/src/main/java/io/prestosql/type presto-testing/src/main presto-ml/src/main presto-geospatial/src/main
~~~

#### 14. bash

~~~
cd /testbed; sed -n 14,140p presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java; grep -n "listFunctions" -A12 presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java; grep -n "list()" -A8 presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java; grep -n "public.*Metadata\|public.*addFunctions\|public.*install" presto-main/src/test/java/io/prestosql/operator/scalar/{AbstractTestFunctions,FunctionAssertions}.java; ls presto-geospatial/src/test/java/io/prestosql/plugin/geospatial presto-teradata-functions/src/test/java/io/prestosql/teradata/functions presto-mongodb/src/test/java/io/prestosql/plugin/mongodb; grep -n "Description\|String.*DESC" -B2 -A6 presto-docs/src/main/sphinx/develop/functions.rst | sed -n 60,90p; ls ~/.m2/repository/org/apache/maven/plugins
~~~

**Result 13**

~~~
exit code 0, 3.1s
presto-main/src/main/java/io/prestosql/operator/scalar/MapZipWithFunction.java: "map_zip_with"
presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformKeysFunction.java: "transform_keys"
presto-main/src/main/java/io/prestosql/operator/scalar/ApplyFunction.java: "apply"
presto-main/src/main/java/io/prestosql/operator/scalar/ConcatFunction.java: "concat"
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayConstructor.java: "array_constructor"
presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformValuesFunction.java: "transform_values"
presto-main/src/main/java/io/prestosql/operator/scalar/InvokeFunction.java: "invoke"
presto-main/src/main/java/io/prestosql/operator/scalar/MapFilterFunction.java: "map_filter"
presto-main/src/main/java/io/prestosql/operator/scalar/ZipFunction.java: "zip"
presto-main/src/main/java/io/prestosql/operator/scalar/TryCastFunction.java: "TRY_CAST"
presto-main/src/main/java/io/prestosql/operator/scalar/MapElementAtFunction.java: "element_at"
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayTransformFunction.java: "transform"
presto-main/src/main/java/io/prestosql/operator/scalar/ParametricScalar.java: details.getDescription().orElse("")
presto-main/src/main/java/io/prestosql/operator/scalar/MapConstructor.java: "map"
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReduceFunction.java: "reduce"
presto-main/src/main/java/io/prestosql/operator/scalar/ZipWithFunction.java: "zip_with"
presto-main/src/main/java/io/prestosql/metadata/PolymorphicScalarFunctionBuilder.java: description
presto-main/src/main/java/io/prestosql/metadata/MetadataManager.java: functionMetadata.getDescription()
presto-main/src/test/java/io/prestosql/operator/scalar/BenchmarkArrayFilter.java: "exact_filter"
presto-main/src/test/java/io/prestosql/sql/gen/TestVarArgsToArrayAdapterGenerator.java: "var_args_sum"
presto-testing/src/main/java/io/prestosql/testing/StatefulSleepingSum.java: "stateful_sleeping_sum"
---
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayJoin.java:63:    private static final String DESCRIPTION = "Concatenates the elements of the given array using a delimiter and an optional string to replace nulls";
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayConcatFunction.java:51:    private static final String DESCRIPTION = "Concatenates given arrays";
presto-main/src/main/java/io/prestosql/operator/scalar/MapConcatFunction.java:56:    private static final String DESCRIPTION = "Concatenates given maps";
presto-main/src/main/java/io/prestosql/operator/scalar/MapConstructor.java:72:    private static final String DESCRIPTION = "Constructs a map from the given key/value arrays";

presto-main/src/main/java/io/prestosql/operator/aggregation/ArbitraryAggregationFunction.java:88:                        "return an arbitrary non-null input value",
presto-main/src/main/java/io/prestosql/operator/aggregation/arrayagg/ArrayAggregationFunction.java:78:                        "return an array of values",
presto-main/src/main/java/io/prestosql/operator/scalar/MapZipWithFunction.java:77:                "merge two maps into a single map by applying the lambda function to the pair of values with the same key",
presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformKeysFunction.java:111:                "apply lambda to each entry of the map and transform the key",
presto-main/src/main/java/io/prestosql/operator/scalar/ApplyFunction.java:67:                "lambda apply function",
presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformValuesFunction.java:109:                "apply lambda to each entry of the map and transform the value",
presto-main/src/main/java/io/prestosql/operator/scalar/InvokeFunction.java:61:                "lambda invoke function",
presto-main/src/main/java/io/prestosql/operator/scalar/annotations/ParametricScalarImplementation.java:137:                "all choices must have the same nullable parameter flags: %s",
presto-main/src/main/java/io/prestosql/operator/scalar/MapFilterFunction.java:102:                "return map containing entries that match the given predicate",
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayTransformFunction.java:95:                "apply lambda to each element of the array",
presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java:109:                "formats the input arguments using a format string",
presto-main/src/main/java/io/prestosql/operator/scalar/ZipWithFunction.java:75:                "merge two arrays, element-wise, into a single array using the lambda function",
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:693:                "implementation order sensitivity doesn't match for: %s",
presto-main/src/main/java/io/prestosql/metadata/FunctionRegistry.java:697:                "implementation decomposable doesn't match for: %s",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:103:                    "test string property",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:104:                    "test default",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:108:                    "test long property",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:114:                    "connector string property",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:115:                    "connector default",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:119:                    "connector long property",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:124:                    "connector boolean property",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:129:                    "connector double property",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:3779:                        "order by t1.a",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestQueries.java:5189:                "nationkey IN (SELECT 1) OR TRUE",
presto-testing/src/main/java/io/prestosql/testing/StatefulSleepingSum.java:63:                "testing not thread safe function",
presto-testing/src/main/java/io/prestosql/testing/AbstractTestIndexedQueries.java:386:                "select count(*) from (values (1), (cast(null as bigint))) x(orderkey) join orders using (orderkey)",

~~~

**Result 14**

~~~
exit code 0, 0.2s
package io.prestosql.metadata;

import com.google.common.collect.ImmutableList;
import com.google.common.collect.ImmutableSet;
import io.prestosql.operator.scalar.CustomFunctions;
import io.prestosql.operator.scalar.ScalarFunctionImplementation;
import io.prestosql.spi.function.OperatorType;
import io.prestosql.spi.function.ScalarFunction;
import io.prestosql.spi.function.SqlType;
import io.prestosql.spi.type.ArrayType;
import io.prestosql.spi.type.StandardTypes;
import io.prestosql.spi.type.Type;
import io.prestosql.spi.type.TypeSignature;
import io.prestosql.sql.tree.QualifiedName;
import org.testng.annotations.Test;

import java.lang.invoke.MethodHandles;
import java.util.Arrays;
import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;

import static com.google.common.collect.ImmutableList.toImmutableList;
import static com.google.common.collect.ImmutableSet.toImmutableSet;
import static io.prestosql.metadata.FunctionKind.SCALAR;
import static io.prestosql.metadata.MetadataManager.createTestMetadataManager;
import static io.prestosql.metadata.Signature.mangleOperatorName;
import static io.prestosql.metadata.Signature.typeVariable;
import static io.prestosql.metadata.Signature.unmangleOperator;
import static io.prestosql.operator.TypeSignatureParser.parseTypeSignature;
import static io.prestosql.operator.scalar.ScalarFunctionImplementation.ArgumentProperty.valueTypeArgumentProperty;
import static io.prestosql.operator.scalar.ScalarFunctionImplementation.NullConvention.RETURN_NULL_ON_NULL;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.DecimalType.createDecimalType;
import static io.prestosql.spi.type.HyperLogLogType.HYPER_LOG_LOG;
import static io.prestosql.sql.analyzer.TypeSignatureProvider.fromTypeSignatures;
import static io.prestosql.type.UnknownType.UNKNOWN;
import static java.lang.String.format;
import static java.util.Collections.nCopies;
import static java.util.stream.Collectors.toList;
import static org.testng.Assert.assertEquals;
import static org.testng.Assert.assertTrue;
import static org.testng.Assert.fail;

public class TestFunctionRegistry
{
    @Test
    public void testIdentityCast()
    {
        Signature exactOperator = createTestMetadataManager().getCoercion(HYPER_LOG_LOG, HYPER_LOG_LOG).getSignature();
        assertEquals(exactOperator.getName(), mangleOperatorName(OperatorType.CAST));
        assertEquals(
                exactOperator.getArgumentTypes().stream()
                        .map(Object::toString)
                        .collect(Collectors.toList()),
                ImmutableList.of(StandardTypes.HYPER_LOG_LOG));
        assertEquals(exactOperator.getReturnType().getBase(), StandardTypes.HYPER_LOG_LOG);
    }

    @Test
    public void testExactMatchBeforeCoercion()
    {
        Metadata metadata = createTestMetadataManager();
        boolean foundOperator = false;
        for (FunctionMetadata function : listOperators(metadata)) {
            OperatorType operatorType = unmangleOperator(function.getSignature().getName());
            if (operatorType == OperatorType.CAST || operatorType == OperatorType.SATURATED_FLOOR_CAST) {
                continue;
            }
            if (!function.getSignature().getTypeVariableConstraints().isEmpty()) {
                continue;
            }
            if (function.getSignature().getArgumentTypes().stream().anyMatch(TypeSignature::isCalculated)) {
                continue;
            }
            List<Type> argumentTypes = function.getSignature().getArgumentTypes().stream()
                    .map(metadata::getType)
                    .collect(toImmutableList());
            Signature exactOperator = metadata.resolveOperator(operatorType, argumentTypes).getSignature();
            assertEquals(exactOperator, function.getSignature());
            foundOperator = true;
        }
        assertTrue(foundOperator);
    }

    @Test(expectedExceptions = IllegalArgumentException.class, expectedExceptionsMessageRegExp = "\\QFunction already registered: custom_add(bigint,bigint):bigint\\E")
    public void testDuplicateFunctions()
    {
        List<SqlFunction> functions = new FunctionListBuilder()
                .scalars(CustomFunctions.class)
                .getFunctions()
                .stream()
                .filter(input -> input.getFunctionMetadata().getSignature().getName().equals("custom_add"))
                .collect(toImmutableList());

        Metadata metadata = createTestMetadataManager();
        metadata.addFunctions(functions);
        metadata.addFunctions(functions);
    }

    @Test(expectedExceptions = IllegalStateException.class, expectedExceptionsMessageRegExp = "'sum' is both an aggregation and a scalar function")
    public void testConflictingScalarAggregation()
    {
        List<SqlFunction> functions = new FunctionListBuilder()
                .scalars(ScalarSum.class)
                .getFunctions();

        createTestMetadataManager().addFunctions(functions);
    }

    @Test
    public void testResolveFunctionByExactMatch()
    {
        assertThatResolveFunction()
                .among(functionSignature("bigint", "bigint"))
                .forParameters(BIGINT, BIGINT)
                .returns(functionSignature("bigint", "bigint"));
    }

    @Test
    public void testResolveTypeParametrizedFunction()
    {
        assertThatResolveFunction()
                .among(functionSignature(ImmutableList.of("T", "T"), "boolean", ImmutableList.of(typeVariable("T"))))
                .forParameters(BIGINT, BIGINT)
                .returns(functionSignature("bigint", "bigint"));
    }
1329:    public List<FunctionMetadata> listFunctions()
1330-    {
1331-        return functions.list();
1332-    }
1333-
1334-    @Override
1335-    public FunctionInvokerProvider getFunctionInvokerProvider()
1336-    {
1337-        return new FunctionInvokerProvider(this);
1338-    }
1339-
1340-    @Override
1341-    public ResolvedFunction resolveFunction(QualifiedName name, List<TypeSignatureProvider> parameterTypes)
617:            for (FunctionMetadata existingFunction : this.functions.list()) {
618-                checkArgument(!functionMetadata.getFunctionId().equals(existingFunction.getFunctionId()), "Function already registered: %s", functionMetadata.getFunctionId());
619-                checkArgument(!functionMetadata.getSignature().equals(existingFunction.getSignature()), "Function already registered: %s", functionMetadata.getSignature());
620-            }
621-        }
622-        this.functions = new FunctionMap(this.functions, functions);
623-    }
624-
625:    public List<FunctionMetadata> list()
626-    {
627:        return functions.list();
628-    }
629-
630-    public Collection<FunctionMetadata> get(QualifiedName name)
631-    {
632-        return functions.get(name);
633-    }
634-
635-    public FunctionMetadata get(FunctionId functionId)
--
788:        public List<FunctionMetadata> list()
789-        {
790-            return ImmutableList.copyOf(functionsByName.values());
791-        }
792-
793-        public Collection<FunctionMetadata> get(QualifiedName name)
794-        {
795-            return functionsByName.get(name);
796-        }
presto-main/src/test/java/io/prestosql/operator/scalar/FunctionAssertions.java:224:    public Metadata getMetadata()
presto-main/src/test/java/io/prestosql/operator/scalar/FunctionAssertions.java:229:    public void installPlugin(Plugin plugin)
presto-main/src/test/java/io/prestosql/operator/scalar/FunctionAssertions.java:620:    public static Expression createExpression(String expression, Metadata metadata, TypeProvider symbolTypes)
presto-main/src/test/java/io/prestosql/operator/scalar/FunctionAssertions.java:625:    public static Expression createExpression(Session session, String expression, Metadata metadata, TypeProvider symbolTypes)
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial:
BenchmarkBingTilesAround.java
BenchmarkEnvelopeIntersection.java
BenchmarkGeometryAggregations.java
BenchmarkGeometryToBingTiles.java
BenchmarkSTArea.java
BenchmarkSTContains.java
BenchmarkSTEnvelope.java
BenchmarkSTIntersects.java
BenchmarkSTXMin.java
BenchmarkSpatialJoin.java
GeoQueryRunner.java
GeometryBenchmarkUtils.java
TestBingTileFunctions.java
TestEncodedPolylineFunctions.java
TestExtractSpatialInnerJoin.java
TestExtractSpatialLeftJoin.java
TestGeoFunctions.java
TestKdbTreeCasts.java
TestRewriteSpatialPartitioningAggregation.java
TestSpatialJoinOperator.java
TestSpatialJoinPlanning.java
TestSpatialJoins.java
TestSpatialPartitioningInternalAggregation.java
TestSphericalGeoFunctions.java
aggregation

presto-mongodb/src/test/java/io/prestosql/plugin/mongodb:
MongoQueryRunner.java
MongoServer.java
TestMongoClientConfig.java
TestMongoDistributedQueries.java
TestMongoIntegrationSmokeTest.java
TestMongoPlugin.java
TestMongoSession.java
TestMongoSplit.java
TestMongoTableHandle.java

presto-teradata-functions/src/test/java/io/prestosql/teradata/functions:
TestTeradataDateFunctions.java
TestTeradataFunctions.java
dateformat
maven-checkstyle-plugin
maven-compiler-plugin
maven-dependency-plugin
maven-enforcer-plugin
maven-plugins
maven-resources-plugin
maven-surefire-plugin

~~~

**Solver note**

~~~
Dropping the trailing periods would change SHOW FUNCTIONS output and QueryAssertions column types, but the issue asks for it explicitly, so I'm removing them, including those set in code. Writing the tests first.


~~~

#### 15. bash

~~~
cd /testbed; sed -n 14,75p presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java; echo =====; sed -n 14,110p presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java; echo ====; sed -n 14,80p presto-mongodb/src/test/java/io/prestosql/plugin/mongodb/TestMongoPlugin.java; grep -n "extractFunctions" -r --include=*.java presto-main/src presto-geospatial/src | head -4; grep -rn "getFunctions()" --include=*Plugin.java . | grep -v /target/; sed -n 285,310p presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java
~~~

**Result 15**

~~~
exit code 0, 0.4s
package io.prestosql.teradata.functions;

import io.prestosql.operator.scalar.AbstractTestFunctions;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static io.prestosql.spi.type.VarcharType.createVarcharType;

public class TestTeradataFunctions
        extends AbstractTestFunctions
{
    @BeforeClass
    public void setUp()
    {
        functionAssertions.installPlugin(new TeradataFunctionsPlugin());
    }

    @Test
    public void testIndex()
    {
        assertFunction("INDEX('high', 'ig')", BIGINT, 2L);
        assertFunction("INDEX('high', 'igx')", BIGINT, 0L);
        assertFunction("INDEX('Quadratically', 'a')", BIGINT, 3L);
        assertFunction("INDEX('foobar', 'foobar')", BIGINT, 1L);
        assertFunction("INDEX('foobar', 'foobar_baz')", BIGINT, 0L);
        assertFunction("INDEX('foobar', 'obar')", BIGINT, 3L);
        assertFunction("INDEX('zoo!', '!')", BIGINT, 4L);
        assertFunction("INDEX('x', '')", BIGINT, 1L);
        assertFunction("INDEX('', '')", BIGINT, 1L);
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
=====
package io.prestosql.plugin.geospatial;

import com.esri.core.geometry.Point;
import com.esri.core.geometry.ogc.OGCPoint;
import com.google.common.collect.ImmutableList;
import io.prestosql.geospatial.KdbTreeUtils;
import io.prestosql.geospatial.Rectangle;
import io.prestosql.operator.scalar.AbstractTestFunctions;
import io.prestosql.spi.block.Block;
import io.prestosql.spi.block.BlockBuilder;
import io.prestosql.spi.type.ArrayType;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

import static com.google.common.collect.ImmutableList.toImmutableList;
import static io.prestosql.geospatial.KdbTree.buildKdbTree;
import static io.prestosql.plugin.geospatial.GeometryType.GEOMETRY;
import static io.prestosql.spi.StandardErrorCode.INVALID_FUNCTION_ARGUMENT;
import static io.prestosql.spi.type.BigintType.BIGINT;
import static io.prestosql.spi.type.BooleanType.BOOLEAN;
import static io.prestosql.spi.type.DoubleType.DOUBLE;
import static io.prestosql.spi.type.IntegerType.INTEGER;
import static io.prestosql.spi.type.TinyintType.TINYINT;
import static io.prestosql.spi.type.VarcharType.VARCHAR;
import static java.lang.String.format;
import static org.testng.Assert.assertEquals;

public class TestGeoFunctions
        extends AbstractTestFunctions
{
    @BeforeClass
    protected void registerFunctions()
    {
        functionAssertions.installPlugin(new GeoPlugin());
    }

    @Test
    public void testSpatialPartitions()
    {
        String kdbTreeJson = makeKdbTreeJson();

        assertSpatialPartitions(kdbTreeJson, "POINT EMPTY", null);
        // points inside partitions
        assertSpatialPartitions(kdbTreeJson, "POINT (0 0)", ImmutableList.of(0));
        assertSpatialPartitions(kdbTreeJson, "POINT (3 1)", ImmutableList.of(2));
        // point on the border between two partitions
        assertSpatialPartitions(kdbTreeJson, "POINT (1 2.5)", ImmutableList.of(1));
        // point at the corner of three partitions
        assertSpatialPartitions(kdbTreeJson, "POINT (4.5 2.5)", ImmutableList.of(4));
        // points outside
        assertSpatialPartitions(kdbTreeJson, "POINT (2 6)", ImmutableList.of());
        assertSpatialPartitions(kdbTreeJson, "POINT (3 -1)", ImmutableList.of());
        assertSpatialPartitions(kdbTreeJson, "POINT (10 3)", ImmutableList.of());

        // geometry within a partition
        assertSpatialPartitions(kdbTreeJson, "MULTIPOINT (5 0.1, 6 2)", ImmutableList.of(3));
        // geometries spanning multiple partitions
        assertSpatialPartitions(kdbTreeJson, "MULTIPOINT (5 0.1, 5.5 3, 6 2)", ImmutableList.of(3, 4));
        assertSpatialPartitions(kdbTreeJson, "MULTIPOINT (3 2, 8 3)", ImmutableList.of(2, 3, 4, 5));
        // geometry outside
        assertSpatialPartitions(kdbTreeJson, "MULTIPOINT (2 6, 3 7)", ImmutableList.of());

        // with distance
        assertSpatialPartitions(kdbTreeJson, "POINT EMPTY", 1.2, null);
        assertSpatialPartitions(kdbTreeJson, "POINT (1 1)", 1.2, ImmutableList.of(0));
        assertSpatialPartitions(kdbTreeJson, "POINT (1 1)", 2.3, ImmutableList.of(0, 1, 2));
        assertSpatialPartitions(kdbTreeJson, "MULTIPOINT (5 0.1, 6 2)", 0.2, ImmutableList.of(3));
        assertSpatialPartitions(kdbTreeJson, "MULTIPOINT (5 0.1, 6 2)", 1.2, ImmutableList.of(2, 3, 4));
        assertSpatialPartitions(kdbTreeJson, "MULTIPOINT (2 6, 3 7)", 1.2, ImmutableList.of());
    }

    private static String makeKdbTreeJson()
    {
        ImmutableList.Builder<Rectangle> rectangles = ImmutableList.builder();
        for (double x = 0; x < 10; x += 1) {
            for (double y = 0; y < 5; y += 1) {
                rectangles.add(new Rectangle(x, y, x + 1, y + 2));
            }
        }
        return KdbTreeUtils.toJson(buildKdbTree(10, new Rectangle(0, 0, 9, 4), rectangles.build()));
    }

    private void assertSpatialPartitions(String kdbTreeJson, String wkt, List<Integer> expectedPartitions)
    {
        assertFunction(format("spatial_partitions(cast('%s' as KdbTree), ST_GeometryFromText('%s'))", kdbTreeJson, wkt), new ArrayType(INTEGER), expectedPartitions);
    }

    private void assertSpatialPartitions(String kdbTreeJson, String wkt, double distance, List<Integer> expectedPartitions)
    {
        assertFunction(format("spatial_partitions(cast('%s' as KdbTree), ST_GeometryFromText('%s'), %s)", kdbTreeJson, wkt, distance), new ArrayType(INTEGER), expectedPartitions);
    }

    @Test
====
package io.prestosql.plugin.mongodb;

import com.google.common.collect.ImmutableMap;
import io.prestosql.spi.connector.Connector;
import io.prestosql.spi.connector.ConnectorFactory;
import io.prestosql.spi.type.Type;
import io.prestosql.testing.TestingConnectorContext;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

import static com.google.common.collect.Iterables.getOnlyElement;
import static io.prestosql.plugin.mongodb.ObjectIdType.OBJECT_ID;
import static org.testng.Assert.assertEquals;

public class TestMongoPlugin
{
    private MongoServer server;
    private String seed;

    @BeforeClass
    public void start()
    {
        server = new MongoServer();
        seed = server.getAddress().toString();
    }

    @Test
    public void testCreateConnector()
    {
        MongoPlugin plugin = new MongoPlugin();

        ConnectorFactory factory = getOnlyElement(plugin.getConnectorFactories());
        Connector connector = factory.create("test", ImmutableMap.of("mongodb.seeds", seed), new TestingConnectorContext());

        Type type = getOnlyElement(plugin.getTypes());
        assertEquals(type, OBJECT_ID);

        connector.shutdown();
    }

    @AfterClass(alwaysRun = true)
    public void destroy()
    {
        server.close();
    }
}
presto-main/src/main/java/io/prestosql/metadata/FunctionExtractor.java:32:    public static List<? extends SqlFunction> extractFunctions(Collection<Class<?>> classes)
presto-main/src/main/java/io/prestosql/metadata/FunctionExtractor.java:35:                .map(FunctionExtractor::extractFunctions)
presto-main/src/main/java/io/prestosql/metadata/FunctionExtractor.java:40:    public static List<? extends SqlFunction> extractFunctions(Class<?> clazz)
presto-main/src/main/java/io/prestosql/server/PluginManager.java:57:import static io.prestosql.metadata.FunctionExtractor.extractFunctions;
./presto-spi/src/main/java/io/prestosql/spi/Plugin.java:53:    default Set<Class<?>> getFunctions()
./presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/MongoPlugin.java:36:    public Set<Class<?>> getFunctions()
./presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoPlugin.java:41:    public Set<Class<?>> getFunctions()
./presto-tests/src/test/java/io/prestosql/execution/DeprecatedFunctionsPlugin.java:29:    public Set<Class<?>> getFunctions()
./presto-ml/src/main/java/io/prestosql/plugin/ml/MLPlugin.java:45:    public Set<Class<?>> getFunctions()
./presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataFunctionsPlugin.java:25:    public Set<Class<?>> getFunctions()

    private static SignatureBuilder functionSignature(List<String> arguments, String returnType, List<TypeVariableConstraint> typeVariableConstraints)
    {
        ImmutableSet<String> literalParameters = ImmutableSet.of("p", "s", "p1", "s1", "p2", "s2", "p3", "s3");
        List<TypeSignature> argumentSignatures = arguments.stream()
                .map((signature) -> parseTypeSignature(signature, literalParameters))
                .collect(toImmutableList());
        return new SignatureBuilder()
                .returnType(parseTypeSignature(returnType, literalParameters))
                .argumentTypes(argumentSignatures)
                .typeVariableConstraints(typeVariableConstraints)
                .kind(SCALAR);
    }

    private static ResolveFunctionAssertion assertThatResolveFunction()
    {
        return new ResolveFunctionAssertion();
    }

    private static class ResolveFunctionAssertion
    {
        private static final String TEST_FUNCTION_NAME = "TEST_FUNCTION_NAME";

        private List<SignatureBuilder> functionSignatures = ImmutableList.of();
        private List<TypeSignature> parameterTypes = ImmutableList.of();


~~~

#### 16. bash

~~~
cd /testbed; for m in $(grep -rl "getFunctions()" --include=*Plugin.java . | grep -v test | cut -d/ -f2 | sort -u); do echo "$m $(grep -rhoE '@Description\(' --include=*.java $m/src/main | wc -l)"; done; grep -n "Description(" -r presto-docs/src/main/sphinx | head -20; sed -n 235,262p presto-main/src/main/java/io/prestosql/operator/aggregation/../../metadata/PolymorphicScalarFunctionBuilder.java; for f in ReduceAggregationFunction MapAggregationFunction ChecksumAggregationFunction CountColumn DecimalSumAggregation DecimalAverageAggregation RealAverageAggregation MapUnionAggregation MergeQuantileDigestFunction QuantileDigestAggregationFunction histogram/Histogram multimapagg/MultimapAggregationFunction minmaxby/MinByNAggregationFunction MinNAggregationFunction; do grep -HnE '^\s*"[A-Za-z][^"]* [^"]*"|super\(' presto-main/src/main/java/io/prestosql/operator/aggregation/$f.java; done; for f in ElementToArrayConcatFunction ArrayToElementConcatFunction ConcatFunction ArrayConstructor TryCastFunction MapElementAtFunction ArrayFlattenFunction ArrayReduceFunction ZipFunction; do grep -HnE '^\s*"[A-Za-z][^"]* [^"]*"|FUNCTION_NAME,' presto-main/src/main/java/io/prestosql/operator/scalar/$f.java; grep -n -A3 "SCALAR\b" presto-main/src/main/java/io/prestosql/operator/scalar/$f.java | tail -3; done
~~~

**Result 16**

~~~
exit code 0, 0.9s
presto-geospatial 86
presto-ml 0
presto-mongodb 2
presto-spi 0
presto-teradata-functions 7
presto-docs/src/main/sphinx/develop/functions.rst:50:        @Description("Returns TRUE if the argument is NULL")
presto-docs/src/main/sphinx/develop/functions.rst:87:    @Description("Returns TRUE if the argument is NULL")
presto-docs/src/main/sphinx/develop/functions.rst:127:    @Description("Returns TRUE if arguments are equal or both NULL")
presto-docs/src/main/sphinx/develop/functions.rst:160:        @Description("converts the string to alternating case")
presto-docs/src/main/sphinx/develop/functions.rst:300:        @Description("(DEPRECATED) Use good_function() instead")
            int argumentSize = signature.getArgumentTypes().size();
            checkState(types.size() == argumentSize, "not matching number of arguments from signature: %s (should have %s)",
                    types.size(), argumentSize);
            checkState(types.size() == argumentProperties.size(), "not matching number of arguments from argument properties: %s (should have %s)",
                    types.size(), argumentProperties.size());
            Iterator<ArgumentProperty> argumentPropertyIterator = argumentProperties.iterator();
            Iterator<Optional<Class<?>>> typesIterator = types.iterator();
            while (argumentPropertyIterator.hasNext() && typesIterator.hasNext()) {
                Optional<Class<?>> classOptional = typesIterator.next();
                ArgumentProperty argumentProperty = argumentPropertyIterator.next();
                checkState((argumentProperty.getNullConvention() == BLOCK_AND_POSITION) == classOptional.isPresent(),
                        "Explicit type is not set when null convention is BLOCK_AND_POSITION");
            }
            methodAndNativeContainerTypesList.add(methodAndNativeContainerTypes);
            return this;
        }

        public MethodsGroup build()
        {
            return new MethodsGroup(methodAndNativeContainerTypesList.build(), extraParametersFunction);
        }
    }

    public static class ChoiceBuilder
    {
        private final Class<?> clazz;
        private final Signature signature;
        private boolean nullableResult;
presto-main/src/main/java/io/prestosql/operator/aggregation/ReduceAggregationFunction.java:70:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/ReduceAggregationFunction.java:91:                        "Reduce input elements into a single value",
presto-main/src/main/java/io/prestosql/operator/aggregation/MapAggregationFunction.java:64:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/MapAggregationFunction.java:79:                        "Aggregates all the rows (key/value pairs) into a single map",
presto-main/src/main/java/io/prestosql/operator/aggregation/ChecksumAggregationFunction.java:63:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/ChecksumAggregationFunction.java:76:                        "Checksum of the given values",
presto-main/src/main/java/io/prestosql/operator/aggregation/CountColumn.java:61:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/CountColumn.java:74:                        "Counts the non-null values",
presto-main/src/main/java/io/prestosql/operator/aggregation/DecimalSumAggregation.java:73:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/DecimalSumAggregation.java:83:                        "Calculates the sum over the input values",
presto-main/src/main/java/io/prestosql/operator/aggregation/DecimalAverageAggregation.java:81:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/DecimalAverageAggregation.java:91:                        "Calculates the average value",
presto-main/src/main/java/io/prestosql/operator/aggregation/RealAverageAggregation.java:62:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/RealAverageAggregation.java:75:                        "Returns the average value of the argument",
presto-main/src/main/java/io/prestosql/operator/aggregation/MapUnionAggregation.java:62:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/MapUnionAggregation.java:75:                        "Aggregate all the maps into a single map",
presto-main/src/main/java/io/prestosql/operator/aggregation/MergeQuantileDigestFunction.java:69:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/MergeQuantileDigestFunction.java:82:                        "Merges the input quantile digests into a single quantile digest",
presto-main/src/main/java/io/prestosql/operator/aggregation/MergeQuantileDigestFunction.java:152:                    "Cannot merge qdigests with different accuracies (%s vs. %s)", state.getQuantileDigest().getMaxError(), input.getMaxError());
presto-main/src/main/java/io/prestosql/operator/aggregation/MergeQuantileDigestFunction.java:154:                    "Cannot merge qdigests with different alpha values (%s vs. %s)", state.getQuantileDigest().getAlpha(), input.getAlpha());
presto-main/src/main/java/io/prestosql/operator/aggregation/QuantileDigestAggregationFunction.java:79:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/QuantileDigestAggregationFunction.java:92:                        "Returns a qdigest from the set of reals, bigints or doubles",
presto-main/src/main/java/io/prestosql/operator/aggregation/histogram/Histogram.java:66:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/histogram/Histogram.java:79:                        "Count the number of times each value occurs",
presto-main/src/main/java/io/prestosql/operator/aggregation/multimapagg/MultimapAggregationFunction.java:70:        super(
presto-main/src/main/java/io/prestosql/operator/aggregation/multimapagg/MultimapAggregationFunction.java:85:                        "Aggregates all the rows (key/value pairs) into a single multimap",
presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/MinByNAggregationFunction.java:25:        super(NAME,
presto-main/src/main/java/io/prestosql/operator/aggregation/minmaxby/MinByNAggregationFunction.java:27:                "Returns the values of the first argument associated with the minimum values of the second argument");
presto-main/src/main/java/io/prestosql/operator/aggregation/MinNAggregationFunction.java:25:        super(NAME,
presto-main/src/main/java/io/prestosql/operator/aggregation/MinNAggregationFunction.java:27:                "Returns the minimum values of the argument");
presto-main/src/main/java/io/prestosql/operator/scalar/ElementToArrayConcatFunction.java:53:                        FUNCTION_NAME,
presto-main/src/main/java/io/prestosql/operator/scalar/ElementToArrayConcatFunction.java:65:                "Concatenates an element to an array",
67-    }
68-
69-    @Override
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayToElementConcatFunction.java:53:                        FUNCTION_NAME,
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayToElementConcatFunction.java:65:                "Concatenates an array to an element",
67-    }
68-
69-    @Override
91-    }
92-
93-    @Override
94-    }
95-
96-    @Override
61-    }
62-
63-    @Override
presto-main/src/main/java/io/prestosql/operator/scalar/MapElementAtFunction.java:69:                "Get value for the given key, or null if it does not exist",
71-    }
72-
73-    @Override
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFlattenFunction.java:45:    private static final MethodHandle METHOD_HANDLE = methodHandle(ArrayFlattenFunction.class, FUNCTION_NAME, Type.class, Type.class, Block.class);
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFlattenFunction.java:51:                        FUNCTION_NAME,
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFlattenFunction.java:61:                "Flattens the given array",
63-    }
64-
65-    @Override
presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReduceFunction.java:72:                "Reduce elements of the array into a single value",
74-    }
75-
76-    @Override
presto-main/src/main/java/io/prestosql/operator/scalar/ZipFunction.java:88:                "Merges the given arrays, element-wise, into a single array of rows.",
90-        this.typeParameters = typeParameters;
91-    }
92-

~~~

#### 17. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java",
 "old": "    @Test\n    public void testResolveFunctionByExactMatch()",
 "new": "    @Test\n    public void testDescriptionFormat()\n    {\n        List<FunctionMetadata> functions = createTestMetadataManager().listFunctions();\n\n        assertEquals(getDescriptions(functions, \"word_stem\"), ImmutableSet.of(\n                \"Returns the stem of a word in the English language\",\n                \"Returns the stem of a word in the given language\"));\n        assertEquals(getDescriptions(functions, \"zip\"), ImmutableSet.of(\"Merges the given arrays, element-wise, into a single array of rows\"));\n\n        // descriptions start with an uppercase letter and do not end with a period or whitespace\n        List<String> invalidDescriptions = functions.stream()\n                .filter(function -> !function.getDescription().isEmpty())\n                .filter(function -> !function.getDescription().matches(\"(?s)[^a-z\\\\s].*[^.\\\\s]\"))\n                .map(function -> function.getSignature().getName() + \": \" + function.getDescription())\n                .distinct()\n                .collect(toImmutableList());\n        assertEquals(invalidDescriptions, ImmutableList.of());\n    }\n\n    private static Set<String> getDescriptions(List<FunctionMetadata> functions, String name)\n    {\n        return functions.stream()\n                .filter(function -> function.getSignature().getName().equals(name))\n                .map(FunctionMetadata::getDescription)\n                .collect(toImmutableSet());\n    }\n\n    @Test\n    public void testResolveFunctionByExactMatch()"
}
~~~

**Result 17**

~~~
Edited presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java",
 "old": "    @Test\n    public void testIndex()",
 "new": "    @Test\n    public void testDescriptionFormat()\n    {\n        functionAssertions.getMetadata().listFunctions().stream()\n                .filter(function -> !function.getDescription().isEmpty())\n                .forEach(function -> assertTrue(\n                        function.getDescription().matches(\"(?s)[^a-z\\\\s].*[^.\\\\s]\"),\n                        function.getSignature().getName() + \": \" + function.getDescription()));\n    }\n\n    @Test\n    public void testIndex()"
}
~~~

**Result 18**

~~~
Edited presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java",
 "old": "import static io.prestosql.spi.type.VarcharType.createVarcharType;\n",
 "new": "import static io.prestosql.spi.type.VarcharType.createVarcharType;\nimport static org.testng.Assert.assertTrue;\n"
}
~~~

**Result 19**

~~~
Edited presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java",
 "old": "    @Test\n    public void testSpatialPartitions()",
 "new": "    @Test\n    public void testDescriptionFormat()\n    {\n        functionAssertions.getMetadata().listFunctions().stream()\n                .filter(function -> !function.getDescription().isEmpty())\n                .forEach(function -> assertTrue(\n                        function.getDescription().matches(\"(?s)[^a-z\\\\s].*[^.\\\\s]\"),\n                        function.getSignature().getName() + \": \" + function.getDescription()));\n    }\n\n    @Test\n    public void testSpatialPartitions()"
}
~~~

**Result 20**

~~~
Edited presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java",
 "old": "import static org.testng.Assert.assertEquals;\n",
 "new": "import static org.testng.Assert.assertEquals;\nimport static org.testng.Assert.assertTrue;\n"
}
~~~

**Result 21**

~~~
Edited presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java",
 "old": "'splits a string by",
 "new": "'Splits a string by"
}
~~~

**Result 22**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java",
 "old": "'creates a m",
 "new": "'Creates a m",
 "replace_all": true
}
~~~

**Result 23**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java (4 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java",
 "old": "VARCHAR(131)",
 "new": "VARCHAR(130)",
 "replace_all": true
}
~~~

**Result 24**

~~~
Edited presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; (time mvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest='TestFunctionRegistry,TestShowQueries' -Dair.check.skip-all=true) 2>&1 | tail -60 | cut -c1-3000",
 "timeout_s": 1800
}
~~~

**Result 25**

~~~
exit code 0, 55.1s
	at org.testng.internal.Invoker.invokeTestMethods(Invoker.java:1177)
	at org.testng.internal.TestMethodWorker.invokeTestMethods(TestMethodWorker.java:129)
	at org.testng.internal.TestMethodWorker.run(TestMethodWorker.java:112)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:628)
	at java.base/java.lang.Thread.run(Thread.java:829)

[ERROR] testShowFunctionsLikeWithEscape(io.prestosql.sql.query.TestShowQueries)  Time elapsed: 0.39 s  <<< FAILURE!
java.lang.AssertionError:
Types mismatch for query:
 SHOW FUNCTIONS LIKE 'split$_to$_%' ESCAPE '$'
:: Lists differ at element [5]: varchar(130) != varchar(131) expected [varchar(130)] but found [varchar(131)]
	at org.testng.Assert.fail(Assert.java:94)
	at org.testng.Assert.failNotEquals(Assert.java:513)
	at org.testng.Assert.assertEqualsImpl(Assert.java:135)
	at org.testng.Assert.assertEquals(Assert.java:568)
	at io.prestosql.sql.query.QueryAssertions.assertQuery(QueryAssertions.java:111)
	at io.prestosql.sql.query.QueryAssertions.assertQuery(QueryAssertions.java:85)
	at io.prestosql.sql.query.TestShowQueries.testShowFunctionsLikeWithEscape(TestShowQueries.java:61)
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

[ERROR] Failures:
[ERROR]   TestFunctionRegistry.testDescriptionFormat:129 Sets differ: expected [Returns the stem of a word in the English language, Returns the stem of a word in the given language] but got [returns the stem of a word in the given language, returns the stem of a word in the English language]
[ERROR]   TestShowQueries.testShowFunctionLike:49 Types mismatch for query:
 SHOW FUNCTIONS LIKE 'split%'
:: Lists differ at element [5]: varchar(130) != varchar(131) expected [varchar(130)] but found [varchar(131)]
[ERROR]   TestShowQueries.testShowFunctionsLikeWithEscape:61 Types mismatch for query:
 SHOW FUNCTIONS LIKE 'split$_to$_%' ESCAPE '$'
:: Lists differ at element [5]: varchar(130) != varchar(131) expected [varchar(130)] but found [varchar(131)]
[ERROR] Tests run: 20, Failures: 3, Errors: 0, Skipped: 0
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

real	0m54.998s
user	1m54.350s
sys	0m11.123s

~~~

**Assistant**

~~~
The tests fail for the issue's reason. Now the source: first letters per file.
~~~

#### 26. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFilterFunction.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R"
}
~~~

**Result 26**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFilterFunction.java (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/BitwiseFunctions.java",
 "old": "@Description(\"b",
 "new": "@Description(\"B",
 "replace_all": true
}
~~~

**Result 27**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/BitwiseFunctions.java (4 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/BitwiseFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 28**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/BitwiseFunctions.java (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DataSizeFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 29**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DataSizeFunctions.java (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"a",
 "new": "@Description(\"A",
 "replace_all": true
}
~~~

**Result 30**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (5 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C",
 "replace_all": true
}
~~~

**Result 31**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (7 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"d",
 "new": "@Description(\"D",
 "replace_all": true
}
~~~

**Result 32**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (15 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"f",
 "new": "@Description(\"F",
 "replace_all": true
}
~~~

**Result 33**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (2 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"h",
 "new": "@Description(\"H",
 "replace_all": true
}
~~~

**Result 34**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (5 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"l",
 "new": "@Description(\"L",
 "replace_all": true
}
~~~

**Result 35**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (3 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"m",
 "new": "@Description(\"M",
 "replace_all": true
}
~~~

**Result 36**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (14 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"p",
 "new": "@Description(\"P",
 "replace_all": true
}
~~~

**Result 37**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"q",
 "new": "@Description(\"Q",
 "replace_all": true
}
~~~

**Result 38**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (3 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"s",
 "new": "@Description(\"S",
 "replace_all": true
}
~~~

**Result 39**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (5 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"t",
 "new": "@Description(\"T",
 "replace_all": true
}
~~~

**Result 40**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (7 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"w",
 "new": "@Description(\"W",
 "replace_all": true
}
~~~

**Result 41**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (3 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java",
 "old": "@Description(\"y",
 "new": "@Description(\"Y",
 "replace_all": true
}
~~~

**Result 42**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java (7 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/HyperLogLogFunctions.java",
 "old": "@Description(\"a",
 "new": "@Description(\"A"
}
~~~

**Result 43**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/HyperLogLogFunctions.java (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/HyperLogLogFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 44**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/HyperLogLogFunctions.java (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java",
 "old": "@Description(\"g",
 "new": "@Description(\"G"
}
~~~

**Result 45**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R",
 "replace_all": true
}
~~~

**Result 46**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java (9 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java",
 "old": "@Description(\"s",
 "new": "@Description(\"S",
 "replace_all": true
}
~~~

**Result 47**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java (2 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpReplaceLambdaFunction.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R"
}
~~~

**Result 48**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpReplaceLambdaFunction.java (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MapEntriesFunction.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 49**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MapEntriesFunction.java (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MapFromEntriesFunction.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 50**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MapFromEntriesFunction.java (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"a",
 "new": "@Description(\"A",
 "replace_all": true
}
~~~

**Result 51**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (16 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C",
 "replace_all": true
}
~~~

**Result 52**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (8 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"h",
 "new": "@Description(\"H",
 "replace_all": true
}
~~~

**Result 53**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (2 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"i",
 "new": "@Description(\"I",
 "replace_all": true
}
~~~

**Result 54**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (2 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"l",
 "new": "@Description(\"L",
 "replace_all": true
}
~~~

**Result 55**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (3 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"n",
 "new": "@Description(\"N",
 "replace_all": true
}
~~~

**Result 56**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (2 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R",
 "replace_all": true
}
~~~

**Result 57**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (38 replacement(s)).
~~~

#### 58. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"s",
 "new": "@Description(\"S",
 "replace_all": true
}
~~~

**Result 58**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (8 replacement(s)).
~~~

#### 59. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"t",
 "new": "@Description(\"T",
 "replace_all": true
}
~~~

**Result 59**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (5 replacement(s)).
~~~

#### 60. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java",
 "old": "@Description(\"v",
 "new": "@Description(\"V"
}
~~~

**Result 60**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java (1 replacement(s)).
~~~

#### 61. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MultimapFromEntriesFunction.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 61**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MultimapFromEntriesFunction.java (1 replacement(s)).
~~~

#### 62. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java",
 "old": "@Description(\"g",
 "new": "@Description(\"G"
}
~~~

**Result 62**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java (1 replacement(s)).
~~~

#### 63. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R",
 "replace_all": true
}
~~~

**Result 63**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java (9 replacement(s)).
~~~

#### 64. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java",
 "old": "@Description(\"s",
 "new": "@Description(\"S",
 "replace_all": true
}
~~~

**Result 64**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java (2 replacement(s)).
~~~

#### 65. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpReplaceLambdaFunction.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R"
}
~~~

**Result 65**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpReplaceLambdaFunction.java (1 replacement(s)).
~~~

#### 66. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/SessionFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 66**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/SessionFunctions.java (1 replacement(s)).
~~~

#### 67. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/SessionFunctions.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R"
}
~~~

**Result 67**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/SessionFunctions.java (1 replacement(s)).
~~~

#### 68. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMapFunction.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 68**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMapFunction.java (1 replacement(s)).
~~~

#### 69. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMultimapFunction.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C"
}
~~~

**Result 69**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMultimapFunction.java (1 replacement(s)).
~~~

#### 70. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C",
 "replace_all": true
}
~~~

**Result 70**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (10 replacement(s)).
~~~

#### 71. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"d",
 "new": "@Description(\"D",
 "replace_all": true
}
~~~

**Result 71**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (3 replacement(s)).
~~~

#### 72. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"e",
 "new": "@Description(\"E"
}
~~~

**Result 72**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (1 replacement(s)).
~~~

#### 73. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"g",
 "new": "@Description(\"G",
 "replace_all": true
}
~~~

**Result 73**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (2 replacement(s)).
~~~

#### 74. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"p",
 "new": "@Description(\"P",
 "replace_all": true
}
~~~

**Result 74**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (2 replacement(s)).
~~~

#### 75. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R",
 "replace_all": true
}
~~~

**Result 75**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (17 replacement(s)).
~~~

#### 76. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"s",
 "new": "@Description(\"S",
 "replace_all": true
}
~~~

**Result 76**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (5 replacement(s)).
~~~

#### 77. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java",
 "old": "@Description(\"t",
 "new": "@Description(\"T"
}
~~~

**Result 77**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java (1 replacement(s)).
~~~

#### 78. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/TryFunction.java",
 "old": "@Description(\"i",
 "new": "@Description(\"I"
}
~~~

**Result 78**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/TryFunction.java (1 replacement(s)).
~~~

#### 79. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/TypeOfFunction.java",
 "old": "@Description(\"t",
 "new": "@Description(\"T"
}
~~~

**Result 79**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/TypeOfFunction.java (1 replacement(s)).
~~~

#### 80. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/UrlFunctions.java",
 "old": "@Description(\"e",
 "new": "@Description(\"E",
 "replace_all": true
}
~~~

**Result 80**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/UrlFunctions.java (8 replacement(s)).
~~~

#### 81. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/UrlFunctions.java",
 "old": "@Description(\"u",
 "new": "@Description(\"U"
}
~~~

**Result 81**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/UrlFunctions.java (1 replacement(s)).
~~~

#### 82. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java",
 "old": "@Description(\"c",
 "new": "@Description(\"C",
 "replace_all": true
}
~~~

**Result 82**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java (8 replacement(s)).
~~~

#### 83. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java",
 "old": "@Description(\"d",
 "new": "@Description(\"D",
 "replace_all": true
}
~~~

**Result 83**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java (10 replacement(s)).
~~~

#### 84. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java",
 "old": "@Description(\"e",
 "new": "@Description(\"E",
 "replace_all": true
}
~~~

**Result 84**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java (7 replacement(s)).
~~~

#### 85. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java",
 "old": "@Description(\"l",
 "new": "@Description(\"L"
}
~~~

**Result 85**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java (1 replacement(s)).
~~~

#### 86. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java",
 "old": "@Description(\"p",
 "new": "@Description(\"P",
 "replace_all": true
}
~~~

**Result 86**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java (2 replacement(s)).
~~~

#### 87. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java",
 "old": "@Description(\"s",
 "new": "@Description(\"S",
 "replace_all": true
}
~~~

**Result 87**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java (2 replacement(s)).
~~~

#### 88. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/WilsonInterval.java",
 "old": "@Description(\"b",
 "new": "@Description(\"B",
 "replace_all": true
}
~~~

**Result 88**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/WilsonInterval.java (2 replacement(s)).
~~~

#### 89. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/WordStemFunction.java",
 "old": "@Description(\"r",
 "new": "@Description(\"R",
 "replace_all": true
}
~~~

**Result 89**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/WordStemFunction.java (2 replacement(s)).
~~~

#### 90. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/type/UuidOperators.java",
 "old": "@Description(\"g",
 "new": "@Description(\"G"
}
~~~

**Result 90**

~~~
Edited presto-main/src/main/java/io/prestosql/type/UuidOperators.java (1 replacement(s)).
~~~

#### 91. edit

~~~
{
 "path": "presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java",
 "old": "@Description(\"mongodb ",
 "new": "@Description(\"MongoDB ",
 "replace_all": true
}
~~~

**Result 91**

~~~
Edited presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java (2 replacement(s)).
~~~

#### 92. edit

~~~
{
 "path": "presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java",
 "old": "@Description(\"s",
 "new": "@Description(\"S",
 "replace_all": true
}
~~~

**Result 92**

~~~
Edited presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java (2 replacement(s)).
~~~

#### 93. edit

~~~
{
 "path": "presto-docs/src/main/sphinx/develop/functions.rst",
 "old": "@Description(\"converts",
 "new": "@Description(\"Converts"
}
~~~

**Result 93**

~~~
Edited presto-docs/src/main/sphinx/develop/functions.rst (1 replacement(s)).
~~~

**Assistant**

~~~
Next, the trailing periods and spaces, plus the descriptions set in code.
~~~

#### 94. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortComparatorFunction.java",
 "old": "comparator.\")",
 "new": "comparator\")"
}
~~~

**Result 94**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortComparatorFunction.java (1 replacement(s)).
~~~

#### 95. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java",
 "old": "qdigest is qn.\")",
 "new": "qdigest is qn\")",
 "replace_all": true
}
~~~

**Result 95**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java (6 replacement(s)).
~~~

#### 96. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java",
 "old": "matched substring.\")",
 "new": "matched substring\")"
}
~~~

**Result 96**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java (1 replacement(s)).
~~~

#### 97. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ArrayExceptFunction.java",
 "old": "without duplicates.\")",
 "new": "without duplicates\")"
}
~~~

**Result 97**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ArrayExceptFunction.java (1 replacement(s)).
~~~

#### 98. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortFunction.java",
 "old": "its elements.\")",
 "new": "its elements\")"
}
~~~

**Result 98**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortFunction.java (1 replacement(s)).
~~~

#### 99. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ArrayShuffleFunction.java",
 "old": "given array.\")",
 "new": "given array\")"
}
~~~

**Result 99**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ArrayShuffleFunction.java (1 replacement(s)).
~~~

#### 100. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReverseFunction.java",
 "old": "given array.\")",
 "new": "given array\")"
}
~~~

**Result 100**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReverseFunction.java (1 replacement(s)).
~~~

#### 101. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/GeometryUnionAgg.java",
 "old": "input geometries.\")",
 "new": "input geometries\")"
}
~~~

**Result 101**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/GeometryUnionAgg.java (1 replacement(s)).
~~~

#### 102. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/ConvexHullAggregation.java",
 "old": "in the set.\")",
 "new": "in the set\")"
}
~~~

**Result 102**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/ConvexHullAggregation.java (1 replacement(s)).
~~~

#### 103. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java",
 "old": "specified point.\")",
 "new": "specified point\")"
}
~~~

**Result 103**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java (1 replacement(s)).
~~~

#### 104. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "to a Geometry object.\")",
 "new": "to a Geometry object\")"
}
~~~

**Result 104**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (1 replacement(s)).
~~~

#### 105. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "if the input is valid.\")",
 "new": "if the input is valid\")"
}
~~~

**Result 105**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (1 replacement(s)).
~~~

#### 106. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "2d line length.\")",
 "new": "2d line length\")"
}
~~~

**Result 106**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (1 replacement(s)).
~~~

#### 107. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "at the fraction given.\")",
 "new": "at the fraction given\")"
}
~~~

**Result 107**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (1 replacement(s)).
~~~

#### 108. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "along a LineString.\")",
 "new": "along a LineString\")"
}
~~~

**Result 108**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (1 replacement(s)).
~~~

#### 109. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "input geometries.\")",
 "new": "input geometries\")",
 "replace_all": true
}
~~~

**Result 109**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (2 replacement(s)).
~~~

#### 110. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "(indices started with 1) \")",
 "new": "(indices started with 1)\")"
}
~~~

**Result 110**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (1 replacement(s)).
~~~

#### 111. edit

~~~
{
 "path": "presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java",
 "old": "SphericalGeography points.\")",
 "new": "SphericalGeography points\")"
}
~~~

**Result 111**

~~~
Edited presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java (1 replacement(s)).
~~~

#### 112. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ZipFunction.java",
 "old": "array of rows.\",",
 "new": "array of rows\","
}
~~~

**Result 112**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ZipFunction.java (1 replacement(s)).
~~~

#### 113. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/aggregation/ArbitraryAggregationFunction.java",
 "old": "\"return an arbitrary",
 "new": "\"Return an arbitrary"
}
~~~

**Result 113**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/aggregation/ArbitraryAggregationFunction.java (1 replacement(s)).
~~~

#### 114. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/aggregation/arrayagg/ArrayAggregationFunction.java",
 "old": "\"return an array",
 "new": "\"Return an array"
}
~~~

**Result 114**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/aggregation/arrayagg/ArrayAggregationFunction.java (1 replacement(s)).
~~~

#### 115. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MapZipWithFunction.java",
 "old": "\"merge two",
 "new": "\"Merge two"
}
~~~

**Result 115**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MapZipWithFunction.java (1 replacement(s)).
~~~

#### 116. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformKeysFunction.java",
 "old": "\"apply lambda",
 "new": "\"Apply lambda"
}
~~~

**Result 116**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformKeysFunction.java (1 replacement(s)).
~~~

#### 117. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformValuesFunction.java",
 "old": "\"apply lambda",
 "new": "\"Apply lambda"
}
~~~

**Result 117**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformValuesFunction.java (1 replacement(s)).
~~~

#### 118. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ArrayTransformFunction.java",
 "old": "\"apply lambda",
 "new": "\"Apply lambda"
}
~~~

**Result 118**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ArrayTransformFunction.java (1 replacement(s)).
~~~

#### 119. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ApplyFunction.java",
 "old": "\"lambda apply",
 "new": "\"Lambda apply"
}
~~~

**Result 119**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ApplyFunction.java (1 replacement(s)).
~~~

#### 120. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/InvokeFunction.java",
 "old": "\"lambda invoke",
 "new": "\"Lambda invoke"
}
~~~

**Result 120**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/InvokeFunction.java (1 replacement(s)).
~~~

#### 121. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/MapFilterFunction.java",
 "old": "\"return map",
 "new": "\"Return map"
}
~~~

**Result 121**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/MapFilterFunction.java (1 replacement(s)).
~~~

#### 122. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java",
 "old": "\"formats the",
 "new": "\"Formats the"
}
~~~

**Result 122**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java (1 replacement(s)).
~~~

#### 123. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ZipWithFunction.java",
 "old": "\"merge two",
 "new": "\"Merge two"
}
~~~

**Result 123**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ZipWithFunction.java (1 replacement(s)).
~~~

#### 124. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/Least.java",
 "old": "\"get the",
 "new": "\"Get the"
}
~~~

**Result 124**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/Least.java (1 replacement(s)).
~~~

#### 125. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/Greatest.java",
 "old": "\"get the",
 "new": "\"Get the"
}
~~~

**Result 125**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/Greatest.java (1 replacement(s)).
~~~

#### 126. edit

~~~
{
 "path": "presto-testing/src/main/java/io/prestosql/testing/StatefulSleepingSum.java",
 "old": "\"testing not",
 "new": "\"Testing not"
}
~~~

**Result 126**

~~~
Edited presto-testing/src/main/java/io/prestosql/testing/StatefulSleepingSum.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 127. bash

~~~
{
 "command": "cd /testbed; git status --short; git diff --stat | tail -1; grep -rnE '@Description\\(\"([a-z]|.*[. ]\"\\))' --include=*.java --include=*.rst . | grep -v /src/test/\n(time mvn -o -q -pl presto-main,presto-teradata-functions,presto-geospatial,presto-mongodb -am test -DfailIfNoTests=false -Dtest='TestFunctionRegistry,TestShowQueries,TestTeradataFunctions,TestGeoFunctions,TestAnnotationEngine*,TestZip*,TestStringFunctions,TestMathFunctions' -Dair.check.skip-all=true) 2>&1 | tail -40 | cut -c1-2500",
 "timeout_s": 2400
}
~~~

**Result 127**

~~~
exit code 0, 136.2s
 M presto-docs/src/main/sphinx/develop/functions.rst
 M presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java
 M presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoFunctions.java
 M presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/ConvexHullAggregation.java
 M presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/aggregation/GeometryUnionAgg.java
 M presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/aggregation/ArbitraryAggregationFunction.java
 M presto-main/src/main/java/io/prestosql/operator/aggregation/arrayagg/ArrayAggregationFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ApplyFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ArrayExceptFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ArrayFilterFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ArrayReverseFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ArrayShuffleFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortComparatorFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ArraySortFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ArrayTransformFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/BitwiseFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/DataSizeFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/DateTimeFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/FormatFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/Greatest.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/HyperLogLogFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/InvokeFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/JoniRegexpReplaceLambdaFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/Least.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MapEntriesFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MapFilterFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MapFromEntriesFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformKeysFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MapTransformValuesFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MapZipWithFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MathFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/MultimapFromEntriesFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/QuantileDigestFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/Re2JRegexpReplaceLambdaFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/SessionFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMapFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/SplitToMultimapFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/StringFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/TryFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/TypeOfFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/UrlFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/VarbinaryFunctions.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/WilsonInterval.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/WordStemFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ZipFunction.java
 M presto-main/src/main/java/io/prestosql/operator/scalar/ZipWithFunction.java
 M presto-main/src/main/java/io/prestosql/type/UuidOperators.java
 M presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java
 M presto-main/src/test/java/io/prestosql/sql/query/TestShowQueries.java
 M presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java
 M presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java
 M presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/TestTeradataFunctions.java
 M presto-testing/src/main/java/io/prestosql/testing/StatefulSleepingSum.java
 56 files changed, 390 insertions(+), 340 deletions(-)
	at org.testng.Assert.assertEquals(Assert.java:116)
	at org.testng.Assert.assertEquals(Assert.java:389)
	at org.testng.Assert.assertEquals(Assert.java:556)
	at org.testng.Assert.assertEquals(Assert.java:533)
	at io.prestosql.metadata.TestFunctionRegistry.testDescriptionFormat(TestFunctionRegistry.java:141)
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

[ERROR] Failures:
[ERROR]   TestFunctionRegistry.testDescriptionFormat:141 lists don't have the same size expected [0] but found [3]
[ERROR] Tests run: 144, Failures: 1, Errors: 0, Skipped: 0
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

real	2m15.396s
user	4m53.328s
sys	0m29.542s

~~~

**Assistant**

~~~
The grep missed three that the registry test caught.
~~~

#### 128. edit

~~~
{
 "path": "presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java",
 "old": "        assertEquals(invalidDescriptions, ImmutableList.of());",
 "new": "        assertTrue(invalidDescriptions.isEmpty(), \"Invalid descriptions: \" + invalidDescriptions);"
}
~~~

**Result 128**

~~~
Edited presto-main/src/test/java/io/prestosql/metadata/TestFunctionRegistry.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 129. bash

~~~
{
 "command": "cd /testbed; grep -rn '\"concatenates\\|, \"[a-z][a-z]* [^\"]*\")[,;)]*$' --include=*.java presto-main/src/main/java/io/prestosql/operator/{scalar,aggregation,window} | grep -vE 'requireNonNull|check[A-Z]|Exception|verify' ; sed -n 60,100p presto-main/src/main/java/io/prestosql/operator/scalar/ConcatFunction.java\nmvn -o -q -pl presto-main -am test -DfailIfNoTests=false -Dtest=TestFunctionRegistry -Dair.check.skip-all=true 2>&1 | grep \"Invalid desc\" | head -2",
 "timeout_s": 1200
}
~~~

**Result 129**

~~~
exit code 0, 77.0s
presto-main/src/main/java/io/prestosql/operator/scalar/ConcatFunction.java:71:    public static final ConcatFunction VARCHAR_CONCAT = new ConcatFunction(createUnboundedVarcharType().getTypeSignature(), "concatenates given strings");
presto-main/src/main/java/io/prestosql/operator/scalar/ConcatFunction.java:73:    public static final ConcatFunction VARBINARY_CONCAT = new ConcatFunction(VARBINARY.getTypeSignature(), "concatenates given varbinary values");
import static io.prestosql.util.CompilerUtils.defineClass;
import static io.prestosql.util.CompilerUtils.makeClassName;
import static io.prestosql.util.Failures.checkCondition;
import static io.prestosql.util.Reflection.methodHandle;
import static java.lang.Math.addExact;
import static java.util.Collections.nCopies;

public final class ConcatFunction
        extends SqlScalarFunction
{
    // TODO design new variadic functions binding mechanism that will allow to produce VARCHAR(x) where x < MAX_LENGTH.
    public static final ConcatFunction VARCHAR_CONCAT = new ConcatFunction(createUnboundedVarcharType().getTypeSignature(), "concatenates given strings");

    public static final ConcatFunction VARBINARY_CONCAT = new ConcatFunction(VARBINARY.getTypeSignature(), "concatenates given varbinary values");

    private ConcatFunction(TypeSignature type, String description)
    {
        super(new FunctionMetadata(
                new Signature(
                        "concat",
                        ImmutableList.of(),
                        ImmutableList.of(),
                        type,
                        ImmutableList.of(type),
                        true),
                false,
                ImmutableList.of(new FunctionArgumentDefinition(false)),
                false,
                true,
                description,
                SCALAR));
    }

    @Override
    public ScalarFunctionImplementation specialize(BoundVariables boundVariables, int arity, Metadata metadata)
    {
        if (arity < 2) {
            throw new PrestoException(INVALID_FUNCTION_ARGUMENT, "There must be two or more concatenation arguments");
        }

        Class<?> clazz = generateConcat(getFunctionMetadata().getSignature().getReturnType(), arity);
java.lang.AssertionError: Invalid descriptions: [concat: concatenates given strings, concat: concatenates given varbinary values, $literal$: literal] expected [true] but found [false]
[ERROR]   TestFunctionRegistry.testDescriptionFormat:141 Invalid descriptions: [concat: concatenates given strings, concat: concatenates given varbinary values, $literal$: literal] expected [true] but found [false]

~~~

#### 130. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/operator/scalar/ConcatFunction.java",
 "old": "\"concatenates given",
 "new": "\"Concatenates given",
 "replace_all": true
}
~~~

**Result 130**

~~~
Edited presto-main/src/main/java/io/prestosql/operator/scalar/ConcatFunction.java (2 replacement(s)).
~~~

#### 131. edit

~~~
{
 "path": "presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java",
 "old": "\"literal\",",
 "new": "\"Literal\","
}
~~~

**Result 131**

~~~
Edited presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java (1 replacement(s)).
~~~

#### 132. bash

~~~
{
 "command": "cd /testbed; git diff presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java\n(time mvn -o -pl presto-main,presto-teradata-functions,presto-geospatial,presto-mongodb -am test -DfailIfNoTests=false -Dtest='TestFunctionRegistry,TestShowQueries,TestTeradataFunctions,TestGeoFunctions,TestAnnotationEngine*,TestZip*,TestStringFunctions,TestMathFunctions,TestConcat*' -Dair.check.skip-all=true) 2>&1 | grep -E \"Tests run:|ERROR|SUCCESS|FAIL|real\" | cut -c1-600 | tail -50\ngit diff -U0 -- '*/src/main/*' | grep -E '^[-+] ' | sed 's/^[-+]//' | grep -v 'escription(\"' ",
 "timeout_s": 2400
}
~~~

**Result 132**

~~~
exit code 0, 140.3s
diff --git a/presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java b/presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java
index ec18c92f10..ff20d0a27e 100644
--- a/presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java
+++ b/presto-main/src/main/java/io/prestosql/metadata/LiteralFunction.java
@@ -58,7 +58,7 @@ public class LiteralFunction
                 ImmutableList.of(new FunctionArgumentDefinition(false)),
                 true,
                 true,
-                "literal",
+                "Literal",
                 SCALAR));
     }

[INFO] Tests run: 144, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 77.37 s - in TestSuite
[INFO] Tests run: 144, Failures: 0, Errors: 0, Skipped: 0
[INFO] presto-root ........................................ SUCCESS [  3.414 s]
[INFO] presto-spi ......................................... SUCCESS [  4.026 s]
[INFO] presto-plugin-toolkit .............................. SUCCESS [  1.124 s]
[INFO] presto-client ...................................... SUCCESS [  1.095 s]
[INFO] presto-parser ...................................... SUCCESS [  1.238 s]
[INFO] presto-geospatial-toolkit .......................... SUCCESS [  0.933 s]
[INFO] presto-array ....................................... SUCCESS [  0.772 s]
[INFO] presto-matching .................................... SUCCESS [  0.900 s]
[INFO] presto-memory-context .............................. SUCCESS [  1.064 s]
[INFO] presto-tpch ........................................ SUCCESS [  0.823 s]
[INFO] presto-main ........................................ SUCCESS [01:56 min]
[INFO] presto-testing ..................................... FAILURE [  0.481 s]
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal on project presto-testing: Could not resolve dependencies for project io.prestosql:presto-testing:jar:330-SNAPSHOT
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
real	2m19.589s
            "specified radius around the specified point.")
            "specified radius around the specified point")
                "literal",
                "Literal",
                        "return an arbitrary non-null input value",
                        "Return an arbitrary non-null input value",
                        "return an array of values",
                        "Return an array of values",
                "lambda apply function",
                "Lambda apply function",
                "apply lambda to each element of the array",
                "Apply lambda to each element of the array",
    public static final ConcatFunction VARCHAR_CONCAT = new ConcatFunction(createUnboundedVarcharType().getTypeSignature(), "concatenates given strings");
    public static final ConcatFunction VARCHAR_CONCAT = new ConcatFunction(createUnboundedVarcharType().getTypeSignature(), "Concatenates given strings");
    public static final ConcatFunction VARBINARY_CONCAT = new ConcatFunction(VARBINARY.getTypeSignature(), "concatenates given varbinary values");
    public static final ConcatFunction VARBINARY_CONCAT = new ConcatFunction(VARBINARY.getTypeSignature(), "Concatenates given varbinary values");
                "formats the input arguments using a format string",
                "Formats the input arguments using a format string",
        super("greatest", OperatorType.GREATER_THAN, "get the largest of the given values");
        super("greatest", OperatorType.GREATER_THAN, "Get the largest of the given values");
                "lambda invoke function",
                "Lambda invoke function",
        super("least", OperatorType.LESS_THAN, "get the smallest of the given values");
        super("least", OperatorType.LESS_THAN, "Get the smallest of the given values");
                "return map containing entries that match the given predicate",
                "Return map containing entries that match the given predicate",
                "apply lambda to each entry of the map and transform the key",
                "Apply lambda to each entry of the map and transform the key",
                "apply lambda to each entry of the map and transform the value",
                "Apply lambda to each entry of the map and transform the value",
                "merge two maps into a single map by applying the lambda function to the pair of values with the same key",
                "Merge two maps into a single map by applying the lambda function to the pair of values with the same key",
                "Merges the given arrays, element-wise, into a single array of rows.",
                "Merges the given arrays, element-wise, into a single array of rows",
                "merge two arrays, element-wise, into a single array using the lambda function",
                "Merge two arrays, element-wise, into a single array using the lambda function",
                "testing not thread safe function",
                "Testing not thread safe function",

~~~

**Assistant**

~~~
`presto-main` passes. The plugin modules can't be resolved offline through Maven because of a missing `jdbi3` jar, so I'll try javac plus TestNG directly.
~~~

#### 133. bash

~~~
{
 "command": "cd /testbed; J=$(find ~/.m2 -name '*.jar' | grep -vE 'maven|plexus|surefire|/slf4j-(simple|jdk14|nop)' | tr '\\n' ':'); find ~/.m2 -name '*esri*.jar' -o -name 'mongo*driver*.jar' -o -name 'testng*.jar' -o -name 'jts*.jar'| head\nC=$(ls -d presto-*/target/classes presto-main/target/test-classes | sed \"s|^|$PWD/|\" | tr '\\n' ':')\nfor m in presto-teradata-functions presto-geospatial presto-mongodb; do O=$(mktemp -d); echo \"== $m\"; T=\"\"; [ $m = presto-teradata-functions ] && T=\"$(find $m/src/test -name '*.java')\"; [ $m = presto-geospatial ] && T=\"$m/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java\"\n[ -d $m/target/generated-sources ] && ls $m/target\njavac -nowarn -proc:none -parameters -d $O -cp \"$C$J\" $(find $m/src/main -name '*.java') $T 2>&1 | grep -E \"error|warning: \\[\" | head -8\n[ -d $m/src/main/resources ] && cp -r $m/src/main/resources/. $O\nK=\"\"; [ $m = presto-teradata-functions ] && K=io.prestosql.teradata.functions.TestTeradataFunctions; [ $m = presto-geospatial ] && K=io.prestosql.plugin.geospatial.TestGeoFunctions\nif [ -n \"$K\" ]; then java -cp \"$O:$C$J\" org.testng.TestNG -d $O/out -testclass $K 2>&1 | tail -12 | cut -c1-400; fi; done; git status --short | grep '??'",
 "timeout_s": 900
}
~~~

**Result 133**

~~~
exit code 1, 16.8s
/root/.m2/repository/com/esri/geometry/esri-geometry-api/2.2.2/esri-geometry-api-2.2.2.jar
/root/.m2/repository/org/testng/testng/6.10/testng-6.10.jar
/root/.m2/repository/org/locationtech/jts/jts-core/1.16.1/jts-core-1.16.1.jar
== presto-teradata-functions
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/dateformat/DateFormatParser.java:18: error: cannot find symbol
presto-teradata-functions/src/test/java/io/prestosql/teradata/functions/dateformat/TestDateFormatParser.java:17: error: cannot find symbol
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/dateformat/DateFormatParser.java:38: error: cannot find symbol
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/dateformat/DateFormatParser.java:41: error: cannot find symbol
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/dateformat/DateFormatParser.java:44: error: cannot find symbol
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/dateformat/DateFormatParser.java:47: error: cannot find symbol
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/dateformat/DateFormatParser.java:50: error: cannot find symbol
presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/dateformat/DateFormatParser.java:53: error: cannot find symbol
Exception in thread "main" org.testng.TestNGException:
Cannot load class from file: io.prestosql.teradata.functions.TestTeradataFunctions
	at org.testng.internal.ClassHelper.fileToClass(ClassHelper.java:504)
	at org.testng.TestNG.configure(TestNG.java:1463)
	at org.testng.TestNG.privateMain(TestNG.java:1424)
	at org.testng.TestNG.main(TestNG.java:1403)
== presto-geospatial
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:608: error: unmappable character (0xE2) for encoding US-ASCII
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:608: error: unmappable character (0x80) for encoding US-ASCII
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:608: error: unmappable character (0x93) for encoding US-ASCII
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:608: error: unmappable character (0xE2) for encoding US-ASCII
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:608: error: unmappable character (0x80) for encoding US-ASCII
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:608: error: unmappable character (0x93) for encoding US-ASCII
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:610: error: unmappable character (0xE2) for encoding US-ASCII
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/BingTileFunctions.java:610: error: unmappable character (0x80) for encoding US-ASCII
Exception in thread "main" org.testng.TestNGException:
Cannot load class from file: io.prestosql.plugin.geospatial.TestGeoFunctions
	at org.testng.internal.ClassHelper.fileToClass(ClassHelper.java:504)
	at org.testng.TestNG.configure(TestNG.java:1463)
	at org.testng.TestNG.privateMain(TestNG.java:1424)
	at org.testng.TestNG.main(TestNG.java:1403)
== presto-mongodb
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/WriteConcernType.java:16: error: package com.mongodb does not exist
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/WriteConcernType.java:34: error: cannot find symbol
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/WriteConcernType.java:36: error: cannot find symbol
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/WriteConcernType.java:41: error: cannot find symbol
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/MongoPageSource.java:16: error: package com.mongodb.client does not exist
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/MongoPageSource.java:28: error: package org.bson does not exist
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/MongoPageSource.java:29: error: package org.bson.types does not exist
presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/MongoPageSource.java:30: error: package org.bson.types does not exist

~~~

**Assistant**

~~~
Geospatial only needs UTF-8. Teradata's failure is a generated ANTLR parser, which its string functions don't use, so I can run a subset there.
~~~

#### 134. bash

~~~
{
 "command": "cd /testbed; J=$(find ~/.m2 -name '*.jar' | grep -vE 'maven|plexus|surefire|/slf4j-(simple|jdk14|nop)' | tr '\\n' ':')\nC=$(ls -d presto-*/target/classes presto-main/target/test-classes | sed \"s|^|$PWD/|\" | tr '\\n' ':')\nm=presto-geospatial; O=$(mktemp -d)\njavac -encoding UTF-8 -nowarn -proc:none -parameters -d $O -cp \"$C$J\" $(find $m/src/main -name '*.java') $m/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java 2>&1 | grep error | head\n(cd /tmp; java -Dfile.encoding=UTF-8 -cp \"$O:$C$J\" org.testng.TestNG -d $O/out -testclass io.prestosql.plugin.geospatial.TestGeoFunctions 2>&1 | tail -12 | cut -c1-600)\nO=$(mktemp -d); javac -encoding UTF-8 -nowarn -proc:none -d $O -cp \"$C$J\" presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java 2>&1 | grep error; ls -R $O | tail -2\ngit diff presto-mongodb presto-teradata-functions/src/main; grep -rhE '@Description\\(' presto-teradata-functions/src/main presto-mongodb/src/main; git status --short | grep '??'",
 "timeout_s": 900
}
~~~

**Result 134**

~~~
exit code 1, 11.2s
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java:32: error: cannot find symbol
presto-geospatial/src/main/java/io/prestosql/plugin/geospatial/GeoPlugin.java:43: error: cannot find symbol
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java:102: error: cannot find symbol
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java:102: error: cannot find symbol
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java:538: error: cannot find symbol
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java:693: error: cannot find symbol
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java:1007: error: method copyOf in class ImmutableList<E#2> cannot be applied to given types;
presto-geospatial/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java:1298: error: method copyOf in class ImmutableList<E#2> cannot be applied to given types;
8 errors
Exception in thread "main" org.testng.TestNGException:
Cannot load class from file: io.prestosql.plugin.geospatial.TestGeoFunctions
	at org.testng.internal.ClassHelper.fileToClass(ClassHelper.java:504)
	at org.testng.TestNG.configure(TestNG.java:1463)
	at org.testng.TestNG.privateMain(TestNG.java:1424)
	at org.testng.TestNG.main(TestNG.java:1403)
/tmp/tmp.jKCfb01IJk/io/prestosql/teradata/functions:
TeradataStringFunctions.class
diff --git a/presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java b/presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java
index d2d3c5a5b0..909d4cb599 100644
--- a/presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java
+++ b/presto-mongodb/src/main/java/io/prestosql/plugin/mongodb/ObjectIdFunctions.java
@@ -47,7 +47,7 @@ public final class ObjectIdFunctions
 {
     private ObjectIdFunctions() {}

-    @Description("mongodb ObjectId")
+    @Description("MongoDB ObjectId")
     @ScalarFunction("objectid")
     @SqlType("ObjectId")
     public static Slice ObjectId()
@@ -55,7 +55,7 @@ public final class ObjectIdFunctions
         return Slices.wrappedBuffer(new ObjectId().toByteArray());
     }

-    @Description("mongodb ObjectId from the given string")
+    @Description("MongoDB ObjectId from the given string")
     @ScalarFunction("objectid")
     @SqlType("ObjectId")
     public static Slice ObjectId(@SqlType(StandardTypes.VARCHAR) Slice value)
diff --git a/presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java b/presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java
index f096562d0a..42ae4c3b39 100644
--- a/presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java
+++ b/presto-teradata-functions/src/main/java/io/prestosql/teradata/functions/TeradataStringFunctions.java
@@ -55,7 +55,7 @@ public final class TeradataStringFunctions
         }
     }

-    @Description("suffix starting at given index")
+    @Description("Suffix starting at given index")
     @ScalarFunction
     @LiteralParameters("x")
     @SqlType("varchar(x)")
@@ -77,7 +77,7 @@ public final class TeradataStringFunctions
         }
     }

-    @Description("substring of given length starting at an index")
+    @Description("Substring of given length starting at an index")
     @ScalarFunction
     @LiteralParameters("x")
     @SqlType("varchar(x)")
    @Description("Formats a timestamp")
    @Description("Converts a string to a DATE data type")
    @Description("Converts a string to a TIMESTAMP data type")
    @Description("Returns index of first occurrence of a substring (or 0 if not found)")
    @Description("Suffix starting at given index")
    @Description("Substring of given length starting at an index")
    @Description("Returns the hexadecimal representation of the UTF-16BE encoding of the argument")
    @Description("MongoDB ObjectId")
    @Description("MongoDB ObjectId from the given string")

~~~

**Assistant**

~~~
That's an old Guava version coming first on my hand-built classpath. One more try with the project's version.
~~~

#### 135. bash

~~~
{
 "command": "cd /testbed; G=$(find ~/.m2 -path '*guava/guava/*' -name '*.jar'); echo \"$G\"; J=$(echo \"$G\" | sort -V | tail -1):$(find ~/.m2 -name '*.jar' | grep -vE 'maven|plexus|surefire|guava/guava/|/slf4j-(simple|jdk14|nop)' | tr '\\n' ':')\nC=$(ls -d presto-*/target/classes presto-main/target/test-classes | grep -v presto-geospatial/ | sed \"s|^|$PWD/|\" | tr '\\n' ':')\nm=presto-geospatial; O=$(mktemp -d)\njavac -encoding UTF-8 -nowarn -proc:none -parameters -d $O -cp \"$C$J\" $(find $m/src/main -name '*.java') $m/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java 2>&1 | grep -A2 error | head\n(cd /tmp; java -Dfile.encoding=UTF-8 -cp \"$O:$C$J\" org.testng.TestNG -d $O/out -testclass io.prestosql.plugin.geospatial.TestGeoFunctions 2>&1 | tail -12 | cut -c1-600); git status --short | grep '??'",
 "timeout_s": 900
}
~~~

**Result 135**

~~~
exit code 1, 7.1s
/root/.m2/repository/com/google/guava/guava/26.0-jre/guava-26.0-jre.jar
/root/.m2/repository/com/google/guava/guava/18.0/guava-18.0.jar
/root/.m2/repository/com/google/guava/guava/10.0.1/guava-10.0.1.jar
/root/.m2/repository/com/google/guava/guava/28.1-jre/guava-28.1-jre.jar
/root/.m2/repository/com/google/guava/guava/28.0-jre/guava-28.0-jre.jar
[TestNG] [ERROR]
Cannot instantiate class io.prestosql.plugin.geospatial.TestGeoFunctions

~~~

**Assistant**

~~~
It compiles; only the runtime classpath conflicts. I'll get the exact one from Maven's `presto-main` test run.
~~~

#### 136. bash

~~~
{
 "command": "cd /testbed; mvn -o -X -pl presto-main -am test -DfailIfNoTests=false -Dtest=TestFunctionRegistry -Dair.check.skip-all=true > /tmp/x.log 2>&1; grep -E \"Tests run:.*Fail\" /tmp/x.log | tail -1\nCP=$(tac /tmp/x.log | grep -m1 -iE \"test.?classpath: \" | grep -oE '/[^ ,]+' | tr '\\n' ':'); echo ${#CP}\nm=presto-geospatial; E=$(find ~/.m2 -name 'esri-geometry-api-2.2.2.jar' -o -name 'jts-core-1.16.1.jar' | tr '\\n' ':'); O=$(mktemp -d)\nX=\"$CP:$PWD/presto-geospatial-toolkit/target/classes:$PWD/presto-plugin-toolkit/target/classes:$PWD/presto-array/target/classes:$E\"\njavac -encoding UTF-8 -nowarn -proc:none -parameters -d $O -cp \"$X\" $(find $m/src/main -name '*.java') $m/src/test/java/io/prestosql/plugin/geospatial/TestGeoFunctions.java 2>&1 | grep -A2 error | head\n(cd /tmp; java -Dfile.encoding=UTF-8 -cp \"$O:$X\" org.testng.TestNG -d $O/out -testclass io.prestosql.plugin.geospatial.TestGeoFunctions 2>&1 | tail -12 | cut -c1-600); git status --short | grep '??'",
 "timeout_s": 1200
}
~~~

**Result 136**

~~~
exit code 1, 61.4s
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
13556
Dec 22, 2026 4:19:47 PM io.airlift.log.Logger info
INFO: Registering functions from io.prestosql.plugin.geospatial.EncodedPolylineFunctions
Dec 22, 2026 4:19:47 PM io.airlift.log.Logger info
INFO: Registering functions from io.prestosql.plugin.geospatial.SpatialPartitioningAggregateFunction
Dec 22, 2026 4:19:47 PM io.airlift.log.Logger info
INFO: Registering functions from io.prestosql.plugin.geospatial.SpatialPartitioningInternalAggregateFunction

===============================================
Command line suite
Total tests run: 61, Failures: 1, Skips: 0
===============================================


~~~

#### 137. bash

~~~
cd /testbed; R=$(ls -t /tmp/tmp.*/out/testng-results.xml | head -1); grep -E 'status="FAIL"' $R | cut -c1-300; grep -A3 '<message>' $R | head -12 | cut -c1-500; git status --short | grep '??'
~~~

**Result 137**

~~~
exit code 1, 0.3s
        <test-method signature="testGreatCircleDistance()[pri:0, instance:io.prestosql.plugin.geospatial.TestGeoFunctions@5be1d0a4]" started-at="2026-12-22T16:19:50Z" name="testGreatCircleDistance" finished-at="2026-12-22T16:19:50Z" duration-ms="178" status="FAIL">
            <message>
              <![CDATA[expected [2886.448973436703] but found [2886.4489734367016]]]>
            </message>
            <full-stacktrace>

~~~

**Assistant**

~~~
Function descriptions now all follow one format: they start with a capital letter and have no trailing period or space. That's what most of them, and nearly all the developer docs examples, already did. `word_stem` now reads "Returns the stem of a word in the given language", and `zip` reads "Merges the given arrays, element-wise, into a single array of rows".

**What changed**
- **`@Description` values:** fixed across `presto-main`, `presto-geospatial`, `presto-teradata-functions` and `presto-mongodb`. The Mongo ones now say "MongoDB".
- **Descriptions set in code:** `zip` doesn't use the annotation, and neither do `concat`, `greatest`/`least`, `transform`, `map_filter`, `format`, `array_agg` and several others. I fixed those too.
- **Docs:** the one lowercase example in `develop/functions.rst`.

Only text changed; no function behaves differently.

**`TestShowQueries` needs updating with this change:**
- It expects the old lowercase text for the `split*` functions.
- It also expects the description column to be `VARCHAR(131)`. That number is the length of the longest description, which loses its period, so it is now 130.

I made both edits in my copy, but test files aren't part of the patch, so the unmodified test will fail until it's updated.

**Testing**
- **`presto-main`:** I added a test that checks the description of every registered function. It passes along with the related existing tests I ran (144 in total); I didn't run the full suite.
- **Geospatial:** Maven can't build the plugin modules offline, so I ran `TestGeoFunctions` directly. The same new check passes there. 60 of 61 tests pass; `testGreatCircleDistance` fails on a difference in the last decimal places, in code this change doesn't touch.
- **Teradata and MongoDB:** I couldn't run their tests, and the MongoDB module couldn't be compiled because its dependencies are missing. I checked those two by reading the changes, which only touch description text.
~~~

Session completed.
