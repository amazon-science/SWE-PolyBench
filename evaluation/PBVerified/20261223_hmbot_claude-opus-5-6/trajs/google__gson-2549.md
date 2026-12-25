# google__gson-2549

Local evaluation result: resolved.

Submitted patch SHA-256: `b148844c49d6bb5b3c4ee76c4d5139d43fddcf8fc4b4bb1c74e3e334d4bfa388`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rln "DateFormat" --include=*.java . ; grep -rn "\.parse(" --include=*.java gson/src/main extras/src/main | grep -iv jsonparser; cat gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java
~~~

**Result 1**

~~~
exit code 1, 0.3s
54719323 Bump com.diffplug.spotless:spotless-maven-plugin from 2.41.0 to 2.41.1 (#2566)
e549b882 Bump org.apache.maven.plugins:maven-javadoc-plugin from 3.6.2 to 3.6.3 (#2562)
48a53449 Bump com.guardsquare:proguard-core from 9.1.0 to 9.1.1 (#2560)
./metrics/src/main/java/com/google/gson/metrics/ParseBenchmark.java
./gson/src/main/java/com/google/gson/Gson.java
./gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java
./gson/src/main/java/com/google/gson/internal/bind/util/ISO8601Utils.java
./gson/src/main/java/com/google/gson/internal/PreJava9DateFormatProvider.java
./gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java
./gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java
./gson/src/main/java/com/google/gson/GsonBuilder.java
./gson/src/test/java/com/google/gson/GsonBuilderTest.java
./gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java
./gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java
./gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java
./gson/src/test/java/com/google/gson/GsonTest.java
./gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java
./extras/src/test/java/com/google/gson/typeadapters/UtcDateTypeAdapterTest.java
gson/src/main/java/com/google/gson/JsonStreamParser.java:89:      return Streams.parse(parser);
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java:191:          return dateFormat.parse(s);
gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java:199:      return ISO8601Utils.parse(s, new ParsePosition(0));
gson/src/main/java/com/google/gson/internal/bind/TreeTypeAdapter.java:91:    JsonElement value = Streams.parse(in);
gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java:65:        Date date = format.parse(s);
gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java:65:        utilDate = format.parse(s);
extras/src/main/java/com/google/gson/typeadapters/UtcDateTypeAdapter.java:54:          // Instead of using iso8601Format.parse(value), we use Jackson's date parsing
cat: gson/src/main/java/com/google/gson/internal/bind/DateTypeAdapter.java: No such file or directory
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

package com.google.gson.internal.bind;

import com.google.gson.Gson;
import com.google.gson.JsonSyntaxException;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.internal.JavaVersion;
import com.google.gson.internal.PreJava9DateFormatProvider;
import com.google.gson.internal.bind.util.ISO8601Utils;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonToken;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.ParsePosition;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;
import java.util.Locale;
import java.util.Objects;
import java.util.TimeZone;

/**
 * This type adapter supports subclasses of date by defining a {@link
 * DefaultDateTypeAdapter.DateType} and then using its {@code createAdapterFactory} methods.
 *
 * <p><b>Important:</b> Instances of this class (or rather the {@link SimpleDateFormat} they use)
 * capture the current default {@link Locale} and {@link TimeZone} when they are created. Therefore
 * avoid storing factories obtained from {@link DateType} in {@code static} fields, since they only
 * create a single adapter instance and its behavior would then depend on when Gson classes are
 * loaded first, and which default {@code Locale} and {@code TimeZone} was used at that point.
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public final class DefaultDateTypeAdapter<T extends Date> extends TypeAdapter<T> {
  private static final String SIMPLE_NAME = "DefaultDateTypeAdapter";

  /** Factory for {@link Date} adapters which use {@link DateFormat#DEFAULT} as style. */
  public static final TypeAdapterFactory DEFAULT_STYLE_FACTORY =
      // Because SimpleDateFormat captures the default TimeZone when it was created, let the factory
      // always create new DefaultDateTypeAdapter instances (which are then cached by the Gson
      // instances) instead of having a single static DefaultDateTypeAdapter instance
      // Otherwise the behavior would depend on when an application first loads Gson classes and
      // which default TimeZone is set at that point, which would be quite brittle
      new TypeAdapterFactory() {
        @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
        @Override
        public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
          return typeToken.getRawType() == Date.class
              ? (TypeAdapter<T>)
                  new DefaultDateTypeAdapter<>(
                      DateType.DATE, DateFormat.DEFAULT, DateFormat.DEFAULT)
              : null;
        }

        @Override
        public String toString() {
          return "DefaultDateTypeAdapter#DEFAULT_STYLE_FACTORY";
        }
      };

  public abstract static class DateType<T extends Date> {
    public static final DateType<Date> DATE =
        new DateType<Date>(Date.class) {
          @Override
          protected Date deserialize(Date date) {
            return date;
          }
        };

    private final Class<T> dateClass;

    protected DateType(Class<T> dateClass) {
      this.dateClass = dateClass;
    }

    protected abstract T deserialize(Date date);

    private TypeAdapterFactory createFactory(DefaultDateTypeAdapter<T> adapter) {
      return TypeAdapters.newFactory(dateClass, adapter);
    }

    public final TypeAdapterFactory createAdapterFactory(String datePattern) {
      return createFactory(new DefaultDateTypeAdapter<>(this, datePattern));
    }

    public final TypeAdapterFactory createAdapterFactory(int style) {
      return createFactory(new DefaultDateTypeAdapter<>(this, style));
    }

    public final TypeAdapterFactory createAdapterFactory(int dateStyle, int timeStyle) {
      return createFactory(new DefaultDateTypeAdapter<>(this, dateStyle, timeStyle));
    }

    public final TypeAdapterFactory createDefaultsAdapterFactory() {
      return createFactory(
          new DefaultDateTypeAdapter<>(this, DateFormat.DEFAULT, DateFormat.DEFAULT));
    }
  }

  private final DateType<T> dateType;

  /**
   * List of 1 or more different date formats used for de-serialization attempts. The first of them
   * is used for serialization as well.
   */
  private final List<DateFormat> dateFormats = new ArrayList<>();

  private DefaultDateTypeAdapter(DateType<T> dateType, String datePattern) {
    this.dateType = Objects.requireNonNull(dateType);
    dateFormats.add(new SimpleDateFormat(datePattern, Locale.US));
    if (!Locale.getDefault().equals(Locale.US)) {
      dateFormats.add(new SimpleDateFormat(datePattern));
    }
  }

  private DefaultDateTypeAdapter(DateType<T> dateType, int style) {
    this.dateType = Objects.requireNonNull(dateType);
    dateFormats.add(DateFormat.getDateInstance(style, Locale.US));
    if (!Locale.getDefault().equals(Locale.US)) {
      dateFormats.add(DateFormat.getDateInstance(style));
    }
    if (JavaVersion.isJava9OrLater()) {
      dateFormats.add(PreJava9DateFormatProvider.getUSDateFormat(style));
    }
  }

  private DefaultDateTypeAdapter(DateType<T> dateType, int dateStyle, int timeStyle) {
    this.dateType = Objects.requireNonNull(dateType);
    dateFormats.add(DateFormat.getDateTimeInstance(dateStyle, timeStyle, Locale.US));
    if (!Locale.getDefault().equals(Locale.US)) {
      dateFormats.add(DateFormat.getDateTimeInstance(dateStyle, timeStyle));
    }
    if (JavaVersion.isJava9OrLater()) {
      dateFormats.add(PreJava9DateFormatProvider.getUSDateTimeFormat(dateStyle, timeStyle));
    }
  }

  @Override
  public void write(JsonWriter out, Date value) throws IOException {
    if (value == null) {
      out.nullValue();
      return;
    }

    DateFormat dateFormat = dateFormats.get(0);
    String dateFormatAsString;
    // Needs to be synchronized since JDK DateFormat classes are not thread-safe
    synchronized (dateFormats) {
      dateFormatAsString = dateFormat.format(value);
    }
    out.value(dateFormatAsString);
  }

  @Override
  public T read(JsonReader in) throws IOException {
    if (in.peek() == JsonToken.NULL) {
      in.nextNull();
      return null;
    }
    Date date = deserializeToDate(in);
    return dateType.deserialize(date);
  }

  private Date deserializeToDate(JsonReader in) throws IOException {
    String s = in.nextString();
    // Needs to be synchronized since JDK DateFormat classes are not thread-safe
    synchronized (dateFormats) {
      for (DateFormat dateFormat : dateFormats) {
        try {
          return dateFormat.parse(s);
        } catch (ParseException ignored) {
          // OK: try the next format
        }
      }
    }

    try {
      return ISO8601Utils.parse(s, new ParsePosition(0));
    } catch (ParseException e) {
      throw new JsonSyntaxException(
          "Failed parsing '" + s + "' as Date; at path " + in.getPreviousPath(), e);
    }
  }

  @Override
  public String toString() {
    DateFormat defaultFormat = dateFormats.get(0);
    if (defaultFormat instanceof SimpleDateFormat) {
      return SIMPLE_NAME + '(' + ((SimpleDateFormat) defaultFormat).toPattern() + ')';
    } else {
      return SIMPLE_NAME + '(' + defaultFormat.getClass().getSimpleName() + ')';
    }
  }
}

~~~

#### 2. bash

~~~
cd /testbed; cat gson/src/main/java/com/google/gson/internal/sql/Sql*TypeAdapter.java | grep -v '^import\|^ \*'; ls gson/src/test/java/com/google/gson/internal/sql gson/src/test/java/com/google/gson/internal/bind; cat gson/src/test/java/com/google/gson/internal/sql/*.java gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java; grep -n "TimeZone\|DateFormat" -r gson/src/test/java
~~~

**Result 2**

~~~
exit code 0, 0.2s
/*

package com.google.gson.internal.sql;


/**
@SuppressWarnings("JavaUtilDate")
final class SqlDateTypeAdapter extends TypeAdapter<java.sql.Date> {
  static final TypeAdapterFactory FACTORY =
      new TypeAdapterFactory() {
        @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
        @Override
        public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
          return typeToken.getRawType() == java.sql.Date.class
              ? (TypeAdapter<T>) new SqlDateTypeAdapter()
              : null;
        }
      };

  private final DateFormat format = new SimpleDateFormat("MMM d, yyyy");

  private SqlDateTypeAdapter() {}

  @Override
  public java.sql.Date read(JsonReader in) throws IOException {
    if (in.peek() == JsonToken.NULL) {
      in.nextNull();
      return null;
    }
    String s = in.nextString();
    try {
      Date utilDate;
      synchronized (this) {
        utilDate = format.parse(s);
      }
      return new java.sql.Date(utilDate.getTime());
    } catch (ParseException e) {
      throw new JsonSyntaxException(
          "Failed parsing '" + s + "' as SQL Date; at path " + in.getPreviousPath(), e);
    }
  }

  @Override
  public void write(JsonWriter out, java.sql.Date value) throws IOException {
    if (value == null) {
      out.nullValue();
      return;
    }
    String dateString;
    synchronized (this) {
      dateString = format.format(value);
    }
    out.value(dateString);
  }
}
/*

package com.google.gson.internal.sql;


/**
@SuppressWarnings("JavaUtilDate")
final class SqlTimeTypeAdapter extends TypeAdapter<Time> {
  static final TypeAdapterFactory FACTORY =
      new TypeAdapterFactory() {
        @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
        @Override
        public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
          return typeToken.getRawType() == Time.class
              ? (TypeAdapter<T>) new SqlTimeTypeAdapter()
              : null;
        }
      };

  private final DateFormat format = new SimpleDateFormat("hh:mm:ss a");

  private SqlTimeTypeAdapter() {}

  @Override
  public Time read(JsonReader in) throws IOException {
    if (in.peek() == JsonToken.NULL) {
      in.nextNull();
      return null;
    }
    String s = in.nextString();
    try {
      synchronized (this) {
        Date date = format.parse(s);
        return new Time(date.getTime());
      }
    } catch (ParseException e) {
      throw new JsonSyntaxException(
          "Failed parsing '" + s + "' as SQL Time; at path " + in.getPreviousPath(), e);
    }
  }

  @Override
  public void write(JsonWriter out, Time value) throws IOException {
    if (value == null) {
      out.nullValue();
      return;
    }
    String timeString;
    synchronized (this) {
      timeString = format.format(value);
    }
    out.value(timeString);
  }
}
/*

package com.google.gson.internal.sql;


@SuppressWarnings("JavaUtilDate")
class SqlTimestampTypeAdapter extends TypeAdapter<Timestamp> {
  static final TypeAdapterFactory FACTORY =
      new TypeAdapterFactory() {
        @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
        @Override
        public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
          if (typeToken.getRawType() == Timestamp.class) {
            final TypeAdapter<Date> dateTypeAdapter = gson.getAdapter(Date.class);
            return (TypeAdapter<T>) new SqlTimestampTypeAdapter(dateTypeAdapter);
          } else {
            return null;
          }
        }
      };

  private final TypeAdapter<Date> dateTypeAdapter;

  private SqlTimestampTypeAdapter(TypeAdapter<Date> dateTypeAdapter) {
    this.dateTypeAdapter = dateTypeAdapter;
  }

  @Override
  public Timestamp read(JsonReader in) throws IOException {
    Date date = dateTypeAdapter.read(in);
    return date != null ? new Timestamp(date.getTime()) : null;
  }

  @Override
  public void write(JsonWriter out, Timestamp value) throws IOException {
    dateTypeAdapter.write(out, value);
  }
}
gson/src/test/java/com/google/gson/internal/bind:
DefaultDateTypeAdapterTest.java
Java17ReflectiveTypeAdapterFactoryTest.java
JsonElementReaderTest.java
JsonTreeReaderTest.java
JsonTreeWriterTest.java
RecursiveTypesResolveTest.java
util

gson/src/test/java/com/google/gson/internal/sql:
SqlTypesGsonTest.java
SqlTypesSupportTest.java
/*
 * Copyright (C) 2020 Google Inc.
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

package com.google.gson.internal.sql;

import static com.google.common.truth.Truth.assertThat;

import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.google.gson.functional.DefaultTypeAdaptersTest;
import java.sql.Date;
import java.sql.Time;
import java.sql.Timestamp;
import java.util.Locale;
import java.util.TimeZone;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;

public class SqlTypesGsonTest {
  private Gson gson;
  private TimeZone oldTimeZone;
  private Locale oldLocale;

  @Before
  public void setUp() throws Exception {
    this.oldTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
    this.oldLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
    gson = new Gson();
  }

  @After
  public void tearDown() throws Exception {
    TimeZone.setDefault(oldTimeZone);
    Locale.setDefault(oldLocale);
  }

  @Test
  public void testNu
...[20547 characters omitted]...
st/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:106:          DateType.DATE.createAdapterFactory(DateFormat.LONG));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:108:          DateFormat.getDateTimeInstance(DateFormat.SHORT, DateFormat.SHORT).format(date),
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:109:          DateType.DATE.createAdapterFactory(DateFormat.SHORT, DateFormat.SHORT));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:111:          DateFormat.getDateTimeInstance(DateFormat.MEDIUM, DateFormat.MEDIUM).format(date),
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:112:          DateType.DATE.createAdapterFactory(DateFormat.MEDIUM, DateFormat.MEDIUM));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:114:          DateFormat.getDateTimeInstance(DateFormat.LONG, DateFormat.LONG).format(date),
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:115:          DateType.DATE.createAdapterFactory(DateFormat.LONG, DateFormat.LONG));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:117:          DateFormat.getDateTimeInstance(DateFormat.FULL, DateFormat.FULL).format(date),
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:118:          DateType.DATE.createAdapterFactory(DateFormat.FULL, DateFormat.FULL));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:120:      TimeZone.setDefault(defaultTimeZone);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:127:    TimeZone defaultTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:128:    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:133:      assertParsed("1/1/70", DateType.DATE.createAdapterFactory(DateFormat.SHORT));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:134:      assertParsed("Jan 1, 1970", DateType.DATE.createAdapterFactory(DateFormat.MEDIUM));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:135:      assertParsed("January 1, 1970", DateType.DATE.createAdapterFactory(DateFormat.LONG));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:137:          "1/1/70 0:00 AM", DateType.DATE.createAdapterFactory(DateFormat.SHORT, DateFormat.SHORT));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:140:          DateType.DATE.createAdapterFactory(DateFormat.MEDIUM, DateFormat.MEDIUM));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:143:          DateType.DATE.createAdapterFactory(DateFormat.LONG, DateFormat.LONG));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:146:          DateType.DATE.createAdapterFactory(DateFormat.FULL, DateFormat.FULL));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:148:      TimeZone.setDefault(defaultTimeZone);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:155:    TimeZone defaultTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:156:    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:163:      TimeZone.setDefault(defaultTimeZone);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:180:    int dateStyle = DateFormat.LONG;
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:182:    DateFormat formatter = DateFormat.getDateInstance(dateStyle, Locale.US);
gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java:193:    DateFormat formatter = new SimpleDateFormat(pattern);
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:29:import java.util.TimeZone;
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:34:  private static TimeZone utcTimeZone() {
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:35:    return TimeZone.getTimeZone("UTC");
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:39:    TimeZone utc = utcTimeZone();
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:47:  public void testDateFormatString() {
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:48:    GregorianCalendar calendar = new GregorianCalendar(utcTimeZone(), Locale.US);
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:60:  public void testDateFormatWithMilliseconds() {
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:70:  public void testDateFormatWithTimezone() {
gson/src/test/java/com/google/gson/internal/bind/util/ISO8601UtilsTest.java:73:    String dateStr = ISO8601Utils.format(date, true, TimeZone.getTimeZone("Brazil/East"));
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:28:import java.util.TimeZone;
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:35:  private TimeZone oldTimeZone;
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:40:    this.oldTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:41:    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:49:    TimeZone.setDefault(oldTimeZone);
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:81:    TimeZone defaultTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:82:    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:87:      Gson gson = new GsonBuilder().setDateFormat("yyyy-MM-dd").create();
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:92:      TimeZone.setDefault(defaultTimeZone);
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:132:    TimeZone defaultTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:133:    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:138:      Gson gson = new GsonBuilder().setDateFormat("yyyy-MM-dd").create();
gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java:143:      TimeZone.setDefault(defaultTimeZone);
gson/src/test/java/com/google/gson/GsonTest.java:33:import java.text.DateFormat;
gson/src/test/java/com/google/gson/GsonTest.java:86:            DateFormat.DEFAULT,
gson/src/test/java/com/google/gson/GsonTest.java:87:            DateFormat.DEFAULT,
gson/src/test/java/com/google/gson/GsonTest.java:118:            DateFormat.DEFAULT,
gson/src/test/java/com/google/gson/GsonTest.java:119:            DateFormat.DEFAULT,
gson/src/test/java/com/google/gson/functional/ObjectTest.java:51:import java.util.TimeZone;
gson/src/test/java/com/google/gson/functional/ObjectTest.java:64:  private TimeZone oldTimeZone;
gson/src/test/java/com/google/gson/functional/ObjectTest.java:71:    oldTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/functional/ObjectTest.java:72:    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
gson/src/test/java/com/google/gson/functional/ObjectTest.java:79:    TimeZone.setDefault(oldTimeZone);
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:44:import java.text.DateFormat;
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:56:import java.util.TimeZone;
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:73:  private TimeZone oldTimeZone;
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:78:    this.oldTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:79:    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:87:    TimeZone.setDefault(oldTimeZone);
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:497:    int style = DateFormat.SHORT;
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:499:    String expectedFormatted = DateFormat.getDateTimeInstance(style, style, Locale.US).format(date);
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:501:    Gson gson = new GsonBuilder().setDateFormat(style, style).create();
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:511:    Gson gson = new GsonBuilder().setDateFormat(DateFormat.FULL).setDateFormat(pattern).create();
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:521:    Gson gson = new GsonBuilder().setDateFormat(DateFormat.FULL).setDateFormat(pattern).create();
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:535:            .setDateFormat(pattern)
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:557:    TimeZone defaultTimeZone = TimeZone.getDefault();
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:558:    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:562:      Gson gson = new GsonBuilder().setDateFormat("yyyy-MM-dd").create();
gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java:569:      TimeZone.setDefault(defaultTimeZone);

~~~

#### 3. bash

~~~
cd /testbed; sed -n 15,60p gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java; sed -n 120,275p gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java; echo =======; sed -n 490,575p gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java
~~~

**Result 3**

~~~
exit code 0, 0.2s
 */

package com.google.gson.internal.bind;

import static com.google.common.truth.Truth.assertThat;
import static com.google.common.truth.Truth.assertWithMessage;
import static org.junit.Assert.fail;

import com.google.gson.Gson;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.internal.bind.DefaultDateTypeAdapter.DateType;
import com.google.gson.reflect.TypeToken;
import java.io.IOException;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;
import java.util.TimeZone;
import org.junit.Test;

/**
 * A simple unit test for the {@link DefaultDateTypeAdapter} class.
 *
 * @author Joel Leitch
 */
@SuppressWarnings("JavaUtilDate")
public class DefaultDateTypeAdapterTest {

  @Test
  public void testFormattingInEnUs() {
    assertFormattingAlwaysEmitsUsLocale(Locale.US);
  }

  @Test
  public void testFormattingInFr() {
    assertFormattingAlwaysEmitsUsLocale(Locale.FRANCE);
  }

  private void assertFormattingAlwaysEmitsUsLocale(Locale locale) {
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(locale);
    try {
      // The patterns here attempt to accommodate minor date-time formatting differences between JDK
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  @Test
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
      assertParsed(
          "1/1/70 0:00 AM", DateType.DATE.createAdapterFactory(DateFormat.SHORT, DateFormat.SHORT));
      assertParsed(
          "Jan 1, 1970 0:00:00 AM",
          DateType.DATE.createAdapterFactory(DateFormat.MEDIUM, DateFormat.MEDIUM));
      assertParsed(
          "January 1, 1970 0:00:00 AM UTC",
          DateType.DATE.createAdapterFactory(DateFormat.LONG, DateFormat.LONG));
      assertParsed(
          "Thursday, January 1, 1970 0:00:00 AM UTC",
          DateType.DATE.createAdapterFactory(DateFormat.FULL, DateFormat.FULL));
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  @Test
  public void testFormatUsesDefaultTimezone() throws Exception {
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("America/Los_Angeles"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
    try {
      assertFormatted("Dec 31, 1969,? 4:00:00\\hPM", DateType.DATE.createDefaultsAdapterFactory());
      assertParsed("Dec 31, 1969 4:00:00 PM", DateType.DATE.createDefaultsAdapterFactory());
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  @Test
  public void testDateDeserializationISO8601() throws Exception {
    TypeAdapterFactory adapterFactory = DateType.DATE.createDefaultsAdapterFactory();
    assertParsed("1970-01-01T00:00:00.000Z", adapterFactory);
    assertParsed("1970-01-01T00:00Z", adapterFactory);
    assertParsed("1970-01-01T00:00:00+00:00", adapterFactory);
    assertParsed("1970-01-01T01:00:00+01:00", adapterFactory);
    assertParsed("1970-01-01T01:00:00+01", adapterFactory);
  }

  @Test
  public void testDateSerialization() {
    int dateStyle = DateFormat.LONG;
    TypeAdapter<Date> dateTypeAdapter = dateAdapter(DateType.DATE.createAdapterFactory(dateStyle));
    DateFormat formatter = DateFormat.getDateInstance(dateStyle, Locale.US);
    Date currentDate = new Date();

    String dateString = dateTypeAdapter.toJson(currentDate);
    assertThat(dateString).isEqualTo(toLiteral(formatter.format(currentDate)));
  }

  @Test
  public void testDatePattern() {
    String pattern = "yyyy-MM-dd";
    TypeAdapter<Date> dateTypeAdapter = dateAdapter(DateType.DATE.createAdapterFactory(pattern));
    DateFormat formatter = new SimpleDateFormat(pattern);
    Date currentDate = new Date();

    String dateString = dateTypeAdapter.toJson(currentDate);
    assertThat(dateString).isEqualTo(toLiteral(formatter.format(currentDate)));
  }

  @Test
  public void testInvalidDatePattern() {
    try {
      DateType.DATE.createAdapterFactory("I am a bad Date pattern....");
      fail("Invalid date pattern should fail.");
    } catch (IllegalArgumentException expected) {
    }
  }

  @Test
  public void testNullValue() throws Exception {
    TypeAdapter<Date> adapter = dateAdapter(DateType.DATE.createDefaultsAdapterFactory());
    assertThat(adapter.fromJson("null")).isNull();
    assertThat(adapter.toJson(null)).isEqualTo("null");
  }

  @Test
  public void testUnexpectedToken() throws Exception {
    try {
      TypeAdapter<Date> adapter = dateAdapter(DateType.DATE.createDefaultsAdapterFactory());
      adapter.fromJson("{}");
      fail("Unexpected token should fail.");
    } catch (IllegalStateException expected) {
    }
  }

  private static TypeAdapter<Date> dateAdapter(TypeAdapterFactory adapterFactory) {
    TypeAdapter<Date> adapter = adapterFactory.create(new Gson(), TypeToken.get(Date.class));
    assertThat(adapter).isNotNull();
    return adapter;
  }

  private static void assertFormatted(String formattedPattern, TypeAdapterFactory adapterFactory) {
    TypeAdapter<Date> adapter = dateAdapter(adapterFactory);
    String json = adapter.toJson(new Date(0));
    assertThat(json).matches(toLiteral(formattedPattern));
  }

  @SuppressWarnings("UndefinedEquals")
  private static void assertParsed(String date, TypeAdapterFactory adapterFactory)
      throws IOException {
    TypeAdapter<Date> adapter = dateAdapter(adapterFactory);
    assertWithMessage(date).that(adapter.fromJson(toLiteral(date))).isEqualTo(new Date(0));
    assertWithMessage("ISO 8601")
        .that(adapter.fromJson(toLiteral("1970-01-01T00:00:00Z")))
        .isEqualTo(new Date(0));
  }

  private static String toLiteral(String s) {
    return '"' + s + '"';
  }
}
 =======
    assertThat(cal.get(Calendar.HOUR_OF_DAY)).isEqualTo(14);
    assertThat(cal.get(Calendar.MINUTE)).isEqualTo(29);
    assertThat(cal.get(Calendar.SECOND)).isEqualTo(23);
  }

  @Test
  public void testDateSerializationWithStyle() {
    int style = DateFormat.SHORT;
    Date date = new Date(0);
    String expectedFormatted = DateFormat.getDateTimeInstance(style, style, Locale.US).format(date);

    Gson gson = new GsonBuilder().setDateFormat(style, style).create();
    String json = gson.toJson(date);
    assertThat(json).isEqualTo("\"" + expectedFormatted + "\"");
    // Verify that custom style is not equal to default style
    assertThat(json).isNotEqualTo(new Gson().toJson(date));
  }

  @Test
  public void testDateSerializationWithPattern() {
    String pattern = "yyyy-MM-dd";
    Gson gson = new GsonBuilder().setDateFormat(DateFormat.FULL).setDateFormat(pattern).create();
    Date now = new Date(1315806903103L);
    String json = gson.toJson(now);
    assertThat(json).isEqualTo("\"2011-09-11\"");
  }

  @SuppressWarnings("deprecation")
  @Test
  public void testDateDeserializationWithPattern() {
    String pattern = "yyyy-MM-dd";
    Gson gson = new GsonBuilder().setDateFormat(DateFormat.FULL).setDateFormat(pattern).create();
    Date now = new Date(1315806903103L);
    String json = gson.toJson(now);
    Date extracted = gson.fromJson(json, Date.class);
    assertThat(extracted.getYear()).isEqualTo(now.getYear());
    assertThat(extracted.getMonth()).isEqualTo(now.getMonth());
    assertThat(extracted.getDay()).isEqualTo(now.getDay());
  }

  @Test
  public void testDateSerializationWithPatternNotOverridenByTypeAdapter() {
    String pattern = "yyyy-MM-dd";
    Gson gson =
        new GsonBuilder()
            .setDateFormat(pattern)
            .registerTypeAdapter(
                Date.class,
                new JsonDeserializer<Date>() {
                  @Override
                  public Date deserialize(
                      JsonElement json, Type typeOfT, JsonDeserializationContext context)
                      throws JsonParseException {
                    return new Date(1315806903103L);
                  }
                })
            .create();

    Date now = new Date(1315806903103L);
    String json = gson.toJson(now);
    assertThat(json).isEqualTo("\"2011-09-11\"");
  }

  // http://code.google.com/p/google-gson/issues/detail?id=230
  @Test
  public void testDateSerializationInCollection() {
    Type listOfDates = new TypeToken<List<Date>>() {}.getType();
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
    try {
      Gson gson = new GsonBuilder().setDateFormat("yyyy-MM-dd").create();
      List<Date> dates = Arrays.asList(new Date(0));
      String json = gson.toJson(dates, listOfDates);
      assertThat(json).isEqualTo("[\"1970-01-01\"]");
      assertThat(gson.<List<Date>>fromJson("[\"1970-01-01\"]", listOfDates).get(0).getTime())
          .isEqualTo(0L);
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  @Test
  public void testJsonPrimitiveSerialization() {

~~~

#### 4. bash

~~~
cd /testbed; sed -n 75,150p gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java; echo =====; sed -n 17,95p gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java; echo ====; sed -n 17,90p gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java; git log --oneline -6 -- gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java
~~~

**Result 4**

~~~
exit code 0, 0.2s
    DefaultTypeAdaptersTest.assertEqualsDate(extracted, 2009, 11, 3);
  }

  // http://code.google.com/p/google-gson/issues/detail?id=230
  @Test
  public void testSqlDateSerialization() throws Exception {
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
    try {
      java.sql.Date sqlDate = new java.sql.Date(0L);
      Gson gson = new GsonBuilder().setDateFormat("yyyy-MM-dd").create();
      String json = gson.toJson(sqlDate, Timestamp.class);
      assertThat(json).isEqualTo("\"1970-01-01\"");
      assertThat(gson.fromJson("\"1970-01-01\"", java.sql.Date.class).getTime()).isEqualTo(0);
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }

  @Test
  public void testDefaultSqlTimeSerialization() {
    Time now = new Time(1259875082000L);
    String json = gson.toJson(now);
    assertThat(json).isEqualTo("\"01:18:02 PM\"");
  }

  @Test
  public void testDefaultSqlTimeDeserialization() {
    String json = "'1:18:02 PM'";
    Time extracted = gson.fromJson(json, Time.class);
    DefaultTypeAdaptersTest.assertEqualsTime(extracted, 13, 18, 2);
  }

  @Test
  public void testDefaultSqlTimestampSerialization() {
    Timestamp now = new java.sql.Timestamp(1259875082000L);
    String json = gson.toJson(now);
    // The exact format of the serialized date-time string depends on the JDK version. The pattern
    // here allows for an optional comma after the date, and what might be U+202F (Narrow No-Break
    // Space) before "PM".
    assertThat(json).matches("\"Dec 3, 2009,? 1:18:02\\hPM\"");
  }

  @Test
  public void testDefaultSqlTimestampDeserialization() {
    String json = "'Dec 3, 2009 1:18:02 PM'";
    Timestamp extracted = gson.fromJson(json, Timestamp.class);
    DefaultTypeAdaptersTest.assertEqualsDate(extracted, 2009, 11, 3);
    DefaultTypeAdaptersTest.assertEqualsTime(extracted, 13, 18, 2);
  }

  // http://code.google.com/p/google-gson/issues/detail?id=230
  @Test
  public void testTimestampSerialization() throws Exception {
    TimeZone defaultTimeZone = TimeZone.getDefault();
    TimeZone.setDefault(TimeZone.getTimeZone("UTC"));
    Locale defaultLocale = Locale.getDefault();
    Locale.setDefault(Locale.US);
    try {
      Timestamp timestamp = new Timestamp(0L);
      Gson gson = new GsonBuilder().setDateFormat("yyyy-MM-dd").create();
      String json = gson.toJson(timestamp, Timestamp.class);
      assertThat(json).isEqualTo("\"1970-01-01\"");
      assertThat(gson.fromJson("\"1970-01-01\"", Timestamp.class).getTime()).isEqualTo(0);
    } finally {
      TimeZone.setDefault(defaultTimeZone);
      Locale.setDefault(defaultLocale);
    }
  }
}
=====
package com.google.gson.internal.sql;

import com.google.gson.Gson;
import com.google.gson.JsonSyntaxException;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonToken;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

/**
 * Adapter for java.sql.Date. Although this class appears stateless, it is not. DateFormat captures
 * its time zone and locale when it is created, which gives this class state. DateFormat isn't
 * thread safe either, so this class has to synchronize its read and write methods.
 */
@SuppressWarnings("JavaUtilDate")
final class SqlDateTypeAdapter extends TypeAdapter<java.sql.Date> {
  static final TypeAdapterFactory FACTORY =
      new TypeAdapterFactory() {
        @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
        @Override
        public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
          return typeToken.getRawType() == java.sql.Date.class
              ? (TypeAdapter<T>) new SqlDateTypeAdapter()
              : null;
        }
      };

  private final DateFormat format = new SimpleDateFormat("MMM d, yyyy");

  private SqlDateTypeAdapter() {}

  @Override
  public java.sql.Date read(JsonReader in) throws IOException {
    if (in.peek() == JsonToken.NULL) {
      in.nextNull();
      return null;
    }
    String s = in.nextString();
    try {
      Date utilDate;
      synchronized (this) {
        utilDate = format.parse(s);
      }
      return new java.sql.Date(utilDate.getTime());
    } catch (ParseException e) {
      throw new JsonSyntaxException(
          "Failed parsing '" + s + "' as SQL Date; at path " + in.getPreviousPath(), e);
    }
  }

  @Override
  public void write(JsonWriter out, java.sql.Date value) throws IOException {
    if (value == null) {
      out.nullValue();
      return;
    }
    String dateString;
    synchronized (this) {
      dateString = format.format(value);
    }
    out.value(dateString);
  }
}
====
package com.google.gson.internal.sql;

import com.google.gson.Gson;
import com.google.gson.JsonSyntaxException;
import com.google.gson.TypeAdapter;
import com.google.gson.TypeAdapterFactory;
import com.google.gson.reflect.TypeToken;
import com.google.gson.stream.JsonReader;
import com.google.gson.stream.JsonToken;
import com.google.gson.stream.JsonWriter;
import java.io.IOException;
import java.sql.Time;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

/**
 * Adapter for java.sql.Time. Although this class appears stateless, it is not. DateFormat captures
 * its time zone and locale when it is created, which gives this class state. DateFormat isn't
 * thread safe either, so this class has to synchronize its read and write methods.
 */
@SuppressWarnings("JavaUtilDate")
final class SqlTimeTypeAdapter extends TypeAdapter<Time> {
  static final TypeAdapterFactory FACTORY =
      new TypeAdapterFactory() {
        @SuppressWarnings("unchecked") // we use a runtime check to make sure the 'T's equal
        @Override
        public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
          return typeToken.getRawType() == Time.class
              ? (TypeAdapter<T>) new SqlTimeTypeAdapter()
              : null;
        }
      };

  private final DateFormat format = new SimpleDateFormat("hh:mm:ss a");

  private SqlTimeTypeAdapter() {}

  @Override
  public Time read(JsonReader in) throws IOException {
    if (in.peek() == JsonToken.NULL) {
      in.nextNull();
      return null;
    }
    String s = in.nextString();
    try {
      synchronized (this) {
        Date date = format.parse(s);
        return new Time(date.getTime());
      }
    } catch (ParseException e) {
      throw new JsonSyntaxException(
          "Failed parsing '" + s + "' as SQL Time; at path " + in.getPreviousPath(), e);
    }
  }

  @Override
  public void write(JsonWriter out, Time value) throws IOException {
    if (value == null) {
      out.nullValue();
      return;
    }
    String timeString;
    synchronized (this) {
      timeString = format.format(value);
    }
    out.value(timeString);
  }
}
ea4ffde7 Remove `DateTypeAdapter` to avoid code duplication (#2546)
2c94c757 Formats codebase (#2531)
742fd50f Fix error prone warns (#2319)
28affcbd Remove the `final` keyword from `private` method (#2276)
7f77ad4f Replace `$Gson$Preconditions.checkNotNull` with `Objects.requireNonNull` (#2180)
4dda4ec5 Use diamond operator when creating generic instances (#2104)

~~~

**Assistant**

~~~
Tests first: the issue's example, date and time styles, a failed parse that has already read a zone, and the SQL subtypes.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java",
 "old": "  @Test\n  public void testDateSerializationWithPatternNotOverridenByTypeAdapter() {",
 "new": "  /** Deserialization must not affect the time zone used by subsequent serialization. */\n  @Test\n  public void testDateDeserializationWithPatternDoesNotChangeTimeZone() {\n    // Default time zone is reset by tearDown()\n    TimeZone.setDefault(TimeZone.getTimeZone(\"UTC\"));\n    Gson gson = new GsonBuilder().setDateFormat(\"yyyy-MM-dd HH:mm z\").create();\n    Date date = new Date(0);\n    assertThat(gson.toJson(date)).isEqualTo(\"\\\"1970-01-01 00:00 UTC\\\"\");\n\n    Date parsed = gson.fromJson(\"\\\"1970-01-01 00:00 PST\\\"\", Date.class);\n    assertThat(parsed.getTime()).isEqualTo(8 * 60 * 60 * 1000L);\n\n    assertThat(gson.toJson(date)).isEqualTo(\"\\\"1970-01-01 00:00 UTC\\\"\");\n  }\n\n  @Test\n  public void testDateSerializationWithPatternNotOverridenByTypeAdapter() {"
}
~~~

**Result 5**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java",
 "old": "  @Test\n  public void testDateDeserializationISO8601() throws Exception {",
 "new": "  @Test\n  public void testParsingDoesNotChangeTimeZone() throws Exception {\n    TimeZone defaultTimeZone = TimeZone.getDefault();\n    TimeZone.setDefault(TimeZone.getTimeZone(\"UTC\"));\n    Locale defaultLocale = Locale.getDefault();\n    try {\n      for (Locale locale : new Locale[] {Locale.US, Locale.FRANCE}) {\n        Locale.setDefault(locale);\n        assertTimeZoneUnchanged(\n            \"1970-01-01 00:00 PST\", DateType.DATE.createAdapterFactory(\"yyyy-MM-dd HH:mm z\"));\n        assertTimeZoneUnchanged(\n            \"1970-01-01 00:00 -0800\", DateType.DATE.createAdapterFactory(\"yyyy-MM-dd HH:mm Z\"));\n        assertTimeZoneUnchanged(\n            \"1970-01-01 00:00 -08:00\", DateType.DATE.createAdapterFactory(\"yyyy-MM-dd HH:mm XXX\"));\n      }\n    } finally {\n      TimeZone.setDefault(defaultTimeZone);\n      Locale.setDefault(defaultLocale);\n    }\n  }\n\n  @Test\n  public void testParsingWithStyleDoesNotChangeTimeZone() throws Exception {\n    TimeZone defaultTimeZone = TimeZone.getDefault();\n    TimeZone.setDefault(TimeZone.getTimeZone(\"UTC\"));\n    Locale defaultLocale = Locale.getDefault();\n    Locale.setDefault(Locale.US);\n    try {\n      // Obtain the text from the JDK because the exact format depends on the JDK version\n      for (int style : new int[] {DateFormat.LONG, DateFormat.FULL}) {\n        DateFormat formatter = DateFormat.getDateTimeInstance(style, style, Locale.US);\n        formatter.setTimeZone(TimeZone.getTimeZone(\"America/Los_Angeles\"));\n        String date = formatter.format(new Date(8 * 60 * 60 * 1000L));\n        assertTimeZoneUnchanged(date, DateType.DATE.createAdapterFactory(style, style));\n      }\n    } finally {\n      TimeZone.setDefault(defaultTimeZone);\n      Locale.setDefault(defaultLocale);\n    }\n  }\n\n  /** The time zone must also be restored when parsing fails after the time zone has been read. */\n  @Test\n  public void testFailedParsingDoesNotChangeTimeZone() throws Exception {\n    TimeZone defaultTimeZone = TimeZone.getDefault();\n    TimeZone.setDefault(TimeZone.getTimeZone(\"UTC\"));\n    try {\n      TypeAdapter<Date> adapter =\n          dateAdapter(DateType.DATE.createAdapterFactory(\"HH:mm z yyyy-MM-dd\"));\n      String expected = toLiteral(\"00:00 UTC 1970-01-01\");\n      assertThat(adapter.toJson(new Date(0))).isEqualTo(expected);\n\n      try {\n        adapter.fromJson(toLiteral(\"00:00 PST invalid\"));\n        fail(\"Invalid date should fail.\");\n      } catch (JsonSyntaxException e) {\n        assertThat(e)\n            .hasMessageThat()\n            .isEqualTo(\"Failed parsing '00:00 PST invalid' as Date; at path $\");\n      }\n\n      assertThat(adapter.toJson(new Date(0))).isEqualTo(expected);\n    } finally {\n      TimeZone.setDefault(defaultTimeZone);\n    }\n  }\n\n  @Test\n  public void testDateDeserializationISO8601() throws Exception {"
}
~~~

**Result 6**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java",
 "old": "  @SuppressWarnings(\"UndefinedEquals\")\n  private static void assertParsed(",
 "new": "  /** {@code date} must represent 1970-01-01 00:00 in PST. */\n  @SuppressWarnings(\"UndefinedEquals\")\n  private static void assertTimeZoneUnchanged(String date, TypeAdapterFactory adapterFactory)\n      throws IOException {\n    TypeAdapter<Date> adapter = dateAdapter(adapterFactory);\n    String before = adapter.toJson(new Date(0));\n    assertWithMessage(date)\n        .that(adapter.fromJson(toLiteral(date)))\n        .isEqualTo(new Date(8 * 60 * 60 * 1000L));\n    assertWithMessage(date).that(adapter.toJson(new Date(0))).isEqualTo(before);\n  }\n\n  @SuppressWarnings(\"UndefinedEquals\")\n  private static void assertParsed("
}
~~~

**Result 7**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java",
 "old": "import com.google.gson.Gson;\n",
 "new": "import com.google.gson.Gson;\nimport com.google.gson.JsonSyntaxException;\n"
}
~~~

**Result 8**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java",
 "old": "  @Test\n  public void testDefaultSqlTimeSerialization() {",
 "new": "  /** Deserialization must not affect the time zone used by subsequent serialization. */\n  @Test\n  public void testDeserializationWithPatternDoesNotChangeTimeZone() {\n    // Default time zone is reset by tearDown()\n    TimeZone.setDefault(TimeZone.getTimeZone(\"UTC\"));\n    Gson gson = new GsonBuilder().setDateFormat(\"yyyy-MM-dd HH:mm z\").create();\n    String json = \"\\\"1970-01-01 00:00 PST\\\"\";\n    String expected = \"\\\"1970-01-01 00:00 UTC\\\"\";\n    long parsedTime = 8 * 60 * 60 * 1000L;\n\n    assertThat(gson.toJson(new Date(0))).isEqualTo(expected);\n    assertThat(gson.fromJson(json, Date.class).getTime()).isEqualTo(parsedTime);\n    assertThat(gson.toJson(new Date(0))).isEqualTo(expected);\n\n    assertThat(gson.toJson(new Timestamp(0))).isEqualTo(expected);\n    assertThat(gson.fromJson(json, Timestamp.class).getTime()).isEqualTo(parsedTime);\n    assertThat(gson.toJson(new Timestamp(0))).isEqualTo(expected);\n  }\n\n  @Test\n  public void testDefaultSqlTimeSerialization() {"
}
~~~

**Result 9**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson -am -DfailIfNoTests=false test -Dtest='DefaultTypeAdaptersTest,DefaultDateTypeAdapterTest,SqlTypesGsonTest' 2>&1 | tail -60",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 23.6s

[ERROR] com.google.gson.internal.bind.DefaultDateTypeAdapterTest.testParsingDoesNotChangeTimeZone -- Time elapsed: 0.002 s <<< FAILURE!
1970-01-01 00:00 PST
value of: toJson(...)
expected: "1970-01-01 00:00 UTC"
but was : "1969-12-31 16:00 PST"
	at com.google.gson.internal.bind.DefaultDateTypeAdapterTest.assertTimeZoneUnchanged(DefaultDateTypeAdapterTest.java:315)
	at com.google.gson.internal.bind.DefaultDateTypeAdapterTest.testParsingDoesNotChangeTimeZone(DefaultDateTypeAdapterTest.java:177)

[ERROR] com.google.gson.internal.bind.DefaultDateTypeAdapterTest.testFailedParsingDoesNotChangeTimeZone -- Time elapsed: 0.040 s <<< FAILURE!
expected: "00:00 UTC 1970-01-01"
but was : "16:00 PST 1969-12-31"
	at com.google.gson.internal.bind.DefaultDateTypeAdapterTest.testFailedParsingDoesNotChangeTimeZone(DefaultDateTypeAdapterTest.java:230)

[ERROR] Tests run: 10, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.003 s <<< FAILURE! -- in com.google.gson.internal.sql.SqlTypesGsonTest
[ERROR] com.google.gson.internal.sql.SqlTypesGsonTest.testDeserializationWithPatternDoesNotChangeTimeZone -- Time elapsed: 0 s <<< FAILURE!
value of: toJson(...)
expected: "1970-01-01 00:00 UTC"
but was : "1969-12-31 16:00 PST"
	at com.google.gson.internal.sql.SqlTypesGsonTest.testDeserializationWithPatternDoesNotChangeTimeZone(SqlTypesGsonTest.java:109)

[ERROR] Tests run: 59, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.029 s <<< FAILURE! -- in com.google.gson.functional.DefaultTypeAdaptersTest
[ERROR] com.google.gson.functional.DefaultTypeAdaptersTest.testDateDeserializationWithPatternDoesNotChangeTimeZone -- Time elapsed: 0.007 s <<< FAILURE!
value of: toJson(...)
expected: "1970-01-01 00:00 UTC"
but was : "1969-12-31 16:00 PST"
	at com.google.gson.functional.DefaultTypeAdaptersTest.testDateDeserializationWithPatternDoesNotChangeTimeZone(DefaultTypeAdaptersTest.java:542)

[ERROR] Failures:
[ERROR]   DefaultTypeAdaptersTest.testDateDeserializationWithPatternDoesNotChangeTimeZone:542 value of: toJson(...)
expected: "1970-01-01 00:00 UTC"
but was : "1969-12-31 16:00 PST"
[ERROR]   DefaultDateTypeAdapterTest.testFailedParsingDoesNotChangeTimeZone:230 expected: "00:00 UTC 1970-01-01"
but was : "16:00 PST 1969-12-31"
[ERROR]   DefaultDateTypeAdapterTest.testParsingDoesNotChangeTimeZone:177->assertTimeZoneUnchanged:315 1970-01-01 00:00 PST
value of: toJson(...)
expected: "1970-01-01 00:00 UTC"
but was : "1969-12-31 16:00 PST"
[ERROR]   DefaultDateTypeAdapterTest.testParsingWithStyleDoesNotChangeTimeZone:202->assertTimeZoneUnchanged:315 January 1, 1970 at 12:00:00 AM PST
value of: toJson(...)
expected: "January 1, 1970 at 12:00:00 AM UTC"
but was : "December 31, 1969 at 4:00:00 PM PST"
[ERROR]   SqlTypesGsonTest.testDeserializationWithPatternDoesNotChangeTimeZone:109 value of: toJson(...)
expected: "1970-01-01 00:00 UTC"
but was : "1969-12-31 16:00 PST"
[ERROR] Tests run: 83, Failures: 5, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.2:test (default-test) on project gson: There are test failures.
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
All five fail for the issue's reason. I'll fix every `DateFormat.parse` call site.
~~~

#### 11. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java",
 "old": "        try {\n          return dateFormat.parse(s);\n        } catch (ParseException ignored) {\n          // OK: try the next format\n        }",
 "new": "        // Parsing can change the time zone of the format (JDK-6609675); restore it afterwards\n        TimeZone originalTimeZone = dateFormat.getTimeZone();\n        try {\n          return dateFormat.parse(s);\n        } catch (ParseException ignored) {\n          // OK: try the next format\n        } finally {\n          dateFormat.setTimeZone(originalTimeZone);\n        }"
}
~~~

**Result 11**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java",
 "old": "    try {\n      Date utilDate;\n      synchronized (this) {\n        utilDate = format.parse(s);\n      }\n      return new java.sql.Date(utilDate.getTime());\n    } catch (ParseException e) {\n      throw new JsonSyntaxException(\n          \"Failed parsing '\" + s + \"' as SQL Date; at path \" + in.getPreviousPath(), e);\n    }",
 "new": "    synchronized (this) {\n      // Parsing can change the time zone of the format (JDK-6609675); restore it afterwards\n      TimeZone originalTimeZone = format.getTimeZone();\n      try {\n        Date utilDate = format.parse(s);\n        return new java.sql.Date(utilDate.getTime());\n      } catch (ParseException e) {\n        throw new JsonSyntaxException(\n            \"Failed parsing '\" + s + \"' as SQL Date; at path \" + in.getPreviousPath(), e);\n      } finally {\n        format.setTimeZone(originalTimeZone);\n      }\n    }"
}
~~~

**Result 12**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java",
 "old": "import java.util.Date;\n",
 "new": "import java.util.Date;\nimport java.util.TimeZone;\n"
}
~~~

**Result 13**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java",
 "old": "    try {\n      synchronized (this) {\n        Date date = format.parse(s);\n        return new Time(date.getTime());\n      }\n    } catch (ParseException e) {\n      throw new JsonSyntaxException(\n          \"Failed parsing '\" + s + \"' as SQL Time; at path \" + in.getPreviousPath(), e);\n    }",
 "new": "    synchronized (this) {\n      // Parsing can change the time zone of the format (JDK-6609675); restore it afterwards\n      TimeZone originalTimeZone = format.getTimeZone();\n      try {\n        Date date = format.parse(s);\n        return new Time(date.getTime());\n      } catch (ParseException e) {\n        throw new JsonSyntaxException(\n            \"Failed parsing '\" + s + \"' as SQL Time; at path \" + in.getPreviousPath(), e);\n      } finally {\n        format.setTimeZone(originalTimeZone);\n      }\n    }"
}
~~~

**Result 14**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java",
 "old": "import java.util.Date;\n",
 "new": "import java.util.Date;\nimport java.util.TimeZone;\n"
}
~~~

**Result 15**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl gson -am test 2>&1 | grep -E \"Tests run:.*(Fail|Skipped: [0-9]+$)|ERROR|WARN|BUILD\" | tail -30; git status --short",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 30.4s
[WARNING] Tests run: 6, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.003 s -- in com.google.gson.functional.MapAsArrayTypeAdapterTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.google.gson.functional.FormattingStyleTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.functional.ReusedTypeVariablesFullyResolveTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.functional.InternationalizationTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.functional.PrettyPrintingTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.functional.TypeVariableTest
[INFO] Tests run: 29, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.031 s -- in com.google.gson.functional.CollectionTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.google.gson.functional.TypeAdapterRuntimeTypeWrapperTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.google.gson.functional.MoreSpecificTypeSerializationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.google.gson.functional.TreeTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.functional.CustomSerializerTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.functional.JavaUtilConcurrentAtomicTest
[INFO] Tests run: 19, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.functional.UncategorizedTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.google.gson.functional.EnumWithObfuscatedTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.089 s -- in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 59, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.056 s -- in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.JsonObjectAsMapTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.google.gson.JsonArrayAsListTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.google.gson.CommentsTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1332, Failures: 0, Errors: 0, Skipped: 19
[INFO] BUILD SUCCESS
 M gson/src/main/java/com/google/gson/internal/bind/DefaultDateTypeAdapter.java
 M gson/src/main/java/com/google/gson/internal/sql/SqlDateTypeAdapter.java
 M gson/src/main/java/com/google/gson/internal/sql/SqlTimeTypeAdapter.java
 M gson/src/test/java/com/google/gson/functional/DefaultTypeAdaptersTest.java
 M gson/src/test/java/com/google/gson/internal/bind/DefaultDateTypeAdapterTest.java
 M gson/src/test/java/com/google/gson/internal/sql/SqlTypesGsonTest.java

~~~

**Assistant**

~~~
`Gson.fromJson` no longer changes the time zone that later `Gson.toJson` calls use, so the issue's example now prints `1970-01-01 00:00 UTC` both times. The full `gson` module test suite passes.

**Fix:** as the issue suggests, each `DateFormat.parse` call in Gson now saves the format's time zone first and restores it in a `finally` block. This happens inside the existing `synchronized` blocks, so other threads never see the changed zone.
- **`DefaultDateTypeAdapter`:** this is where the reported bug was. It handles `java.util.Date`, and also `java.sql.Date` and `Timestamp` when a date format is configured. The zone is also restored when parsing fails after the zone has already been read.
- **`SqlDateTypeAdapter` and `SqlTimeTypeAdapter`:** I made the same change here as a precaution. Their fixed patterns contain no time zone, so they weren't showing the bug and I added no specific tests for them.

**Tests:** I added five, all of which failed before the fix:
- the issue's example
- patterns using `z`, `Z` and `XXX`, under US and French locales
- the `LONG` and `FULL` date styles
- a parse that fails after reading the zone
- `java.sql.Date` and `Timestamp`

They are in `DefaultTypeAdaptersTest`, `DefaultDateTypeAdapterTest` and `SqlTypesGsonTest`. Changes to test files are left out of the patch.
~~~

Session completed.
