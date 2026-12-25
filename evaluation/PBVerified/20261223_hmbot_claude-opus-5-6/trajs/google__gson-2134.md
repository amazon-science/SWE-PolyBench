# google__gson-2134

Local evaluation result: resolved.

Submitted patch SHA-256: `707a0258ae1b83de4f5b77537ccb10becd8d055cbf1d0c77d5ebd035a497fb68`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; cat gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java; f=$(find . -name 'ISO8601Utils*Test.java'); echo $f; cat $f; git log --oneline -- $f | head; grep -rln "ISO8601Utils" --include=*.java .
~~~

**Result 1**

~~~
exit code 0, 0.3s
96ab171e Add explicit support for floats in JsonWriter. (#2130)
15b9fa9c Bump maven-surefire-plugin from 3.0.0-M6 to 3.0.0-M7 (#2128)
d1fce29b Bump bnd-maven-plugin from 6.2.0 to 6.3.1 (#2129)
package com.google.gson.internal.bind.util;

import java.text.ParseException;
import java.text.ParsePosition;
import java.util.*;

/**
 * Utilities methods for manipulating dates in iso8601 format. This is much much faster and GC friendly than using SimpleDateFormat so
 * highly suitable if you (un)serialize lots of date objects.
 *
 * Supported parse format: [yyyy-MM-dd|yyyyMMdd][T(hh:mm[:ss[.sss]]|hhmm[ss[.sss]])]?[Z|[+-]hh[:]mm]]
 *
 * @see <a href="http://www.w3.org/TR/NOTE-datetime">this specification</a>
 */
//Date parsing code from Jackson databind ISO8601Utils.java
// https://github.com/FasterXML/jackson-databind/blob/master/src/main/java/com/fasterxml/jackson/databind/util/ISO8601Utils.java
public class ISO8601Utils
{
    /**
     * ID to represent the 'UTC' string, default timezone since Jackson 2.7
     *
     * @since 2.7
     */
    private static final String UTC_ID = "UTC";
    /**
     * The UTC timezone, prefetched to avoid more lookups.
     *
     * @since 2.7
     */
    private static final TimeZone TIMEZONE_UTC = TimeZone.getTimeZone(UTC_ID);

    /*
    /**********************************************************
    /* Formatting
    /**********************************************************
     */

    /**
     * Format a date into 'yyyy-MM-ddThh:mm:ssZ' (default timezone, no milliseconds precision)
     *
     * @param date the date to format
     * @return the date formatted as 'yyyy-MM-ddThh:mm:ssZ'
     */
    public static String format(Date date) {
        return format(date, false, TIMEZONE_UTC);
    }

    /**
     * Format a date into 'yyyy-MM-ddThh:mm:ss[.sss]Z' (GMT timezone)
     *
     * @param date the date to format
     * @param millis true to include millis precision otherwise false
     * @return the date formatted as 'yyyy-MM-ddThh:mm:ss[.sss]Z'
     */
    public static String format(Date date, boolean millis) {
        return format(date, millis, TIMEZONE_UTC);
    }

    /**
     * Format date into yyyy-MM-ddThh:mm:ss[.sss][Z|[+-]hh:mm]
     *
     * @param date the date to format
     * @param millis true to include millis precision otherwise false
     * @param tz timezone to use for the formatting (UTC will produce 'Z')
     * @return the date formatted as yyyy-MM-ddThh:mm:ss[.sss][Z|[+-]hh:mm]
     */
    public static String format(Date date, boolean millis, TimeZone tz) {
        Calendar calendar = new GregorianCalendar(tz, Locale.US);
        calendar.setTime(date);

        // estimate capacity of buffer as close as we can (yeah, that's pedantic ;)
        int capacity = "yyyy-MM-ddThh:mm:ss".length();
        capacity += millis ? ".sss".length() : 0;
        capacity += tz.getRawOffset() == 0 ? "Z".length() : "+hh:mm".length();
        StringBuilder formatted = new StringBuilder(capacity);

        padInt(formatted, calendar.get(Calendar.YEAR), "yyyy".length());
        formatted.append('-');
        padInt(formatted, calendar.get(Calendar.MONTH) + 1, "MM".length());
        formatted.append('-');
        padInt(formatted, calendar.get(Calendar.DAY_OF_MONTH), "dd".length());
        formatted.append('T');
        padInt(formatted, calendar.get(Calendar.HOUR_OF_DAY), "hh".length());
        formatted.append(':');
        padInt(formatted, calendar.get(Calendar.MINUTE), "mm".length());
        formatted.append(':');
        padInt(formatted, calendar.get(Calendar.SECOND), "ss".length());
        if (millis) {
            formatted.append('.');
            padInt(formatted, calendar.get(Calendar.MILLISECOND), "sss".length());
        }

        int offset = tz.getOffset(calendar.getTimeInMillis());
        if (offset != 0) {
            int hours = Math.abs((offset / (60 * 1000)) / 60);
            int minutes = Math.abs((offset / (60 * 1000)) % 60);
            formatted.append(offset < 0 ? '-' : '+');
            padInt(formatted, hours, "hh".length());
            formatted.append(':');
            padInt(formatted, minutes, "mm".length());
        } else {
            formatted.append('Z');
        }

        return formatted.toString();
    }

    /*
    /**********************************************************
    /* Parsing
    /**********************************************************
     */

    /**
     * Parse a date from ISO-8601 formatted string. It expects a format
     * [yyyy-MM-dd|yyyyMMdd][T(hh:mm[:ss[.sss]]|hhmm[ss[.sss]])]?[Z|[+-]hh[:mm]]]
     *
     * @param date ISO string to parse in the appropriate format.
     * @param pos The position to start parsing from, updated to where parsing stopped.
     * @return the parsed date
     * @throws ParseException if the date is not in the appropriate format
     */
    public static Date parse(String date, ParsePosition pos) throws ParseException {
        Exception fail = null;
        try {
            int offset = pos.getIndex();

            // extract year
            int year = parseInt(date, offset, offset += 4);
            if (checkOffset(date, offset, '-')) {
                offset += 1;
            }

            // extract month
            int month = parseInt(date, offset, offset += 2);
            if (checkOffset(date, offset, '-')) {
                offset += 1;
            }

            // extract day
            int day = parseInt(date, offset, offset += 2);
            // default time value
            int hour = 0;
            int minutes = 0;
            int seconds = 0;
            int milliseconds = 0; // always use 0 otherwise returned date will include millis of current time

            // if the value has no time component (and no time zone), we are done
            boolean hasT = checkOffset(date, offset, 'T');

            if (!hasT && (date.length() <= offset)) {
                Calendar calendar = new GregorianCalendar(year,
...[2716 characters omitted]...
00:00, +0000 and +00
                timezoneOffset = timezoneOffset.length() >= 5 ? timezoneOffset : timezoneOffset + "00";

                offset += timezoneOffset.length();
                // 18-Jun-2015, tatu: Minor simplification, skip offset of "+0000"/"+00:00"
                if ("+0000".equals(timezoneOffset) || "+00:00".equals(timezoneOffset)) {
                    timezone = TIMEZONE_UTC;
                } else {
                    // 18-Jun-2015, tatu: Looks like offsets only work from GMT, not UTC...
                    //    not sure why, but that's the way it looks. Further, Javadocs for
                    //    `java.util.TimeZone` specifically instruct use of GMT as base for
                    //    custom timezones... odd.
                    String timezoneId = "GMT" + timezoneOffset;
//                    String timezoneId = "UTC" + timezoneOffset;

                    timezone = TimeZone.getTimeZone(timezoneId);

                    String act = timezone.getID();
                    if (!act.equals(timezoneId)) {
                        /* 22-Jan-2015, tatu: Looks like canonical version has colons, but we may be given
                         *    one without. If so, don't sweat.
                         *   Yes, very inefficient. Hopefully not hit often.
                         *   If it becomes a perf problem, add 'loose' comparison instead.
                         */
                        String cleaned = act.replace(":", "");
                        if (!cleaned.equals(timezoneId)) {
                            throw new IndexOutOfBoundsException("Mismatching time zone indicator: "+timezoneId+" given, resolves to "
                                    +timezone.getID());
                        }
                    }
                }
            } else {
                throw new IndexOutOfBoundsException("Invalid time zone indicator '" + timezoneIndicator+"'");
            }

            Calendar calendar = new GregorianCalendar(timezone);
            calendar.setLenient(false);
            calendar.set(Calendar.YEAR, year);
            calendar.set(Calendar.MONTH, month - 1);
            calendar.set(Calendar.DAY_OF_MONTH, day);
            calendar.set(Calendar.HOUR_OF_DAY, hour);
            calendar.set(Calendar.MINUTE, minutes);
            calendar.set(Calendar.SECOND, seconds);
            calendar.set(Calendar.MILLISECOND, milliseconds);

            pos.setIndex(offset);
            return calendar.getTime();
            // If we get a ParseException it'll already have the right message/offset.
            // Other exception types can convert here.
        } catch (IndexOutOfBoundsException e) {
            fail = e;
        } catch (NumberFormatException e) {
            fail = e;
        } catch (IllegalArgumentException e) {
            fail = e;
        }
        String input = (date == null) ? null : ('"' + date + '"');
        String msg = fail.getMessage();
        if (msg == null || msg.isEmpty()) {
            msg = "("+fail.getClass().getName()+")";
        }
        ParseException ex = new ParseException("Failed to parse date [" + input + "]: " + msg, pos.getIndex());
        ex.initCause(fail);
        throw ex;
    }

    /**
     * Check if the expected character exist at the given offset in the value.
     *
     * @param value the string to check at the specified offset
     * @param offset the offset to look for the expected character
     * @param expected the expected character
     * @return true if the expected character exist at the given offset
     */
    private static boolean checkOffset(String value, int offset, char expected) {
        return (offset < value.length()) && (value.charAt(offset) == expected);
    }

    /**
     * Parse an integer located between 2 given offsets in a string
     *
     * @param value the string to parse
     * @param beginIndex the start index for the integer in the string
     * @param endIndex the end index for the integer in the string
     * @return the int
     * @throws NumberFormatException if the value is not a number
     */
    private static int parseInt(String value, int beginIndex, int endIndex) throws NumberFormatException {
        if (beginIndex < 0 || endIndex > value.length() || beginIndex > endIndex) {
            throw new NumberFormatException(value);
        }
        // use same logic as in Integer.parseInt() but less generic we're not supporting negative values
        int i = beginIndex;
        int result = 0;
        int digit;
        if (i < endIndex) {
            digit = Character.digit(value.charAt(i++), 10);
            if (digit < 0) {
                throw new NumberFormatException("Invalid number: " + value.substring(beginIndex, endIndex));
            }
            result = -digit;
        }
        while (i < endIndex) {
            digit = Character.digit(value.charAt(i++), 10);
            if (digit < 0) {
                throw new NumberFormatException("Invalid number: " + value.substring(beginIndex, endIndex));
            }
            result *= 10;
            result -= digit;
        }
        return -result;
    }

    /**
     * Zero pad a number to a specified length
     *
     * @param buffer buffer to use for padding
     * @param value the integer value to pad if necessary.
     * @param length the length of the string we should zero pad
     */
    private static void padInt(StringBuilder buffer, int value, int length) {
        String strValue = Integer.toString(value);
        for (int i = length - strValue.length(); i > 0; i--) {
            buffer.append('0');
        }
        buffer.append(strValue);
    }

    /**
     * Returns the index of the first character in the string that is not a digit, starting at offset.
     */
    private static int indexOfNonDigit(String string, int offset) {
        for (int i = offset; i < string.length(); i++) {
            char c = string.charAt(i);
            if (c < '0' || c > '9') return i;
        }
        return string.length();
    }

}
./gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java
package com.google.gson.internal.bind.util;

import org.junit.Test;
import org.junit.function.ThrowingRunnable;
import java.text.ParseException;
import java.text.ParsePosition;
import java.util.*;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertThrows;

public class ISO8601UtilsTest {

    private static TimeZone utcTimeZone() {
        return TimeZone.getTimeZone("UTC");
    }

    private static GregorianCalendar createUtcCalendar() {
        TimeZone utc = utcTimeZone();
        GregorianCalendar calendar = new GregorianCalendar(utc);
        // Calendar was created with current time, must clear it
        calendar.clear();
        return calendar;
    }

    @Test
    public void testDateFormatString() {
        GregorianCalendar calendar = new GregorianCalendar(utcTimeZone(), Locale.US);
        // Calendar was created with current time, must clear it
        calendar.clear();
        calendar.set(2018, Calendar.JUNE, 25);
        Date date = calendar.getTime();
        String dateStr = ISO8601Utils.format(date);
        String expectedDate = "2018-06-25";
        assertEquals(expectedDate, dateStr.substring(0, expectedDate.length()));
    }

    @Test
    public void testDateFormatWithMilliseconds() {
        long time = 1530209176870L;
        Date date = new Date(time);
        String dateStr = ISO8601Utils.format(date, true);
        String expectedDate = "2018-06-28T18:06:16.870Z";
        assertEquals(expectedDate, dateStr);
    }

    @Test
    public void testDateFormatWithTimezone() {
        long time = 1530209176870L;
        Date date = new Date(time);
        String dateStr = ISO8601Utils.format(date, true, TimeZone.getTimeZone("Brazil/East"));
        String expectedDate = "2018-06-28T15:06:16.870-03:00";
        assertEquals(expectedDate, dateStr);
    }

    @Test
    public void testDateParseWithDefaultTimezone() throws ParseException {
        String dateStr = "2018-06-25";
        Date date = ISO8601Utils.parse(dateStr, new ParsePosition(0));
        Date expectedDate = new GregorianCalendar(2018, Calendar.JUNE, 25).getTime();
        assertEquals(expectedDate, date);
    }

    @Test
    public void testDateParseWithTimezone() throws ParseException {
        String dateStr = "2018-06-25T00:00:00-03:00";
        Date date = ISO8601Utils.parse(dateStr, new ParsePosition(0));
        GregorianCalendar calendar = createUtcCalendar();
        calendar.set(2018, Calendar.JUNE, 25, 3, 0);
        Date expectedDate = calendar.getTime();
        assertEquals(expectedDate, date);
    }

    @Test
    public void testDateParseSpecialTimezone() throws ParseException {
        String dateStr = "2018-06-25T00:02:00-02:58";
        Date date = ISO8601Utils.parse(dateStr, new ParsePosition(0));
        GregorianCalendar calendar = createUtcCalendar();
        calendar.set(2018, Calendar.JUNE, 25, 3, 0);
        Date expectedDate = calendar.getTime();
        assertEquals(expectedDate, date);
    }

    @Test
    public void testDateParseInvalidTime() throws ParseException {
        final String dateStr = "2018-06-25T61:60:62-03:00";
        assertThrows(ParseException.class, new ThrowingRunnable() {
          @Override
          public void run() throws Throwable {
            ISO8601Utils.parse(dateStr, new ParsePosition(0));
          }
        });
    }
}
ca2ed748 Fix warnings (#2014)
9171715a Fix ISO8601UtilsTest failing on systems with UTC+X
4d735f19 Add new testcases (#1638)
./gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java
./gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java
./gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java
./extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java

~~~

#### 2. bash

~~~
cd /testbed && cat gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java | sed -n 60,260p; grep -rnE "\"[^\"]*[0-9]{4}-[0-9]{2}-?[0-9]{0,2}[^\"]*\"" --include=*Test.java gson/src/test | head -60
~~~

**Result 2**

~~~
exit code 0, 0.2s
          DateType.DATE.createDefaultsAdapterFactory());
      assertFormatted("1/1/70", DateType.DATE.createAdapterFactory(DateFormat.SHORT));
      assertFormatted("Jan 1, 1970", DateType.DATE.createAdapterFactory(DateFormat.MEDIUM));
      assertFormatted("January 1, 1970", DateType.DATE.createAdapterFactory(DateFormat.LONG));
      assertFormatted(String.format("1/1/70%s12:00 AM", afterYearSep),
          DateType.DATE.createAdapterFactory(DateFormat.SHORT, DateFormat.SHORT));
      assertFormatted(String.format("Jan 1, 1970%s12:00:00 AM", afterYearSep),
          DateType.DATE.createAdapterFactory(DateFormat.MEDIUM, DateFormat.MEDIUM));
      assertFormatted(String.format("January 1, 1970%s12:00:00 AM UTC", afterYearLongSep),
          DateType.DATE.createAdapterFactory(DateFormat.LONG, DateFormat.LONG));
      assertFormatted(String.format("Thursday, January 1, 1970%s12:00:00 AM %s", afterYearLongSep, utcFull),
          DateType.DATE.createAdapterFactory(DateFormat.FULL, DateFormat.FULL));
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  public void testParsingDatesFormattedWithSystemLocale() throws Exception {
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(Locale.FRANCE);
    try {
      String afterYearSep = JavaVersion.isJava9OrLater() ? " à " : " ";
      assertParsed(String.format("1 janv. 1970%s00:00:00", afterYearSep),
          DateType.DATE.createDefaultsAdapterFactory());
      assertParsed("01/01/70", DateType.DATE.createAdapterFactory(DateFormat.SHORT));
      assertParsed("1 janv. 1970", DateType.DATE.createAdapterFactory(DateFormat.MEDIUM));
      assertParsed("1 janvier 1970", DateType.DATE.createAdapterFactory(DateFormat.LONG));
      assertParsed("01/01/70 00:00",
          DateType.DATE.createAdapterFactory(DateFormat.SHORT, DateFormat.SHORT));
      assertParsed(String.format("1 janv. 1970%s00:00:00", afterYearSep),
          DateType.DATE.createAdapterFactory(DateFormat.MEDIUM, DateFormat.MEDIUM));
      assertParsed(String.format("1 janvier 1970%s00:00:00 UTC", afterYearSep),
          DateType.DATE.createAdapterFactory(DateFormat.LONG, DateFormat.LONG));
      assertParsed(JavaVersion.isJava9OrLater() ? (JavaVersion.getMajorJavaVersion() <11 ?
                      "jeudi 1 janvier 1970 à 00:00:00 Coordinated Universal Time" :
                      "jeudi 1 janvier 1970 à 00:00:00 Temps universel coordonné") :
                      "jeudi 1 janvier 1970 00 h 00 UTC",
          DateType.DATE.createAdapterFactory(DateFormat.FULL, DateFormat.FULL));
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  public void testParsingDatesFormattedWithUsLocale() throws Exception {
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
    try {
      assertParsed("Jan 1, 1970 0:00:00 AM", DateType.DATE.createDefaultsAdapterFactory());
      assertParsed("1/1/70", DateType.DATE.createAdapterFactory(DateFormat.SHORT));
      assertParsed("Jan 1, 1970", DateType.DATE.createAdapterFactory(DateFormat.MEDIUM));
      assertParsed("January 1, 1970", DateType.DATE.createAdapterFactory(DateFormat.LONG));
      assertParsed("1/1/70 0:00 AM",
          DateType.DATE.createAdapterFactory(DateFormat.SHORT, DateFormat.SHORT));
      assertParsed("Jan 1, 1970 0:00:00 AM",
          DateType.DATE.createAdapterFactory(DateFormat.MEDIUM, DateFormat.MEDIUM));
      assertParsed("January 1, 1970 0:00:00 AM UTC",
          DateType.DATE.createAdapterFactory(DateFormat.LONG, DateFormat.LONG));
      assertParsed("Thursday, January 1, 1970 0:00:00 AM UTC",
          DateType.DATE.createAdapterFactory(DateFormat.FULL, DateFormat.FULL));
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  public void testFormatUsesDefaultTimezone() throws Exception {
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
    try {
      String afterYearSep = JavaVersion.isJava9OrLater() ? ", " : " ";
      assertFormatted(String.format("Dec 31, 1969%s4:00:00 PM", afterYearSep),
          DateType.DATE.createDefaultsAdapterFactory());
      assertParsed("Dec 31, 1969 4:00:00 PM", DateType.DATE.createDefaultsAdapterFactory());
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  public void testDateDeserializationISO8601() throws Exception {
    TypeAdapterFactory adapterFactory = DateType.DATE.createDefaultsAdapterFactory();
    assertParsed("1970-01-01T00:00:00.000Z", adapterFactory);
    assertParsed("1970-01-01T00:00Z", adapterFactory);
    assertParsed("1970-01-01T00:00:00+00:00", adapterFactory);
    assertParsed("1970-01-01T01:00:00+01:00", adapterFactory);
    assertParsed("1970-01-01T01:00:00+01", adapterFactory);
  }

  public void testDateSerialization() throws Exception {
    int dateStyle = DateFormat.LONG;
    TypeAdapter<Date> dateTypeAdapter = dateAdapter(DateType.DATE.createAdapterFactory(dateStyle));
    DateFormat formatter = DateFormat.getDateInstance(dateStyle, Locale.US);
    Date currentDate = new Date();

    String dateString = dateTypeAdapter.toJson(currentDate);
    assertEquals(toLiteral(formatter.format(currentDate)), dateString);
  }

  public void testDatePattern() throws Exception {
    String pattern = "yyyy-MM-dd";
    TypeAdapter<Date> dateTypeAdapter = dateAdapter(DateType.DATE.createAdapterFactory(pattern));
    DateFormat formatter = new SimpleDateFormat(pattern);
    Date currentDate = new Date();

    String dateString = dateTypeAdapter.toJson(currentDate);
    assertEquals(toLiteral(formatter.format(currentDate)), dateString);
  }

  public void testInvalidDatePattern() throws Exception {
    try {
      DateType.DATE.createAdapterFactory("I am a bad Date pattern....");
      fail("Invalid date pattern should fail.");
    } catch (IllegalArgumentException expected) { }
  }

  public void testNullValue() throws Exception {
    TypeAdapter<Date> adapter = dateAdapter(DateType.DATE.createDefaultsAdapterFactory());
    assertNull(adapter.fromJson("null"));
    assertEquals("null", adapter.toJson(null));
  }

  public void testUnexpectedToken() throws Exception {
    try {
      TypeAdapter<Date> adapter = dateAdapter(DateType.DATE.createDefaultsAdapterFactory());
      adapter.fromJson("{}");
      fail("Unexpected token should fail.");
    } catch (IllegalStateException expected) { }
  }

  private static TypeAdapter<Date> dateAdapter(TypeAdapterFactory adapterFactory) {
    TypeAdapter<Date> adapter = adapterFactory.create(new Gson(), TypeToken.get(Date.class));
    assertNotNull(adapter);
    return adapter;
  }

  private static void assertFormatted(String formatted, TypeAdapterFactory adapterFactory) {
    TypeAdapter<Date> adapter = dateAdapter(adapterFactory);
    assertEquals(toLiteral(formatted), adapter.toJson(new Date(0)));
  }

  private static void assertParsed(String date, TypeAdapterFactory adapterFactory) throws IOException {
    TypeAdapter<Date> adapter = dateAdapter(adapterFactory);
    assertEquals(date, new Date(0), adapter.fromJson(toLiteral(date)));
    assertEquals("ISO 8601", new Date(0), adapter.fromJson(toLiteral("1970-01-01T00:00:00Z")));
  }

  private static String toLiteral(String s) {
    return '"' + s + '"';
  }
}
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:149:    assertParsed("1970-01-01T00:00:00.000Z", adapterFactory);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:150:    assertParsed("1970-01-01T00:00Z", adapterFactory);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:151:    assertParsed("1970-01-01T00:00:00+00:00", adapterFactory);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:152:    assertParsed("1970-01-01T01:00:00+01:00", adapterFactory);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:153:    assertParsed("1970-01-01T01:00:00+01", adapterFactory);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:211:    assertEquals("ISO 8601", new Date(0), adapter.fromJson(toLiteral("1970-01-01T00:00:00Z")));
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:34:        String expectedDate = "2018-06-25";
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:43:        String expectedDate = "2018-06-28T18:06:16.870Z";
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:52:        String expectedDate = "2018-06-28T15:06:16.870-03:00";
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:58:        String dateStr = "2018-06-25";
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:66:        String dateStr = "2018-06-25T00:00:00-03:00";
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:76:        String dateStr = "2018-06-25T00:02:00-02:58";
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:86:        final String dateStr = "2018-06-25T61:60:62-03:00";
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:70:      assertEquals("\"1970-01-01\"", json);
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:71:      assertEquals(0, gson.fromJson("\"1970-01-01\"", java.sql.Date.class).getTime());
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:117:      assertEquals("\"1970-01-01\"", json);
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:118:      assertEquals(0, gson.fromJson("\"1970-01-01\"", Timestamp.class).getTime());
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:453:    assertEquals("\"2011-09-11\"", json);
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:483:    assertEquals("\"2011-09-11\"", json);
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:497:      assertEquals("[\"1970-01-01\"]", json);
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:498:      assertEquals(0L, gson.<List<Date>>fromJson("[\"1970-01-01\"]", listOfDates).get(0).getTime());

~~~

#### 3. bash

~~~
cd /testbed && sed -n 122,215p gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java; grep -n "new GregorianCalendar\|setLenient" -r gson/src/main extras/src/main; sed -n 125,290p extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java; cat extras/src/test/java/com/google/gson/typeadapters/UtcDateTypeAdapterTest.java | sed -n 30,130p
~~~

**Result 3**

~~~
exit code 0, 0.2s
     */
    public static Date parse(String date, ParsePosition pos) throws ParseException {
        Exception fail = null;
        try {
            int offset = pos.getIndex();

            // extract year
            int year = parseInt(date, offset, offset += 4);
            if (checkOffset(date, offset, '-')) {
                offset += 1;
            }

            // extract month
            int month = parseInt(date, offset, offset += 2);
            if (checkOffset(date, offset, '-')) {
                offset += 1;
            }

            // extract day
            int day = parseInt(date, offset, offset += 2);
            // default time value
            int hour = 0;
            int minutes = 0;
            int seconds = 0;
            int milliseconds = 0; // always use 0 otherwise returned date will include millis of current time

            // if the value has no time component (and no time zone), we are done
            boolean hasT = checkOffset(date, offset, 'T');

            if (!hasT && (date.length() <= offset)) {
                Calendar calendar = new GregorianCalendar(year, month - 1, day);

                pos.setIndex(offset);
                return calendar.getTime();
            }

            if (hasT) {

                // extract hours, minutes, seconds and milliseconds
                hour = parseInt(date, offset += 1, offset += 2);
                if (checkOffset(date, offset, ':')) {
                    offset += 1;
                }

                minutes = parseInt(date, offset, offset += 2);
                if (checkOffset(date, offset, ':')) {
                    offset += 1;
                }
                // second and milliseconds can be optional
                if (date.length() > offset) {
                    char c = date.charAt(offset);
                    if (c != 'Z' && c != '+' && c != '-') {
                        seconds = parseInt(date, offset, offset += 2);
                        if (seconds > 59 && seconds < 63) seconds = 59; // truncate up to 3 leap seconds
                        // milliseconds can be optional in the format
                        if (checkOffset(date, offset, '.')) {
                            offset += 1;
                            int endOffset = indexOfNonDigit(date, offset + 1); // assume at least one digit
                            int parseEndOffset = Math.min(endOffset, offset + 3); // parse up to 3 digits
                            int fraction = parseInt(date, offset, parseEndOffset);
                            // compensate for "missing" digits
                            switch (parseEndOffset - offset) { // number of digits parsed
                            case 2:
                                milliseconds = fraction * 10;
                                break;
                            case 1:
                                milliseconds = fraction * 100;
                                break;
                            default:
                                milliseconds = fraction;
                            }
                            offset = endOffset;
                        }
                    }
                }
            }

            // extract timezone
            if (date.length() <= offset) {
                throw new IllegalArgumentException("No time zone indicator");
            }

            TimeZone timezone = null;
            char timezoneIndicator = date.charAt(offset);

            if (timezoneIndicator == 'Z') {
                timezone = TIMEZONE_UTC;
                offset += 1;
            } else if (timezoneIndicator == '+' || timezoneIndicator == '-') {
                String timezoneOffset = date.substring(offset);

                // When timezone has no minutes, we should append it, valid timezones are, for example: +00:00, +0000 and +00
                timezoneOffset = timezoneOffset.length() >= 5 ? timezoneOffset : timezoneOffset + "00";

gson/src/main/java/com/google/gson/JsonStreamParser.java:33: * {@link JsonReader#setLenient(boolean)}.
gson/src/main/java/com/google/gson/JsonStreamParser.java:71:    parser.setLenient(true);
gson/src/main/java/com/google/gson/JsonElement.java:315:      jsonWriter.setLenient(true);
gson/src/main/java/com/google/gson/Gson.java:745:    writer.setLenient(true);
gson/src/main/java/com/google/gson/Gson.java:759:      writer.setLenient(oldLenient);
gson/src/main/java/com/google/gson/Gson.java:803:   *   <li>{@link GsonBuilder#setLenient()}</li>
gson/src/main/java/com/google/gson/Gson.java:816:    jsonWriter.setLenient(lenient);
gson/src/main/java/com/google/gson/Gson.java:826:   *   <li>{@link GsonBuilder#setLenient()}</li>
gson/src/main/java/com/google/gson/Gson.java:831:    jsonReader.setLenient(lenient);
gson/src/main/java/com/google/gson/Gson.java:841:    writer.setLenient(true);
gson/src/main/java/com/google/gson/Gson.java:855:      writer.setLenient(oldLenient);
gson/src/main/java/com/google/gson/Gson.java:989:    reader.setLenient(true);
gson/src/main/java/com/google/gson/Gson.java:1016:      reader.setLenient(oldLenient);
gson/src/main/java/com/google/gson/internal/bind/TypeAdapters.java:631:      return new GregorianCalendar(year, month, dayOfMonth, hourOfDay, minute, second);
gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:68:        Calendar calendar = new GregorianCalendar(tz, Locale.US);
gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:152:                Calendar calendar = new GregorianCalendar(year, month - 1, day);
gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:248:            Calendar calendar = new GregorianCalendar(timezone);
gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java:249:            calendar.setLenient(false);
gson/src/main/java/com/google/gson/stream/MalformedJsonException.java:23: * ignored by calling {@link JsonReader#setLenient(boolean)}.
gson/src/main/java/com/google/gson/stream/JsonReader.java:182: * non-execute prefix when {@link #setLenient(boolean) lenient parsing} is
gson/src/main/java/com/google/gson/stream/JsonReader.java:325:  public final void setLenient(boolean lenient) {
gson/src/main/java/com/google/gson/stream/JsonReader.java:1404:      throw syntaxError("Use JsonReader.setLenient(true) to accept malformed JSON");
gson/src/main/java/com/google/gson/stream/JsonWriter.java:243:  public final void setLenient(boolean lenient) {
gson/src/main/java/com/google/gson/stream/JsonWriter.java:500:   *     #setLenient(boolean) lenient}.
gson/src/main/java/com/google/gson/stream/JsonWriter.java:519:   *     not {@link #setLenient(boolean) lenient}.
gson/src/main/java/com/google/gson/stream/JsonWriter.java:562:   *     not {@link #setLenient(boolean) lenient}; or if the {@code toString()} result is not a
gson/src/main/java/com/google/gson/TypeAdapter.java:133:   * JsonWriter#setLenient(boolean) lenient} {@code JsonWriter} and call
gson/src/main/java/com/google/gson/TypeAdapter.java:207:   * JsonWriter#setLenient(boolean) lenient} {@code JsonWriter} and call
gson/src/main/java/com/google/gson/TypeAdapter.java:252:   * read is strict. Create a {@link JsonReader#setLenient(boolean) lenient}
gson/src/main/java/com/google/gson/TypeAdapter.java:266:   * strict. Create a {@link JsonReader#setLenient(boolean) lenient} {@code
gson/src/main/java/com/google/gson/JsonParser.java:83:    reader.setLenient(true);
gson/src/main/java/com/google/gson/JsonParser.java:91:      reader.setLenient(lenient);
gson/src/main/java/com/google/gson/GsonBuilder.java:433:   * @see JsonReader#setLenient(boolean)
gson/src/main/java/com/google/gson/GsonBuilder.java:435:  public GsonBuilder setLenient() {
extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:77:      Calendar calendar = new GregorianCalendar(tz, Locale.US);
extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:211:      Calendar calendar = new GregorianCalendar(timezone);
extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:212:      calendar.setLenient(false);
      for (int i = length - strValue.length(); i > 0; i--) {
          buffer.append('0');
      }
      buffer.append(strValue);
  }

  /**
   * Parse a date from ISO-8601 formatted string. It expects a format
   * [yyyy-MM-dd|yyyyMMdd][T(hh:mm[:ss[.sss]]|hhmm[ss[.sss]])]?[Z|[+-]hh:mm]]
   *
   * @param date ISO string to parse in the appropriate format.
   * @param pos The position to start parsing from, updated to where parsing stopped.
   * @return the parsed date
   * @throws ParseException if the date is not in the appropriate format
   */
  private static Date parse(String date, ParsePosition pos) throws ParseException {
    Exception fail = null;
    try {
      int offset = pos.getIndex();

      // extract year
      int year = parseInt(date, offset, offset += 4);
      if (checkOffset(date, offset, '-')) {
        offset += 1;
      }

      // extract month
      int month = parseInt(date, offset, offset += 2);
      if (checkOffset(date, offset, '-')) {
        offset += 1;
      }

      // extract day
      int day = parseInt(date, offset, offset += 2);
      // default time value
      int hour = 0;
      int minutes = 0;
      int seconds = 0;
      int milliseconds = 0; // always use 0 otherwise returned date will include millis of current time
      if (checkOffset(date, offset, 'T')) {

        // extract hours, minutes, seconds and milliseconds
        hour = parseInt(date, offset += 1, offset += 2);
        if (checkOffset(date, offset, ':')) {
          offset += 1;
        }

        minutes = parseInt(date, offset, offset += 2);
        if (checkOffset(date, offset, ':')) {
          offset += 1;
        }
        // second and milliseconds can be optional
        if (date.length() > offset) {
          char c = date.charAt(offset);
          if (c != 'Z' && c != '+' && c != '-') {
            seconds = parseInt(date, offset, offset += 2);
            // milliseconds can be optional in the format
            if (checkOffset(date, offset, '.')) {
              milliseconds = parseInt(date, offset += 1, offset += 3);
            }
          }
        }
      }

      // extract timezone
      String timezoneId;
      if (date.length() <= offset) {
        throw new IllegalArgumentException("No time zone indicator");
      }
      char timezoneIndicator = date.charAt(offset);
      if (timezoneIndicator == '+' || timezoneIndicator == '-') {
        String timezoneOffset = date.substring(offset);
        timezoneId = GMT_ID + timezoneOffset;
        offset += timezoneOffset.length();
      } else if (timezoneIndicator == 'Z') {
        timezoneId = GMT_ID;
        offset += 1;
      } else {
        throw new IndexOutOfBoundsException("Invalid time zone indicator " + timezoneIndicator);
      }

      TimeZone timezone = TimeZone.getTimeZone(timezoneId);
      if (!timezone.getID().equals(timezoneId)) {
        throw new IndexOutOfBoundsException();
      }

      Calendar calendar = new GregorianCalendar(timezone);
      calendar.setLenient(false);
      calendar.set(Calendar.YEAR, year);
      calendar.set(Calendar.MONTH, month - 1);
      calendar.set(Calendar.DAY_OF_MONTH, day);
      calendar.set(Calendar.HOUR_OF_DAY, hour);
      calendar.set(Calendar.MINUTE, minutes);
      calendar.set(Calendar.SECOND, seconds);
      calendar.set(Calendar.MILLISECOND, milliseconds);

      pos.setIndex(offset);
      return calendar.getTime();
      // If we get a ParseException it'll already have the right message/offset.
      // Other exception types can convert here.
    } catch (IndexOutOfBoundsException e) {
      fail = e;
    } catch (NumberFormatException e) {
      fail = e;
    } catch (IllegalArgumentException e) {
      fail = e;
    }
    String input = (date == null) ? null : ("'" + date + "'");
    throw new ParseException("Failed to parse date [" + input + "]: " + fail.getMessage(), pos.getIndex());
  }

  /**
   * Check if the expected character exist at the given offset in the value.
   *
   * @param value the string to check at the specified offset
   * @param offset the offset to look for the expected character
   * @param expected the expected character
   * @return true if the expected character exist at the given offset
   */
  private static boolean checkOffset(String value, int offset, char expected) {
    return (offset < value.length()) && (value.charAt(offset) == expected);
  }

  /**
   * Parse an integer located between 2 given offsets in a string
   *
   * @param value the string to parse
   * @param beginIndex the start index for the integer in the string
   * @param endIndex the end index for the integer in the string
   * @return the int
   * @throws NumberFormatException if the value is not a number
   */
  private static int parseInt(String value, int beginIndex, int endIndex) throws NumberFormatException {
    if (beginIndex < 0 || endIndex > value.length() || beginIndex > endIndex) {
      throw new NumberFormatException(value);
    }
    // use same logic as in Integer.parseInt() but less generic we're not supporting negative values
    int i = beginIndex;
    int result = 0;
    int digit;
    if (i < endIndex) {
      digit = Character.digit(value.charAt(i++), 10);
      if (digit < 0) {
        throw new NumberFormatException("Invalid number: " + value);
      }
      result = -digit;
    }
    while (i < endIndex) {
      digit = Character.digit(value.charAt(i++), 10);
      if (digit < 0) {
        throw new NumberFormatException("Invalid number: " + value);
      }
      result *= 10;
      result -= digit;
    }
    return -result;
  }
}
  private final Gson gson = new GsonBuilder()
    .registerTypeAdapter(Date.class, new UtcDateTypeAdapter())
    .create();

  public void testLocalTimeZone() {
    Date expected = new Date();
    String json = gson.toJson(expected);
    Date actual = gson.fromJson(json, Date.class);
    assertEquals(expected.getTime(), actual.getTime());
  }

  public void testDifferentTimeZones() {
    for (String timeZone : TimeZone.getAvailableIDs()) {
      Calendar cal = Calendar.getInstance(TimeZone.getTimeZone(timeZone));
      Date expected = cal.getTime();
      String json = gson.toJson(expected);
      // System.out.println(json + ": " + timeZone);
      Date actual = gson.fromJson(json, Date.class);
      assertEquals(expected.getTime(), actual.getTime());
    }
  }

  /**
   * JDK 1.7 introduced support for XXX format to indicate UTC date. But Android is older JDK.
   * We want to make sure that this date is parseable in Android.
   */
  public void testUtcDatesOnJdkBefore1_7() {
    Gson gson = new GsonBuilder()
      .registerTypeAdapter(Date.class, new UtcDateTypeAdapter())
      .create();
    gson.fromJson("'2014-12-05T04:00:00.000Z'", Date.class);
  }

  public void testUtcWithJdk7Default() {
    Date expected = new Date();
    SimpleDateFormat iso8601Format = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSSXXX", Locale.US);
    iso8601Format.setTimeZone(TimeZone.getTimeZone("UTC"));
    String expectedJson = "\"" + iso8601Format.format(expected) + "\"";
    String actualJson = gson.toJson(expected);
    assertEquals(expectedJson, actualJson);
    Date actual = gson.fromJson(expectedJson, Date.class);
    assertEquals(expected.getTime(), actual.getTime());
  }

  public void testNullDateSerialization() {
    String json = gson.toJson(null, Date.class);
    assertEquals("null", json);
  }

  public void testWellFormedParseException() {
    try {
      gson.fromJson("2017-06-20T14:32:30", Date.class);
      fail("No exception");
    } catch (JsonParseException exe) {
      assertEquals("java.text.ParseException: Failed to parse date ['2017-06-20T14']: 2017-06-20T14", exe.getMessage());
    }
  }
}

~~~

#### 4. bash

~~~
cd /testbed && grep -n -B8 -A12 "ISO8601Utils.parse" gson/src/main/java/com/google/gson/internal/bind/D*.java; java -version 2>&1; date; git status --short; grep -rn "2.9.1\|enient" CHANGELOG.md | head
~~~

**Result 4**

~~~
exit code 0, 0.7s
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-80-    synchronized (dateFormats) {
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-81-      for (DateFormat dateFormat : dateFormats) {
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-82-        try {
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-83-          return dateFormat.parse(s);
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-84-        } catch (ParseException ignored) {}
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-85-      }
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-86-    }
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-87-    try {
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java:88:      return ISO8601Utils.parse(s, new ParsePosition(0));
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-89-    } catch (ParseException e) {
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-90-      throw new JsonSyntaxException("Failed parsing '" + s + "' as Date; at path " + in.getPreviousPath(), e);
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-91-    }
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-92-  }
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-93-
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-94-  @Override public void write(JsonWriter out, Date value) throws IOException {
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-95-    if (value == null) {
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-96-      out.nullValue();
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-97-      return;
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-98-    }
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-99-
gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java-100-    DateFormat dateFormat = dateFormats.get(0);
--
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-155-      for (DateFormat dateFormat : dateFormats) {
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-156-        try {
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-157-          return dateFormat.parse(s);
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-158-        } catch (ParseException ignored) {}
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-159-      }
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-160-    }
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-161-
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-162-    try {
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java:163:      return ISO8601Utils.parse(s, new ParsePosition(0));
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-164-    } catch (ParseException e) {
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-165-      throw new JsonSyntaxException("Failed parsing '" + s + "' as Date; at path " + in.getPreviousPath(), e);
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-166-    }
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-167-  }
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-168-
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-169-  @Override
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-170-  public String toString() {
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-171-    DateFormat defaultFormat = dateFormats.get(0);
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-172-    if (defaultFormat instanceof SimpleDateFormat) {
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-173-      return SIMPLE_NAME + '(' + ((SimpleDateFormat) defaultFormat).toPattern() + ')';
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-174-    } else {
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java-175-      return SIMPLE_NAME + '(' + defaultFormat.getClass().getSimpleName() + ')';
openjdk version "11.0.28" 2025-07-15 LTS
OpenJDK Runtime Environment Corretto-11.0.28.6.1 (build 11.0.28+6-LTS)
OpenJDK 64-Bit Server VM Corretto-11.0.28.6.1 (build 11.0.28+6-LTS, mixed mode)
Tue Dec 22 01:44:45 UTC 2026
20:* Fix `Gson.newJsonWriter` ignoring lenient and HTML-safe setting (#1989)
125: * New `setLenient()` method on `GsonBuilder`. This setting impacts the new
381: * Made JSON parser lenient by allowing unquoted member names while parsing. See Issue 41

~~~

**Solver note**

~~~
The zoned branch of parse() and UtcDateTypeAdapter are already strict; only the date-only branch is lenient, and a plain setLenient(false) could wrongly reject dates skipped by DST. I'm writing a test for that case first.


~~~

#### 5. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java",
 "old": "    @Test\n    public void testDateParseInvalidTime() throws ParseException {",
 "new": "    private static void assertParseFails(final String dateStr) {\n        assertThrows(dateStr, ParseException.class, new ThrowingRunnable() {\n          @Override\n          public void run() throws Throwable {\n            ISO8601Utils.parse(dateStr, new ParsePosition(0));\n          }\n        });\n    }\n\n    @Test\n    public void testDateParseInvalidMonth() {\n        assertParseFails(\"2022-14-30\");\n        assertParseFails(\"2022-13-01\");\n        assertParseFails(\"2022-00-10\");\n        assertParseFails(\"20221430\");\n    }\n\n    @Test\n    public void testDateParseInvalidDay() {\n        assertParseFails(\"2022-12-33\");\n        assertParseFails(\"2022-12-00\");\n        assertParseFails(\"2022-04-31\");\n        assertParseFails(\"2022-02-29\");\n        assertParseFails(\"20221233\");\n    }\n\n    @Test\n    public void testDateParseInvalidDateWithTimezone() {\n        assertParseFails(\"2022-14-30Z\");\n        assertParseFails(\"2022-14-30T00:00:00Z\");\n        assertParseFails(\"2022-12-33T00:00:00-03:00\");\n    }\n\n    @Test\n    public void testDateParseValidBoundaries() throws ParseException {\n        ParsePosition pos = new ParsePosition(0);\n        assertEquals(new GregorianCalendar(2020, Calendar.FEBRUARY, 29).getTime(),\n            ISO8601Utils.parse(\"2020-02-29\", pos));\n        assertEquals(10, pos.getIndex());\n        assertEquals(new GregorianCalendar(2022, Calendar.DECEMBER, 31).getTime(),\n            ISO8601Utils.parse(\"20221231\", new ParsePosition(0)));\n        assertEquals(new GregorianCalendar(2022, Calendar.JANUARY, 1).getTime(),\n            ISO8601Utils.parse(\"2022-01-01\", new ParsePosition(0)));\n    }\n\n    /** The date exists, but in the default timezone its midnight is skipped by daylight saving time */\n    @Test\n    public void testDateParseMidnightSkippedByDefaultTimezone() throws ParseException {\n        TimeZone defaultTimeZone = TimeZone.getDefault();\n        TimeZone.setDefault(TimeZone.getTimeZone(\"America/Sao_Paulo\"));\n        try {\n            Date date = ISO8601Utils.parse(\"2018-11-04\", new ParsePosition(0));\n            GregorianCalendar calendar = createUtcCalendar();\n            calendar.set(2018, Calendar.NOVEMBER, 4, 3, 0);\n            assertEquals(calendar.getTime(), date);\n            assertParseFails(\"2018-11-31\");\n        } finally {\n            TimeZone.setDefault(defaultTimeZone);\n        }\n    }\n\n    @Test\n    public void testDateParseInvalidTime() throws ParseException {"
}
~~~

**Result 5**

~~~
Edited gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java",
 "old": "  public void testDateSerialization() throws Exception {",
 "new": "  public void testDateDeserializationISO8601NonExistentDate() throws Exception {\n    TypeAdapter<Date> adapter = dateAdapter(DateType.DATE.createDefaultsAdapterFactory());\n    for (String date : new String[] {\"2022-14-30\", \"2022-12-33\"}) {\n      try {\n        adapter.fromJson(toLiteral(date));\n        fail(\"Non-existent date should fail: \" + date);\n      } catch (JsonSyntaxException expected) { }\n    }\n  }\n\n  public void testDateSerialization() throws Exception {"
}
~~~

**Result 6**

~~~
Edited gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed && sed -n 17,45p gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java
~~~

**Result 7**

~~~
exit code 0, 0.2s
package com.google.gson.internal.bind;

import java.io.IOException;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;
import java.util.TimeZone;

import com.google.gson.Gson;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.internal.JavaVersion;
import com.google.gson.internal.bind.DefaultDateTypeAdapter.DateType;
import com.google.gson.reflect.TypeToken;

import junit.framework.TestCase;

/**
 * A simple unit test for the {@link DefaultDateTypeAdapter} class.
 *
 * @author Joel Leitch
 */
public class DefaultDateTypeAdapterTest extends TestCase {

  public void testFormattingInEnUs() {
    assertFormattingAlwaysEmitsUsLocale(Locale.US);
  }


~~~

#### 8. edit

~~~
{
 "path": "gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java",
 "old": "import com.google.gson.Gson;\n",
 "new": "import com.google.gson.Gson;\nimport com.google.gson.JsonSyntaxException;\n"
}
~~~

**Result 8**

~~~
Edited gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && mvn -o -q -pl gson -am -DfailIfNoTests=false -Dtest='ISO8601UtilsTest,DefaultDateTypeAdapterTest' test 2>&1 | grep -v \"^\\s*at \" | tail -50",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 33.0s
 [proguard] ProGuard, version 7.2.0-beta4
[ERROR] Tests run: 12, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.565 s <<< FAILURE! - in com.google.gson.internal.bind.DefaultDateTypeAdapterTest
[ERROR] com.google.gson.internal.bind.DefaultDateTypeAdapterTest.testDateDeserializationISO8601NonExistentDate  Time elapsed: 0.011 s  <<< FAILURE!
junit.framework.AssertionFailedError: Non-existent date should fail: 2022-14-30

[ERROR] Tests run: 12, Failures: 3, Errors: 0, Skipped: 0, Time elapsed: 0.063 s <<< FAILURE! - in com.google.gson.internal.bind.util.ISO8601UtilsTest
[ERROR] com.google.gson.internal.bind.util.ISO8601UtilsTest.testDateParseInvalidMonth  Time elapsed: 0.008 s  <<< FAILURE!
java.lang.AssertionError: 2022-14-30: expected java.text.ParseException to be thrown, but nothing was thrown

[ERROR] com.google.gson.internal.bind.util.ISO8601UtilsTest.testDateParseInvalidDay  Time elapsed: 0.003 s  <<< FAILURE!
java.lang.AssertionError: 2022-12-33: expected java.text.ParseException to be thrown, but nothing was thrown

[ERROR] com.google.gson.internal.bind.util.ISO8601UtilsTest.testDateParseMidnightSkippedByDefaultTimezone  Time elapsed: 0 s  <<< FAILURE!
java.lang.AssertionError: 2018-11-31: expected java.text.ParseException to be thrown, but nothing was thrown

[ERROR] Failures:
[ERROR]   DefaultDateTypeAdapterTest.testDateDeserializationISO8601NonExistentDate:162 Non-existent date should fail: 2022-14-30
[ERROR]   ISO8601UtilsTest.testDateParseInvalidDay:103->assertParseFails:85 2022-12-33: expected java.text.ParseException to be thrown, but nothing was thrown
[ERROR]   ISO8601UtilsTest.testDateParseInvalidMonth:95->assertParseFails:85 2022-14-30: expected java.text.ParseException to be thrown, but nothing was thrown
[ERROR]   ISO8601UtilsTest.testDateParseMidnightSkippedByDefaultTimezone:139->assertParseFails:85 2018-11-31: expected java.text.ParseException to be thrown, but nothing was thrown
[ERROR] Tests run: 24, Failures: 4, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.0.0-M7:test (default-test) on project gson: There are test failures.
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
These failures are all the issue's bug; the valid-date cases already pass. Next is the fix.
~~~

#### 10. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java",
 "old": "                Calendar calendar = new GregorianCalendar(year, month - 1, day);\n\n                pos.setIndex(offset);\n                return calendar.getTime();",
 "new": "                // Reject non-existent dates. This is checked in UTC because a non-lenient calendar with the\n                // default timezone would also reject valid dates whose midnight is skipped by daylight saving time\n                Calendar validator = new GregorianCalendar(TIMEZONE_UTC);\n                validator.clear();\n                validator.setLenient(false);\n                validator.set(year, month - 1, day);\n                validator.getTime(); // throws IllegalArgumentException if the date does not exist\n\n                Calendar calendar = new GregorianCalendar(year, month - 1, day);\n\n                pos.setIndex(offset);\n                return calendar.getTime();"
}
~~~

**Result 10**

~~~
Edited gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java",
 "old": "     * @throws ParseException if the date is not in the appropriate format\n",
 "new": "     * @throws ParseException if the date is not in the appropriate format or does not exist (for example 2022-14-30)\n"
}
~~~

**Result 11**

~~~
Edited gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && mvn -o -pl gson -am -DfailIfNoTests=false test 2>&1 | grep -v \"^\\s*at \" | grep -E \"ERROR|Tests run:|BUILD\" | tail -30; git status --short",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 30.1s
[INFO] Tests run: 44, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s - in com.google.gson.functional.ObjectTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.ExposeFieldsTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s - in com.google.gson.functional.SecurityTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.functional.FieldExclusionTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.functional.MapAsArrayTypeAdapterTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.functional.ReusedTypeVariablesFullyResolveTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.functional.InternationalizationTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 s - in com.google.gson.functional.PrettyPrintingTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s - in com.google.gson.functional.TypeVariableTest
[INFO] Tests run: 29, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.052 s - in com.google.gson.functional.CollectionTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.functional.MoreSpecificTypeSerializationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s - in com.google.gson.functional.TreeTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.functional.CustomSerializerTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s - in com.google.gson.functional.JavaUtilConcurrentAtomicTest
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s - in com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.functional.UncategorizedTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.functional.EnumWithObfuscatedTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s - in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.081 s - in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s - in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s - in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 s - in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.088 s - in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.google.gson.CommentsTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1118, Failures: 0, Errors: 0, Skipped: 1
[INFO] BUILD SUCCESS
 M gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java
 M gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java
 M gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java

~~~

**Assistant**

~~~
`ISO8601Utils.parse()` now rejects dates that don't exist, such as `2022-14-30` and `2022-12-33`. The full `gson` module test suite passes, including the new tests.

**Cause:** only strings with a date and no time or time zone were affected. That path used a lenient calendar, which rolled the surplus into the next month or year. Strings with a time zone were already checked strictly.

**Fix (`ISO8601Utils.java`):** the date-only path now checks that the date exists before building the result. I run that check in UTC, because a strict check in the default time zone would also reject some real dates. For example, midnight on 2018-11-04 was skipped by daylight saving in São Paulo. Valid dates still give the same result as before.

**What callers will see:**
- **Exception type:** the exception is `ParseException`, not the `IllegalArgumentException` the issue suggested. It is what the method already declares and throws for other bad input, and the `IllegalArgumentException` is kept as its cause.
- **Through `Gson`:** default date deserialization now throws `JsonSyntaxException` for these strings.
- **Year `0000` and skipped 1582 dates:** date-only strings with year `0000`, or in the days dropped in the October 1582 switch to the Gregorian calendar, should now be rejected too, as they are for strings with a time zone. I didn't add tests for these.

**Tests:** I added cases for the issue's examples, other invalid months and days (including 29 February in a non-leap year), and the compact `yyyyMMdd` form. They also cover strings with a time zone, valid boundary dates, the daylight saving case and the `Gson` date adapter.
~~~

Session completed.
