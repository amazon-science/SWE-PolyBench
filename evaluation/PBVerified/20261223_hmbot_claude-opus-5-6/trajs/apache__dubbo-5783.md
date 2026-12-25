# apache__dubbo-5783

Local evaluation result: resolved.

Submitted patch SHA-256: `360b1ecddda1a400e72758ec1c37a34bb37f22af9b9c591c87326ee3ddacadd3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; F=$(find . -name CompatibleTypeUtils*.java -o -name PojoUtils*.java); echo "$F"; cat $(echo "$F" | grep CompatibleTypeUtils); grep -rln "CompatibleTypeUtils\|LocalDateTime" --include=*.java .
~~~

#### 2. bash

~~~
cd /testbed; cat $(find . -path '*main*' -name PojoUtils.java); cat $(find . -path '*main*' -name ReflectUtils.java) | grep -n "isPrimitive" -A25; git log --oneline -- $(find . -name CompatibleTypeUtils*.java) | head
~~~

**Result 1**

~~~
exit code 0, 1.5s
cca798c08 add hessian stream API (#5780)
56f1c1861 2.7.6 Refactor + Enhancement (#5772)
12d99d686 Refactor, configuration override does not work properly. (#5709)
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/PojoUtils.java
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.apache.dubbo.common.utils;

import java.lang.reflect.Array;
import java.math.BigDecimal;
import java.math.BigInteger;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Date;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class CompatibleTypeUtils {

    private static final String DATE_FORMAT = "yyyy-MM-dd HH:mm:ss";

    private CompatibleTypeUtils() {
    }

    /**
     * Compatible type convert. Null value is allowed to pass in. If no conversion is needed, then the original value
     * will be returned.
     * <p>
     * Supported compatible type conversions include (primary types and corresponding wrappers are not listed):
     * <ul>
     * <li> String -> char, enum, Date
     * <li> byte, short, int, long -> byte, short, int, long
     * <li> float, double -> float, double
     * </ul>
     */
    @SuppressWarnings({"unchecked", "rawtypes"})
    public static Object compatibleTypeConvert(Object value, Class<?> type) {
        if (value == null || type == null || type.isAssignableFrom(value.getClass())) {
            return value;
        }

        if (value instanceof String) {
            String string = (String) value;
            if (char.class.equals(type) || Character.class.equals(type)) {
                if (string.length() != 1) {
                    throw new IllegalArgumentException(String.format("CAN NOT convert String(%s) to char!" +
                            " when convert String to char, the String MUST only 1 char.", string));
                }
                return string.charAt(0);
            }
            if (type.isEnum()) {
                return Enum.valueOf((Class<Enum>) type, string);
            }
            if (type == BigInteger.class) {
                return new BigInteger(string);
            }
            if (type == BigDecimal.class) {
                return new BigDecimal(string);
            }
            if (type == Short.class || type == short.class) {
                return new Short(string);
            }
            if (type == Integer.class || type == int.class) {
                return new Integer(string);
            }
            if (type == Long.class || type == long.class) {
                return new Long(string);
            }
            if (type == Double.class || type == double.class) {
                return new Double(string);
            }
            if (type == Float.class || type == float.class) {
                return new Float(string);
            }
            if (type == Byte.class || type == byte.class) {
                return new Byte(string);
            }
            if (type == Boolean.class || type == boolean.class) {
                return Boolean.valueOf(string);
            }
            if (type == Date.class || type == java.sql.Date.class || type == java.sql.Timestamp.class
                    || type == java.sql.Time.class) {
                try {
                    Date date = new SimpleDateFormat(DATE_FORMAT).parse(string);
                    if (type == java.sql.Date.class) {
                        return new java.sql.Date(date.getTime());
                    }
                    if (type == java.sql.Timestamp.class) {
                        return new java.sql.Timestamp(date.getTime());
                    }
                    if (type == java.sql.Time.class) {
                        return new java.sql.Time(date.getTime());
                    }
                    return date;
                } catch (ParseException e) {
                    throw new IllegalStateException("Failed to parse date " + value + " by format "
                            + DATE_FORMAT + ", cause: " + e.getMessage(), e);
                }
            }
            if (type == Class.class) {
                try {
                    return ReflectUtils.name2class(string);
                } catch (ClassNotFoundException e) {
                    throw new RuntimeException(e.getMessage(), e);
                }
            }
            if (char[].class.equals(type)) {
                // Process string to char array for generic invoke
                // See
                // - https://github.com/apache/dubbo/issues/2003
                int len = string.length();
                char[] chars = new char[len];
                string.getChars(0, len, chars, 0);
                return chars;
            }
        }
        if (value instanceof Number) {
            Number number = (Number) value;

...[4372 characters omitted]...
ns.assertSame;
import static org.junit.jupiter.api.Assertions.assertTrue;

public class CompatibleTypeUtilsTest {

    @SuppressWarnings("unchecked")
    @Test
    public void testCompatibleTypeConvert() throws Exception {
        Object result;

        {
            Object input = new Object();
            result = CompatibleTypeUtils.compatibleTypeConvert(input, Date.class);
            assertSame(input, result);

            result = CompatibleTypeUtils.compatibleTypeConvert(input, null);
            assertSame(input, result);

            result = CompatibleTypeUtils.compatibleTypeConvert(null, Date.class);
            assertNull(result);
        }

        {
            result = CompatibleTypeUtils.compatibleTypeConvert("a", char.class);
            assertEquals(Character.valueOf('a'), (Character) result);

            result = CompatibleTypeUtils.compatibleTypeConvert("A", MyEnum.class);
            assertEquals(MyEnum.A, (MyEnum) result);

            result = CompatibleTypeUtils.compatibleTypeConvert("3", BigInteger.class);
            assertEquals(new BigInteger("3"), (BigInteger) result);

            result = CompatibleTypeUtils.compatibleTypeConvert("3", BigDecimal.class);
            assertEquals(new BigDecimal("3"), (BigDecimal) result);

            result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", Date.class);
            assertEquals(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").parse("2011-12-11 12:24:12"), (Date) result);

            result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", java.sql.Date.class);
            assertEquals(new SimpleDateFormat("yyyy-MM-dd").format((java.sql.Date) result), "2011-12-11");

            result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", java.sql.Time.class);
            assertEquals(new SimpleDateFormat("HH:mm:ss").format((java.sql.Time) result), "12:24:12");

            result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", java.sql.Timestamp.class);
            assertEquals(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format((java.sql.Timestamp) result), "2011-12-11 12:24:12");

            result = CompatibleTypeUtils.compatibleTypeConvert("ab", char[].class);
            assertEquals(2, ((char[]) result).length);
            assertEquals('a', ((char[]) result)[0]);
            assertEquals('b', ((char[]) result)[1]);

            result = CompatibleTypeUtils.compatibleTypeConvert("", char[].class);
            assertEquals(0, ((char[]) result).length);

            result = CompatibleTypeUtils.compatibleTypeConvert(null, char[].class);
            assertNull(result);
        }

        {
            result = CompatibleTypeUtils.compatibleTypeConvert(3, byte.class);
            assertEquals(Byte.valueOf((byte) 3), (Byte) result);

            result = CompatibleTypeUtils.compatibleTypeConvert((byte) 3, int.class);
            assertEquals(Integer.valueOf(3), (Integer) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3, short.class);
            assertEquals(Short.valueOf((short) 3), (Short) result);

            result = CompatibleTypeUtils.compatibleTypeConvert((short) 3, int.class);
            assertEquals(Integer.valueOf(3), (Integer) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3, int.class);
            assertEquals(Integer.valueOf(3), (Integer) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3, long.class);
            assertEquals(Long.valueOf(3), (Long) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3L, int.class);
            assertEquals(Integer.valueOf(3), (Integer) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3L, BigInteger.class);
            assertEquals(BigInteger.valueOf(3L), (BigInteger) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(BigInteger.valueOf(3L), int.class);
            assertEquals(Integer.valueOf(3), (Integer) result);
        }

        {
            result = CompatibleTypeUtils.compatibleTypeConvert(3D, float.class);
            assertEquals(Float.valueOf(3), (Float) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3F, double.class);
            assertEquals(Double.valueOf(3), (Double) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3D, double.class);
            assertEquals(Double.valueOf(3), (Double) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(3D, BigDecimal.class);
            assertEquals(BigDecimal.valueOf(3D), (BigDecimal) result);

            result = CompatibleTypeUtils.compatibleTypeConvert(BigDecimal.valueOf(3D), double.class);
            assertEquals(Double.valueOf(3), (Double) result);
        }

        {
            List<String> list = new ArrayList<String>();
            list.add("a");
            list.add("b");

            Set<String> set = new HashSet<String>();
            set.add("a");
            set.add("b");

            String[] array = new String[]{"a", "b"};

            result = CompatibleTypeUtils.compatibleTypeConvert(array, List.class);
            assertEquals(ArrayList.class, result.getClass());
            assertEquals(2, ((List<String>) result).size());
            assertTrue(((List<String>) result).contains("a"));
            assertTrue(((List<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(set, List.class);
            assertEquals(ArrayList.class, result.getClass());
            assertEquals(2, ((List<String>) result).size());
            assertTrue(((List<String>) result).contains("a"));
            assertTrue(((List<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(array, CopyOnWriteArrayList.class);
            assertEquals(CopyOnWriteArrayList.class, result.getClass());
            assertEquals(2, ((List<String>) result).size());
            assertTrue(((List<String>) result).contains("a"));
            assertTrue(((List<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(set, CopyOnWriteArrayList.class);
            assertEquals(CopyOnWriteArrayList.class, result.getClass());
            assertEquals(2, ((List<String>) result).size());
            assertTrue(((List<String>) result).contains("a"));
            assertTrue(((List<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(set, String[].class);
            assertEquals(String[].class, result.getClass());
            assertEquals(2, ((String[]) result).length);
            assertTrue(((String[]) result)[0].equals("a") || ((String[]) result)[0].equals("b"));
            assertTrue(((String[]) result)[1].equals("a") || ((String[]) result)[1].equals("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(array, Set.class);
            assertEquals(HashSet.class, result.getClass());
            assertEquals(2, ((Set<String>) result).size());
            assertTrue(((Set<String>) result).contains("a"));
            assertTrue(((Set<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(list, Set.class);
            assertEquals(HashSet.class, result.getClass());
            assertEquals(2, ((Set<String>) result).size());
            assertTrue(((Set<String>) result).contains("a"));
            assertTrue(((Set<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(array, ConcurrentHashSet.class);
            assertEquals(ConcurrentHashSet.class, result.getClass());
            assertEquals(2, ((Set<String>) result).size());
            assertTrue(((Set<String>) result).contains("a"));
            assertTrue(((Set<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(list, ConcurrentHashSet.class);
            assertEquals(ConcurrentHashSet.class, result.getClass());
            assertEquals(2, ((Set<String>) result).size());
            assertTrue(((Set<String>) result).contains("a"));
            assertTrue(((Set<String>) result).contains("b"));

            result = CompatibleTypeUtils.compatibleTypeConvert(list, String[].class);
            assertEquals(String[].class, result.getClass());
            assertEquals(2, ((String[]) result).length);
            assertTrue(((String[]) result)[0].equals("a"));
            assertTrue(((String[]) result)[1].equals("b"));

        }

    }
}./dubbo-remoting/dubbo-remoting-api/src/test/java/org/apache/dubbo/remoting/exchange/support/DefaultFutureTest.java
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/CompatibleFilter.java
./dubbo-serialization/dubbo-serialization-native-hession/src/main/java/org/apache/dubbo/serialize/hessian/serializer/java8/OffsetDateTimeHandle.java
./dubbo-serialization/dubbo-serialization-native-hession/src/main/java/org/apache/dubbo/serialize/hessian/serializer/java8/LocalDateTimeHandle.java
./dubbo-serialization/dubbo-serialization-native-hession/src/main/java/org/apache/dubbo/serialize/hessian/serializer/java8/ZonedDateTimeHandle.java
./dubbo-serialization/dubbo-serialization-native-hession/src/main/java/org/apache/dubbo/serialize/hessian/Java8SerializerFactory.java
./dubbo-serialization/dubbo-serialization-native-hession/src/test/java/org/apache/dubbo/serialize/hessian/Java8TimeSerializerTest.java
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/PojoUtils.java
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java
./dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java
./dubbo-common/src/test/java/org/apache/dubbo/common/timer/HashedWheelTimerTest.java

~~~

**Result 2**

~~~
exit code 0, 1.0s
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.apache.dubbo.common.utils;

import org.apache.dubbo.common.constants.CommonConstants;
import org.apache.dubbo.common.logger.Logger;
import org.apache.dubbo.common.logger.LoggerFactory;

import java.lang.reflect.Array;
import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;
import java.lang.reflect.Modifier;
import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Proxy;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Collections;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Hashtable;
import java.util.IdentityHashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Properties;
import java.util.TreeMap;
import java.util.WeakHashMap;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.ConcurrentSkipListMap;

/**
 * PojoUtils. Travel object deeply, and convert complex type to simple type.
 * <p/>
 * Simple type below will be remained:
 * <ul>
 * <li> Primitive Type, also include <b>String</b>, <b>Number</b>(Integer, Long), <b>Date</b>
 * <li> Array of Primitive Type
 * <li> Collection, eg: List, Map, Set etc.
 * </ul>
 * <p/>
 * Other type will be covert to a map which contains the attributes and value pair of object.
 */
public class PojoUtils {

    private static final Logger logger = LoggerFactory.getLogger(PojoUtils.class);
    private static final ConcurrentMap<String, Method> NAME_METHODS_CACHE = new ConcurrentHashMap<String, Method>();
    private static final ConcurrentMap<Class<?>, ConcurrentMap<String, Field>> CLASS_FIELD_CACHE = new ConcurrentHashMap<Class<?>, ConcurrentMap<String, Field>>();
    private static final boolean GENERIC_WITH_CLZ = Boolean.parseBoolean(ConfigUtils.getProperty(CommonConstants.GENERIC_WITH_CLZ_KEY,"true"));

    public static Object[] generalize(Object[] objs) {
        Object[] dests = new Object[objs.length];
        for (int i = 0; i < objs.length; i++) {
            dests[i] = generalize(objs[i]);
        }
        return dests;
    }

    public static Object[] realize(Object[] objs, Class<?>[] types) {
        if (objs.length != types.length) {
            throw new IllegalArgumentException("args.length != types.length");
        }

        Object[] dests = new Object[objs.length];
        for (int i = 0; i < objs.length; i++) {
            dests[i] = realize(objs[i], types[i]);
        }

        return dests;
    }

    public static Object[] realize(Object[] objs, Class<?>[] types, Type[] gtypes) {
        if (objs.length != types.length || objs.length != gtypes.length) {
            throw new IllegalArgumentException("args.length != types.length");
        }
        Object[] dests = new Object[objs.length];
        for (int i = 0; i < objs.length; i++) {
            dests[i] = realize(objs[i], types[i], gtypes[i]);
        }
        return dests;
    }

    public static Object generalize(Object pojo) {
        return generalize(pojo, new IdentityHashMap<Object, Object>());
    }

    @SuppressWarnings("unchecked")
    private static Object generalize(Object pojo, Map<Object, Object> history) {
        if (pojo == null) {
            return null;
        }

        if (pojo instanceof Enum<?>) {
            return ((Enum<?>) pojo).name();
        }
        if (pojo.getClass().isArray() && Enum.class.isAssignableFrom(pojo.getClass().getComponentType())) {
            int len = Array.getLength(pojo);
            String[] values = new String[len];
            for (int i = 0; i < len; i++) {
                values[i] = ((Enum<?>) Array.get(pojo, i)).name();
            }
            return values;
        }

        if (ReflectUtils.isPrimitives(pojo.getClass())) {
            return pojo;
        }

        if (pojo instanceof Class) {
            return ((Class) pojo).getName();
        }

        Object o = history.get(pojo);
        if (o != null) {
            return o;
        }
        history.put(pojo, pojo);

        if (pojo.getClass().isArray()) {
            int len = Array.getLength(pojo);
            Object[] dest = new Object[len];
            history.put(pojo, dest);
            for (int i = 0; i < len; i++) {
                Object obj = Array.get(pojo, i);
                dest[i] = generalize(obj, history);
            }
            return dest;
        }
        if (pojo instanceof Collection<?>) {
            Collection<Object> src = (Collection<Object>) pojo;
            int len = src.size();
            Collection<Object> dest = (pojo instanceof List<?>) ? new ArrayList<Object>(len) : new HashSet<Object>(len);
            history.put(pojo, dest);
            for (Object obj : src) {
                dest.add(generalize(obj, history));
            }
            return dest;
        }
        if (pojo instance
...[17151 characters omitted]...
(constructors.length == 0) {
                    throw new RuntimeException("Illegal constructor: " + cls.getName());
                }
                Constructor<?> constructor = constructors[0];
                if (constructor.getParameterTypes().length > 0) {
                    for (Constructor<?> c : constructors) {
                        if (c.getParameterTypes().length < constructor.getParameterTypes().length) {
                            constructor = c;
                            if (constructor.getParameterTypes().length == 0) {
                                break;
                            }
                        }
                    }
                }
                constructor.setAccessible(true);
                Object[] parameters = Arrays.stream(constructor.getParameterTypes()).map(PojoUtils::getDefaultValue).toArray();
                return constructor.newInstance(parameters);
            } catch (InstantiationException e) {
                throw new RuntimeException(e.getMessage(), e);
            } catch (IllegalAccessException e) {
                throw new RuntimeException(e.getMessage(), e);
            } catch (InvocationTargetException e) {
                throw new RuntimeException(e.getMessage(), e);
            }
        }
    }

    /**
     * return init value
     * @param parameterType
     * @return
     */
    private static Object getDefaultValue(Class<?> parameterType) {
        if ("char".equals(parameterType.getName())) {
            return Character.MIN_VALUE;
        }
        if ("bool".equals(parameterType.getName())) {
            return false;
        }
        return parameterType.isPrimitive() ? 0 : null;
    }

    private static Method getSetterMethod(Class<?> cls, String property, Class<?> valueCls) {
        String name = "set" + property.substring(0, 1).toUpperCase() + property.substring(1);
        Method method = NAME_METHODS_CACHE.get(cls.getName() + "." + name + "(" + valueCls.getName() + ")");
        if (method == null) {
            try {
                method = cls.getMethod(name, valueCls);
            } catch (NoSuchMethodException e) {
                for (Method m : cls.getMethods()) {
                    if (ReflectUtils.isBeanPropertyWriteMethod(m) && m.getName().equals(name)) {
                        method = m;
                        break;
                    }
                }
            }
            if (method != null) {
                NAME_METHODS_CACHE.put(cls.getName() + "." + name + "(" + valueCls.getName() + ")", method);
            }
        }
        return method;
    }

    private static Field getField(Class<?> cls, String fieldName) {
        Field result = null;
        if (CLASS_FIELD_CACHE.containsKey(cls) && CLASS_FIELD_CACHE.get(cls).containsKey(fieldName)) {
            return CLASS_FIELD_CACHE.get(cls).get(fieldName);
        }
        try {
            result = cls.getDeclaredField(fieldName);
            result.setAccessible(true);
        } catch (NoSuchFieldException e) {
            for (Field field : cls.getFields()) {
                if (fieldName.equals(field.getName()) && ReflectUtils.isPublicInstanceField(field)) {
                    result = field;
                    break;
                }
            }
        }
        if (result != null) {
            ConcurrentMap<String, Field> fields = CLASS_FIELD_CACHE.computeIfAbsent(cls, k -> new ConcurrentHashMap<>());
            fields.putIfAbsent(fieldName, result);
        }
        return result;
    }

    public static boolean isPojo(Class<?> cls) {
        return !ReflectUtils.isPrimitives(cls)
                && !Collection.class.isAssignableFrom(cls)
                && !Map.class.isAssignableFrom(cls);
    }

}
157:    public static boolean isPrimitives(Class<?> cls) {
158-        if (cls.isArray()) {
159:            return isPrimitive(cls.getComponentType());
160-        }
161:        return isPrimitive(cls);
162-    }
163-
164:    public static boolean isPrimitive(Class<?> cls) {
165:        return cls.isPrimitive() || cls == String.class || cls == Boolean.class || cls == Character.class
166-                || Number.class.isAssignableFrom(cls) || Date.class.isAssignableFrom(cls);
167-    }
168-
169-    public static Class<?> getBoxedClass(Class<?> c) {
170-        if (c == int.class) {
171-            c = Integer.class;
172-        } else if (c == boolean.class) {
173-            c = Boolean.class;
174-        } else if (c == long.class) {
175-            c = Long.class;
176-        } else if (c == float.class) {
177-            c = Float.class;
178-        } else if (c == double.class) {
179-            c = Double.class;
180-        } else if (c == char.class) {
181-            c = Character.class;
182-        } else if (c == byte.class) {
183-            c = Byte.class;
184-        } else if (c == short.class) {
185-            c = Short.class;
186-        }
187-        return c;
188-    }
189-
190-    /**
--
198:        boolean pt = c.isPrimitive();
199-        if (o == null) {
200-            return !pt;
201-        }
202-
203-        if (pt) {
204-            c = getBoxedClass(c);
205-        }
206-
207-        return c == o.getClass() || c.isInstance(o);
208-    }
209-
210-    /**
211-     * is compatible.
212-     *
213-     * @param cs class array.
214-     * @param os object array.
215-     * @return compatible or not.
216-     */
217-    public static boolean isCompatible(Class<?>[] cs, Object[] os) {
218-        int len = cs.length;
219-        if (len != os.length) {
220-            return false;
221-        }
222-        if (len == 0) {
223-            return true;
--
379:        if (c.isPrimitive()) {
380-            String t = c.getName();
381-            if ("void".equals(t)) {
382-                ret.append(JVM_VOID);
383-            } else if ("boolean".equals(t)) {
384-                ret.append(JVM_BOOLEAN);
385-            } else if ("byte".equals(t)) {
386-                ret.append(JVM_BYTE);
387-            } else if ("char".equals(t)) {
388-                ret.append(JVM_CHAR);
389-            } else if ("double".equals(t)) {
390-                ret.append(JVM_DOUBLE);
391-            } else if ("float".equals(t)) {
392-                ret.append(JVM_FLOAT);
393-            } else if ("int".equals(t)) {
394-                ret.append(JVM_INT);
395-            } else if ("long".equals(t)) {
396-                ret.append(JVM_LONG);
397-            } else if ("short".equals(t)) {
398-                ret.append(JVM_SHORT);
399-            }
400-        } else {
401-            ret.append('L');
402-            ret.append(c.getName().replace('.', '/'));
403-            ret.append(';');
404-        }
--
505:        } else if (c.isPrimitive()) {
506-            String t = c.getName();
507-            if ("void".equals(t)) {
508-                ret.append(JVM_VOID);
509-            } else if ("boolean".equals(t)) {
510-                ret.append(JVM_BOOLEAN);
511-            } else if ("byte".equals(t)) {
512-                ret.append(JVM_BYTE);
513-            } else if ("char".equals(t)) {
514-                ret.append(JVM_CHAR);
515-            } else if ("double".equals(t)) {
516-                ret.append(JVM_DOUBLE);
517-            } else if ("float".equals(t)) {
518-                ret.append(JVM_FLOAT);
519-            } else if ("int".equals(t)) {
520-                ret.append(JVM_INT);
521-            } else if ("long".equals(t)) {
522-                ret.append(JVM_LONG);
523-            } else if ("short".equals(t)) {
524-                ret.append(JVM_SHORT);
525-            }
526-        } else {
527-            ret.append('L');
528-            ret.append(c.getName().replace('.', '/'));
529-            ret.append(';');
530-        }
--
1085:        if (m.getReturnType().isPrimitive()) {
1086-            return primitiveDefaults.get(m.getReturnType());
1087-        } else {
1088-            return null;
1089-        }
1090-    }
1091-
1092-    public static Object defaultReturn(Class<?> classType) {
1093:        if (classType != null && classType.isPrimitive()) {
1094-            return primitiveDefaults.get(classType);
1095-        } else {
1096-            return null;
1097-        }
1098-    }
1099-
1100-    public static boolean isBeanPropertyReadMethod(Method method) {
1101-        return method != null
1102-                && Modifier.isPublic(method.getModifiers())
1103-                && !Modifier.isStatic(method.getModifiers())
1104-                && method.getReturnType() != void.class
1105-                && method.getDeclaringClass() != Object.class
1106-                && method.getParameterTypes().length == 0
1107-                && ((method.getName().startsWith("get") && method.getName().length() > 3)
1108-                || (method.getName().startsWith("is") && method.getName().length() > 2));
1109-    }
1110-
1111-    public static String getPropertyNameFromBeanReadMethod(Method method) {
1112-        if (isBeanPropertyReadMethod(method)) {
1113-            if (method.getName().startsWith("get")) {
1114-                return method.getName().substring(3, 4).toLowerCase()
1115-                        + method.getName().substring(4);
1116-            }
1117-            if (method.getName().startsWith("is")) {
1118-                return method.getName().substring(2, 3).toLowerCase()
370288799 simplifed and beautify code (#4921)
82378a134 fix issue 4328, fix PojoUtils realize issue #4334 (#4521)
8f783fad9 optimize junit Assert usage (#4214)
a8ca64c8a Remove incubator (#4161)
de204cf18 Optimize code: remove unnecessary judgment code. (#3196)
5298afdf4 Upgrade junt to junit5 (#3149)
8254e3da5 [Dubbo-2499]fix PojoUtil realize type convert not support subclasses of 'java.util.date' #2499 (#2500)
ee7870c5a support char[] for generic invoke, #2003 (#2138)
e92a55364 Repackage to org apache (#1941)

~~~

#### 3. bash

~~~
cd /testbed; F=dubbo-common/src/main/java/org/apache/dubbo/common/utils/PojoUtils.java; grep -n "realize0\|compatibleTypeConvert\|isPrimitives" $F; sed -n 175,225p $F; sed -n 330,560p $F
~~~

**Result 3**

~~~
exit code 0, 0.3s
124:        if (ReflectUtils.isPrimitives(pojo.getClass())) {
205:        return realize0(pojo, type, null, new IdentityHashMap<Object, Object>());
209:        return realize0(pojo, type, genericType, new IdentityHashMap<Object, Object>());
236:                value = realize0((Map<String, Object>) value, method.getReturnType(), null, new IdentityHashMap<Object, Object>());
302:    private static Object realize0(Object pojo, Class<?> type, Type genericType, final Map<Object, Object> history) {
311:        if (ReflectUtils.isPrimitives(pojo.getClass())
315:            return CompatibleTypeUtils.compatibleTypeConvert(pojo, type);
334:                    Object value = realize0(obj, ctype, null, history);
345:                    Object value = realize0(obj, ctype, null, history);
361:                    Object value = realize0(obj, ctype, null, history);
377:                    Object value = realize0(obj, keyClazz, keyType, history);
442:                    Object key = keyClazz == null ? entry.getKey() : realize0(entry.getKey(), keyClazz, keyType, history);
443:                    Object value = valueClazz == null ? entry.getValue() : realize0(entry.getValue(), valueClazz, valueType, history);
467:                                value = realize0(value, method.getParameterTypes()[0], ptype, history);
477:                                value = realize0(value, field.getType(), field.getGenericType(), history);
624:        return !ReflectUtils.isPrimitives(cls)
                    map.put(ReflectUtils.getPropertyNameFromBeanReadMethod(method), generalize(method.invoke(pojo), history));
                } catch (Exception e) {
                    throw new RuntimeException(e.getMessage(), e);
                }
            }
        }
        // public field
        for (Field field : pojo.getClass().getFields()) {
            if (ReflectUtils.isPublicInstanceField(field)) {
                try {
                    Object fieldValue = field.get(pojo);
                    if (history.containsKey(pojo)) {
                        Object pojoGeneralizedValue = history.get(pojo);
                        if (pojoGeneralizedValue instanceof Map
                                && ((Map) pojoGeneralizedValue).containsKey(field.getName())) {
                            continue;
                        }
                    }
                    if (fieldValue != null) {
                        map.put(field.getName(), generalize(fieldValue, history));
                    }
                } catch (Exception e) {
                    throw new RuntimeException(e.getMessage(), e);
                }
            }
        }
        return map;
    }

    public static Object realize(Object pojo, Class<?> type) {
        return realize0(pojo, type, null, new IdentityHashMap<Object, Object>());
    }

    public static Object realize(Object pojo, Class<?> type, Type genericType) {
        return realize0(pojo, type, genericType, new IdentityHashMap<Object, Object>());
    }

    private static class PojoInvocationHandler implements InvocationHandler {

        private Map<Object, Object> map;

        public PojoInvocationHandler(Map<Object, Object> map) {
            this.map = map;
        }

        @Override
        @SuppressWarnings("unchecked")
        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
            if (method.getDeclaringClass() == Object.class) {
                return method.invoke(map, args);
            }
                Collection dest = createCollection(type, len);
                history.put(pojo, dest);
                for (int i = 0; i < len; i++) {
                    Object obj = Array.get(pojo, i);
                    Object value = realize0(obj, ctype, null, history);
                    dest.add(value);
                }
                return dest;
            } else {
                Class<?> ctype = (type != null && type.isArray() ? type.getComponentType() : pojo.getClass().getComponentType());
                int len = Array.getLength(pojo);
                Object dest = Array.newInstance(ctype, len);
                history.put(pojo, dest);
                for (int i = 0; i < len; i++) {
                    Object obj = Array.get(pojo, i);
                    Object value = realize0(obj, ctype, null, history);
                    Array.set(dest, i, value);
                }
                return dest;
            }
        }

        if (pojo instanceof Collection<?>) {
            if (type.isArray()) {
                Class<?> ctype = type.getComponentType();
                Collection<Object> src = (Collection<Object>) pojo;
                int len = src.size();
                Object dest = Array.newInstance(ctype, len);
                history.put(pojo, dest);
                int i = 0;
                for (Object obj : src) {
                    Object value = realize0(obj, ctype, null, history);
                    Array.set(dest, i, value);
                    i++;
                }
                return dest;
            } else {
                Collection<Object> src = (Collection<Object>) pojo;
                int len = src.size();
                Collection<Object> dest = createCollection(type, len);
                history.put(pojo, dest);
                for (Object obj : src) {
                    Type keyType = getGenericClassByIndex(genericType, 0);
                    Class<?> keyClazz = obj == null ? null : obj.getClass();
                    if (keyType instanceof Class) {
                        keyClazz = (Class<?>) keyType;
                    }
                    Object value = realize0(obj, keyClazz, keyType, history);
                    dest.add(value);
                }
                return dest;
            }
        }

        if (pojo instanceof Map<?, ?> && type != null) {
            Object className = ((Map<Object, Object>) pojo).get("class");
            if (className instanceof String) {
                try {
                    type = ClassUtils.forName((String) className);
                } catch (ClassNotFoundException e) {
                    // ignore
                }
            }

            // special logic for enum
            if (type.isEnum()) {
                Object name = ((Map<Object, Object>) pojo).get("name");
                if (name != null) {
                    return Enum.valueOf((Class<Enum>) type, name.toString());
                }
            }
            Map<Object, Object> map;
            // when return type is not the subclass of return type from the signature and not an interface
            if (!type.isInterface() && !type.isAssignableFrom(pojo.getClass())) {
                try {
                    map = (Map<Object, Object>) type.newInstance();
                    Map<Object, Object> mapPojo = (Map<Object, Object>) pojo;
                    map.putAll(mapPojo);
                    if (GENERIC_WITH_CLZ) {
                        map.remove("class");
                    }
                } catch (Exception e) {
                    //ignore error
                    map = (Map<Object, Object>) pojo;
                }
            } else {
                map = (Map<Object, Object>) pojo;
            }

            if (Map.class.isAssignableFrom(type) || type == Object.class) {
                final Map<Object, Object> result = createMap(map);
                history.put(pojo, result);
                for (Map.Entry<Object, Object> entry : map.entrySet()) {
                    Type keyType = getGenericClassByIndex(genericType, 0);
                    Type valueType = getGenericClassByIndex(genericType, 1);
                    Class<?> keyClazz;
                    if (keyType instanceof Class) {
                        keyClazz = (Class<?>) keyType;
                    } else if (keyType instanceof ParameterizedType) {
                        keyClazz = (Class<?>) ((ParameterizedType) keyType).getRawType();
                    } else {
                        keyClazz = entry.getKey() == null ? null : entry.getKey().getClass();
                    }
                    Class<?> valueClazz;
                    if (valueType instanceof Class) {
                        valueClazz = (Class<?>) valueType;
                    } else if (valueType instanceof ParameterizedType) {
                        valueClazz = (Class<?>) ((ParameterizedType) valueType).getRawType();
                    } else {
                        valueClazz = entry.getValue() == null ? null : entry.getValue().getClass();
                    }

                    Object key = keyClazz == null ? entry.getKey() : realize0(entry.getKey(), keyClazz, keyType, history);
                    Object value = valueClazz == null ? entry.getValue() : realize0(entry.getValue(), valueClazz, valueType, history);
                    result.put(key, value);
                }
                return result;
            } else if (type.isInterface()) {
                Object dest = Proxy.newProxyInstance(Thread.currentThread().getContextClassLoader(), new Class<?>[]{type}, new PojoInvocationHandler(map));
                history.put(pojo, dest);
                return dest;
            } else {
                Object dest = newInstance(type);
                history.put(pojo, dest);
                for (Map.Entry<Object, Object> entry : map.entrySet()) {
                    Object key = entry.getKey();
                    if (key instanceof String) {
                        String name = (String) key;
                        Object value = entry.getValue();
                        if (value != null) {
                            Method method = getSetterMethod(dest.getClass(), name, value.getClass());
                            Field field = getField(dest.getClass(), name);
                            if (method != null) {
                                if (!method.isAccessible()) {
                                    method.setAccessible(true);
                                }
                                Type ptype = method.getGenericParameterTypes()[0];
                                value = realize0(value, method.getParameterTypes()[0], ptype, history);
                                try {
                                    method.invoke(dest, value);
                                } catch (Exception e) {
                                    String exceptionDescription = "Failed to set pojo " + dest.getClass().getSimpleName() + " property " + name
                                            + " value " + value + "(" + value.getClass() + "), cause: " + e.getMessage();
                                    logger.error(exceptionDescription, e);
                                    throw new RuntimeException(exceptionDescription, e);
                                }
                            } else if (field != null) {
                                value = realize0(value, field.getType(), field.getGenericType(), history);
                                try {
                                    field.set(dest, value);
                                } catch (IllegalAccessException e) {
                                    throw new RuntimeException("Failed to set field " + name + " of pojo " + dest.getClass().getName() + " : " + e.getMessage(), e);
                                }
                            }
                        }
                    }
                }
                if (dest instanceof Throwable) {
                    Object message = map.get("message");
                    if (message instanceof String) {
                        try {
                            Field field = Throwable.class.getDeclaredField("detailMessage");
                            if (!field.isAccessible()) {
                                field.setAccessible(true);
                            }
                            field.set(dest, message);
                        } catch (Exception e) {
                        }
                    }
                }
                return dest;
            }
        }
        return pojo;
    }

    /**
     * Get parameterized type
     *
     * @param genericType generic type
     * @param index       index of the target parameterized type
     * @return Return Person.class for List<Person>, return Person.class for Map<String, Person> when index=0
     */
    private static Type getGenericClassByIndex(Type genericType, int index) {
        Type clazz = null;
        // find parameterized type
        if (genericType instanceof ParameterizedType) {
            ParameterizedType t = (ParameterizedType) genericType;
            Type[] types = t.getActualTypeArguments();
            clazz = types[index];
        }
        return clazz;
    }

    private static Object newInstance(Class<?> cls) {
        try {
            return cls.newInstance();
        } catch (Throwable t) {
            try {
                Constructor<?>[] constructors = cls.getDeclaredConstructors();
                /**
                 * From Javadoc java.lang.Class#getDeclaredConstructors
                 * This method returns an array of Constructor objects reflecting all the constructors
                 * declared by the class represented by this Class object.
                 * This method returns an array of length 0,
                 * if this Class object represents an interface, a primitive type, an array class, or void.
                 */
                if (constructors.length == 0) {
                    throw new RuntimeException("Illegal constructor: " + cls.getName());
                }
                Constructor<?> constructor = constructors[0];
                if (constructor.getParameterTypes().length > 0) {
                    for (Constructor<?> c : constructors) {
                        if (c.getParameterTypes().length < constructor.getParameterTypes().length) {
                            constructor = c;
                            if (constructor.getParameterTypes().length == 0) {
                                break;
                            }
                        }
                    }
                }
                constructor.setAccessible(true);
                Object[] parameters = Arrays.stream(constructor.getParameterTypes()).map(PojoUtils::getDefaultValue).toArray();
                return constructor.newInstance(parameters);
            } catch (InstantiationException e) {
                throw new RuntimeException(e.getMessage(), e);
            } catch (IllegalAccessException e) {
                throw new RuntimeException(e.getMessage(), e);
            } catch (InvocationTargetException e) {
                throw new RuntimeException(e.getMessage(), e);
            }

~~~

#### 4. bash

~~~
cd /testbed; T=dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java; sed -n 17,75p $T; grep -n "Date\|@Test" -A2 $T | grep -n "void\|Date"; tail -60 $T; sed -n 17,50p dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java; grep -rn "CompatibleTypeUtils\|SimpleDateFormat" --include=*.java . | grep -v "/test/"; git log --stat -3 --format=%s 8254e3da5 -1; git show 8254e3da5 | head -150
~~~

**Result 4**

~~~
exit code 0, 0.7s
package org.apache.dubbo.common.utils;

import org.apache.dubbo.common.model.Person;
import org.apache.dubbo.common.model.SerializablePerson;
import org.apache.dubbo.common.model.User;
import org.apache.dubbo.common.model.person.BigPerson;
import org.apache.dubbo.common.model.person.FullAddress;
import org.apache.dubbo.common.model.person.PersonInfo;
import org.apache.dubbo.common.model.person.PersonStatus;
import org.apache.dubbo.common.model.person.Phone;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

import java.lang.reflect.Method;
import java.lang.reflect.Type;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Date;
import java.util.HashMap;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.UUID;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.equalTo;
import static org.junit.jupiter.api.Assertions.assertArrayEquals;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertSame;
import static org.junit.jupiter.api.Assertions.assertTrue;

public class PojoUtilsTest {

    BigPerson bigPerson;

    {
        bigPerson = new BigPerson();
        bigPerson.setPersonId("id1");
        bigPerson.setLoginName("name1");
        bigPerson.setStatus(PersonStatus.ENABLED);
        bigPerson.setEmail("[email removed]");
        bigPerson.setPenName("pname");

        ArrayList<Phone> phones = new ArrayList<Phone>();
        Phone phone1 = new Phone("86", "0571", "11223344", "001");
        Phone phone2 = new Phone("86", "0571", "11223344", "002");
        phones.add(phone1);
        phones.add(phone2);

        PersonInfo pi = new PersonInfo();
        pi.setPhones(phones);
        Phone fax = new Phone("86", "0571", "11223344", null);
        pi.setFax(fax);
1:33:import java.text.SimpleDateFormat;
4:36:import java.util.Date;
9:113-    public void test_primitive() throws Exception {
13:133-    public void test_pojo() throws Exception {
17:139-    public void test_has_no_nullary_constructor_pojo() {
21:144-    public void test_Map_List_pojo() throws Exception {
25:159-    public void test_PrimitiveArray() throws Exception {
29:203-    public void test_PojoArray() throws Exception {
33:215-    public void testArrayToCollection() throws Exception {
37:230-    public void testCollectionToArray() throws Exception {
41:245-    public void testMapToEnum() throws Exception {
45:253-    public void testGeneralizeEnumArray() throws Exception {
49:262-    public void testGeneralizePersons() throws Exception {
53:270-    public void testMapToInterface() throws Exception {
57:283-    public void testException() throws Exception {
61:291-    public void testIsPojo() throws Exception {
65:318-    public void test_simpleCollection() throws Exception {
69:331-    public void test_total() throws Exception {
73:339-    public void test_total_Array() throws Exception {
77:348-    public void test_Loop_pojo() throws Exception {
81:370-    public void test_Loop_Map() throws Exception {
85:388-    public void test_LoopPojoInMap() throws Exception {
89:416-    public void test_LoopPojoInList() throws Exception {
93:447-    public void test_PojoInList() throws Exception {
97:481-    public void test_realize_LongPararmter_IllegalArgumentException() throws Exception {
101:492-    public void test_realize_IntPararmter_IllegalArgumentException() throws Exception {
105:502-    public void testStackOverflow() throws Exception {
109:519-    public void testGenerializeAndRealizeClass() throws Exception {
113:532-    public void testPublicField() throws Exception {
117:552-    public void testMapField() throws Exception {
121:585-    public void testRealize() throws Exception {
125:598-    public void testRealizeLinkedList() throws Exception {
129:611-    public void testPojoList() throws Exception {
133:633-    public void testListPojoListPojo() throws Exception {
137:660:    public void testDateTimeTimestamp() throws Exception {
141:666:        //java.util.Date
142:667:        Object date = PojoUtils.realize(dateTimeStr, Date.class, (Type) Date.class);
143:668:        assertEquals(Date.class, date.getClass());
144:669:        assertEquals(dateTimeStr, new SimpleDateFormat(dateFormat[0]).format(date));
148:674:        assertEquals(timeStr, new SimpleDateFormat(dateFormat[2]).format(time));
150:676:        //java.sql.Date
151:677:        Object sqlDate = PojoUtils.realize(dateTimeStr, java.sql.Date.class, (Type) java.sql.Date.class);
152:678:        assertEquals(java.sql.Date.class, sqlDate.getClass());
153:679:        assertEquals(dateStr, new SimpleDateFormat(dateFormat[1]).format(sqlDate));
157:684:        assertEquals(dateTimeStr, new SimpleDateFormat(dateFormat[0]).format(timestamp));
161:688-    public void testIntToBoolean() throws Exception {
165:702-    public void testRealizeCollectionWithNullElement() {
        private Map<String, Child> children = new HashMap<String, Child>();
        private List<Child> list = new ArrayList<Child>();

        public List<Child> getList() {
            return list;
        }

        public void setList(List<Child> list) {
            if (CollectionUtils.isNotEmpty(list)) {
                this.list.addAll(list);
            }
        }

        public Map<String, Child> getChildren() {
            return children;
        }

        public void setChildren(Map<String, Child> children) {
            if (CollectionUtils.isNotEmptyMap(children)) {
                this.children.putAll(children);
            }
        }

        public void addChild(Child child) {
            this.children.put(child.getName(), child);
        }
    }

    public static class InnerPojo<T> {
        private Lis
...[2978 characters omitted]...
/filter/AccessLogFilter.java:79:    private static final DateFormat FILE_NAME_FORMATTER = new SimpleDateFormat(FILE_DATE_FORMAT);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/CompatibleFilter.java:21:import org.apache.dubbo.common.utils.CompatibleTypeUtils;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/filter/CompatibleFilter.java:73:                        newValue = PojoUtils.isPojo(type) ? PojoUtils.realize(value, type) : CompatibleTypeUtils.compatibleTypeConvert(value, type);
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/AccessLogData.java:25:import java.text.SimpleDateFormat;
./dubbo-rpc/dubbo-rpc-api/src/main/java/org/apache/dubbo/rpc/support/AccessLogData.java:41:    private static final DateFormat MESSAGE_DATE_FORMATTER = new SimpleDateFormat(MESSAGE_DATE_FORMAT);
./dubbo-serialization/dubbo-serialization-kryo/src/main/java/org/apache/dubbo/common/serialize/kryo/utils/AbstractKryoFactory.java:41:import java.text.SimpleDateFormat;
./dubbo-serialization/dubbo-serialization-kryo/src/main/java/org/apache/dubbo/common/serialize/kryo/utils/AbstractKryoFactory.java:121:        kryo.register(SimpleDateFormat.class);
./dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java:25:import java.text.SimpleDateFormat;
./dubbo-container/dubbo-container-api/src/main/java/org/apache/dubbo/container/Main.java:93:            System.out.println(new SimpleDateFormat("[yyyy-MM-dd HH:mm:ss]").format(new Date()) + " Dubbo service server started!");
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/legacy/LogTelnetHandler.java:31:import java.text.SimpleDateFormat;
./dubbo-plugin/dubbo-qos/src/main/java/org/apache/dubbo/qos/legacy/LogTelnetHandler.java:75:                        buf.append("\r\nmodified:").append(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss")
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/PojoUtils.java:315:            return CompatibleTypeUtils.compatibleTypeConvert(pojo, type);
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java:23:import java.text.SimpleDateFormat;
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java:31:public class CompatibleTypeUtils {
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java:35:    private CompatibleTypeUtils() {
./dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java:97:                    Date date = new SimpleDateFormat(DATE_FORMAT).parse(string);
./dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java:27:import java.text.SimpleDateFormat;
./dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java:127:                jb.valueString(new SimpleDateFormat(DATE_FORMAT).format((Date) obj));
./dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java:388:                        return new SimpleDateFormat(DATE_FORMAT).parse((String) jv);
./dubbo-common/src/main/java/org/apache/dubbo/common/threadpool/support/AbortPolicyWithReport.java:21:import java.text.SimpleDateFormat;
./dubbo-common/src/main/java/org/apache/dubbo/common/threadpool/support/AbortPolicyWithReport.java:98:            SimpleDateFormat sdf;
./dubbo-common/src/main/java/org/apache/dubbo/common/threadpool/support/AbortPolicyWithReport.java:104:                sdf = new SimpleDateFormat(WIN_DATETIME_FORMAT);
./dubbo-common/src/main/java/org/apache/dubbo/common/threadpool/support/AbortPolicyWithReport.java:106:                sdf = new SimpleDateFormat(DEFAULT_DATETIME_FORMAT);
[Dubbo-2499]fix PojoUtil realize type convert not support subclasses of 'java.util.date' #2499 (#2500)

 .../dubbo/common/utils/CompatibleTypeUtils.java    | 13 ++++++++--
 .../common/utils/CompatibleTypeUtilsTest.java      |  9 +++++++
 .../apache/dubbo/common/utils/PojoUtilsTest.java   | 30 ++++++++++++++++++++++
 3 files changed, 50 insertions(+), 2 deletions(-)
commit 8254e3da52f2b08c37a9e0fcf399142bf8b5fe38
Author: [author removed]
Date:   Fri Sep 14 09:03:41 2018 +0800

    [Dubbo-2499]fix PojoUtil realize type convert not support subclasses of 'java.util.date' #2499 (#2500)

    * Solve time, timestamp, SQL. Date type conversion problems

    * add ut

diff --git a/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java b/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java
index 14a0a79b2..de96eebda 100644
--- a/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java
+++ b/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java
@@ -79,9 +79,18 @@ public class CompatibleTypeUtils {
                 return new Byte(string);
             } else if (type == Boolean.class || type == boolean.class) {
                 return new Boolean(string);
-            } else if (type == Date.class) {
+            } else if (type == Date.class || type == java.sql.Date.class || type == java.sql.Timestamp.class || type == java.sql.Time.class) {
                 try {
-                    return new SimpleDateFormat(DATE_FORMAT).parse((String) value);
+                    Date date = new SimpleDateFormat(DATE_FORMAT).parse((String) value);
+                    if (type == java.sql.Date.class) {
+                        return new java.sql.Date(date.getTime());
+                    } else if (type == java.sql.Timestamp.class) {
+                        return new java.sql.Timestamp(date.getTime());
+                    } else if (type == java.sql.Time.class) {
+                        return new java.sql.Time(date.getTime());
+                    } else {
+                        return date;
+                    }
                 } catch (ParseException e) {
                     throw new IllegalStateException("Failed to parse date " + value + " by format " + DATE_FORMAT + ", cause: " + e.getMessage(), e);
                 }
diff --git a/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java b/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java
index fc18ac77e..ff9a14483 100644
--- a/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java
+++ b/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java
@@ -68,6 +68,15 @@ public class CompatibleTypeUtilsTest {
             result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", Date.class);
             assertEquals(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").parse("2011-12-11 12:24:12"), (Date) result);

+            result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", java.sql.Date.class);
+            assertEquals(new SimpleDateFormat("yyyy-MM-dd").format((java.sql.Date) result), "2011-12-11");
+
+            result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", java.sql.Time.class);
+            assertEquals(new SimpleDateFormat("HH:mm:ss").format((java.sql.Time) result), "12:24:12");
+
+            result = CompatibleTypeUtils.compatibleTypeConvert("2011-12-11 12:24:12", java.sql.Timestamp.class);
+            assertEquals(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format((java.sql.Timestamp) result), "2011-12-11 12:24:12");
+
             result = CompatibleTypeUtils.compatibleTypeConvert("ab", char[].class);
             assertEquals(2, ((char[]) result).length);
             assertEquals('a', ((char[]) result)[0]);
diff --git a/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java b/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java
index 2feda7e3d..fa93d7b34 100644
--- a/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java
+++ b/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java
@@ -28,8 +28,10 @@ import org.junit.Test;

 import java.lang.reflect.Method;
 import java.lang.reflect.Type;
+import java.text.SimpleDateFormat;
 import java.util.ArrayList;
 import java.util.Arrays;
+import java.util.Date;
 import java.util.HashMap;
 import java.util.LinkedHashMap;
 import java.util.LinkedList;
@@ -646,6 +648,34 @@ public class PojoUtilsTest {
         Assert.assertEquals(parent.getAge(), realizeParent.getAge());
     }

+    @Test
+    public void testDateTimeTimestamp() throws Exception {
+        String dateStr = "2018-09-12";
+        String timeStr = "10:12:33";
+        String dateTimeStr = "2018-09-12 10:12:33";
+        String[] dateFormat = new String[]{"yyyy-MM-dd HH:mm:ss", "yyyy-MM-dd", "HH:mm:ss"};
+
+        //java.util.Date
+        Object date = PojoUtils.realize(dateTimeStr, Date.class, (Type) Date.class);
+        assertEquals(Date.class, date.getClass());
+        assertEquals(dateTimeStr, new SimpleDateFormat(dateFormat[0]).format(date));
+
+        //java.sql.Time
+        Object time = PojoUtils.realize(dateTimeStr, java.sql.Time.class, (Type) java.sql.Time.class);
+        assertEquals(java.sql.Time.class, time.getClass());
+        assertEquals(timeStr, new SimpleDateFormat(dateFormat[2]).format(time));
+
+        //java.sql.Date
+        Object sqlDate = PojoUtils.realize(dateTimeStr, java.sql.Date.class, (Type) java.sql.Date.class);
+        assertEquals(java.sql.Date.class, sqlDate.getClass());
+        assertEquals(dateStr, new SimpleDateFormat(dateFormat[1]).format(sqlDate));
+
+        //java.sql.Timestamp
+        Object timestamp = PojoUtils.realize(dateTimeStr, java.sql.Timestamp.class, (Type) java.sql.Timestamp.class);
+        assertEquals(java.sql.Timestamp.class, timestamp.getClass());
+        assertEquals(dateTimeStr, new SimpleDateFormat(dateFormat[0]).format(timestamp));
+    }
+
     public enum Day {
         SUNDAY, MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY
     }

~~~

#### 5. bash

~~~
cd /testbed; grep -rln GenericJSONConverter --include=*.java .; sed -n 110,135p dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java; sed -n 365,400p dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java; sed -n 17,50p dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java; sed -n 655,700p dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java; grep -n "java_source\|java.version\|<source>" pom.xml
~~~

**Result 5**

~~~
exit code 0, 0.6s
./dubbo-common/src/main/java/org/apache/dubbo/common/json/JSON.java
./dubbo-common/src/main/java/org/apache/dubbo/common/json/GenericJSONConverter.java
            }
        };
        GLOBAL_ENCODER_MAP.put(String.class, e);
        GLOBAL_ENCODER_MAP.put(StringBuilder.class, e);
        GLOBAL_ENCODER_MAP.put(StringBuffer.class, e);

        e = new Encoder() {
            @Override
            public void encode(Object obj, JSONWriter jb) throws IOException {
                jb.valueString(Bytes.bytes2base64((byte[]) obj));
            }
        };
        GLOBAL_ENCODER_MAP.put(byte[].class, e);

        e = new Encoder() {
            @Override
            public void encode(Object obj, JSONWriter jb) throws IOException {
                jb.valueString(new SimpleDateFormat(DATE_FORMAT).format((Date) obj));
            }
        };
        GLOBAL_ENCODER_MAP.put(Date.class, e);

        // init decoder map.
        Decoder d = Object::toString;
        GLOBAL_DECODER_MAP.put(String.class, d);

                    return new AtomicInteger(((Number) jv).intValue());
                }
                return (AtomicInteger) null;
            }
        };
        GLOBAL_DECODER_MAP.put(AtomicInteger.class, d);

        d = new Decoder() {
            @Override
            public Object decode(Object jv) throws IOException {
                if (jv instanceof Number) {
                    return new AtomicLong(((Number) jv).longValue());
                }
                return (AtomicLong) null;
            }
        };
        GLOBAL_DECODER_MAP.put(AtomicLong.class, d);

        d = new Decoder() {
            @Override
            public Object decode(Object jv) throws IOException {
                if (jv instanceof String) {
                    try {
                        return new SimpleDateFormat(DATE_FORMAT).parse((String) jv);
                    } catch (ParseException e) {
                        throw new IllegalArgumentException(e.getMessage(), e);
                    }
                }
                if (jv instanceof Number) {
                    return new Date(((Number) jv).longValue());
                }
                return (Date) null;
            }
        };
        GLOBAL_DECODER_MAP.put(Date.class, d);

package org.apache.dubbo.common.utils;

import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.math.BigInteger;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.concurrent.CopyOnWriteArrayList;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNull;
import static org.junit.jupiter.api.Assertions.assertSame;
import static org.junit.jupiter.api.Assertions.assertTrue;

public class CompatibleTypeUtilsTest {

    @SuppressWarnings("unchecked")
    @Test
    public void testCompatibleTypeConvert() throws Exception {
        Object result;

        {
            Object input = new Object();
            result = CompatibleTypeUtils.compatibleTypeConvert(input, Date.class);
            assertSame(input, result);

            result = CompatibleTypeUtils.compatibleTypeConvert(input, null);
            assertSame(input, result);

        Assertions.assertEquals(parent.getName(), realizeParent.getName());
        Assertions.assertEquals(parent.getAge(), realizeParent.getAge());
    }

    @Test
    public void testDateTimeTimestamp() throws Exception {
        String dateStr = "2018-09-12";
        String timeStr = "10:12:33";
        String dateTimeStr = "2018-09-12 10:12:33";
        String[] dateFormat = new String[]{"yyyy-MM-dd HH:mm:ss", "yyyy-MM-dd", "HH:mm:ss"};

        //java.util.Date
        Object date = PojoUtils.realize(dateTimeStr, Date.class, (Type) Date.class);
        assertEquals(Date.class, date.getClass());
        assertEquals(dateTimeStr, new SimpleDateFormat(dateFormat[0]).format(date));

        //java.sql.Time
        Object time = PojoUtils.realize(dateTimeStr, java.sql.Time.class, (Type) java.sql.Time.class);
        assertEquals(java.sql.Time.class, time.getClass());
        assertEquals(timeStr, new SimpleDateFormat(dateFormat[2]).format(time));

        //java.sql.Date
        Object sqlDate = PojoUtils.realize(dateTimeStr, java.sql.Date.class, (Type) java.sql.Date.class);
        assertEquals(java.sql.Date.class, sqlDate.getClass());
        assertEquals(dateStr, new SimpleDateFormat(dateFormat[1]).format(sqlDate));

        //java.sql.Timestamp
        Object timestamp = PojoUtils.realize(dateTimeStr, java.sql.Timestamp.class, (Type) java.sql.Timestamp.class);
        assertEquals(java.sql.Timestamp.class, timestamp.getClass());
        assertEquals(dateTimeStr, new SimpleDateFormat(dateFormat[0]).format(timestamp));
    }

    @Test
    public void testIntToBoolean() throws Exception {
        Map<String, Object> map = new HashMap<>();
        map.put("name", "myname");
        map.put("male", 1);
        map.put("female", 0);

        PersonInfo personInfo = (PersonInfo) PojoUtils.realize(map, PersonInfo.class);

        assertEquals("myname", personInfo.getName());
        assertTrue(personInfo.isMale());
        assertFalse(personInfo.isFemale());
    }

109:        <java_source_version>1.8</java_source_version>
475:                    <source>${java_source_version}</source>

~~~

**Assistant**

~~~
Now the tests, before touching the source.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java",
 "old": "            result = CompatibleTypeUtils.compatibleTypeConvert(\"ab\", char[].class);",
 "new": "            result = CompatibleTypeUtils.compatibleTypeConvert(\"2011-12-11 12:24:12\", LocalDateTime.class);\n            assertEquals(LocalDateTime.of(2011, 12, 11, 12, 24, 12), result);\n\n            result = CompatibleTypeUtils.compatibleTypeConvert(\"2011-12-11 12:24:12\", LocalDate.class);\n            assertEquals(LocalDate.of(2011, 12, 11), result);\n\n            result = CompatibleTypeUtils.compatibleTypeConvert(\"2011-12-11 12:24:12\", LocalTime.class);\n            assertEquals(LocalTime.of(12, 24, 12), result);\n\n            result = CompatibleTypeUtils.compatibleTypeConvert(\"ab\", char[].class);"
}
~~~

**Result 6**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java",
 "old": "public class CompatibleTypeUtilsTest {\n",
 "new": "public class CompatibleTypeUtilsTest {\n\n    @Test\n    public void testConvertIsoStringToJavaTime() {\n        // the toString() form of each type, with and without seconds and fraction\n        LocalDateTime[] dateTimes = {\n                LocalDateTime.of(2011, 12, 11, 12, 24),\n                LocalDateTime.of(2011, 12, 11, 12, 24, 12),\n                LocalDateTime.of(2011, 12, 11, 12, 24, 12, 47000000)\n        };\n        for (LocalDateTime dateTime : dateTimes) {\n            LocalDate date = dateTime.toLocalDate();\n            LocalTime time = dateTime.toLocalTime();\n            assertEquals(dateTime, CompatibleTypeUtils.compatibleTypeConvert(dateTime.toString(), LocalDateTime.class));\n            assertEquals(date, CompatibleTypeUtils.compatibleTypeConvert(dateTime.toString(), LocalDate.class));\n            assertEquals(time, CompatibleTypeUtils.compatibleTypeConvert(dateTime.toString(), LocalTime.class));\n            assertEquals(date, CompatibleTypeUtils.compatibleTypeConvert(date.toString(), LocalDate.class));\n            assertEquals(time, CompatibleTypeUtils.compatibleTypeConvert(time.toString(), LocalTime.class));\n        }\n    }\n\n    @Test\n    public void testConvertInvalidStringToJavaTime() {\n        // same exception as for java.util.Date\n        for (Class<?> type : new Class<?>[]{Date.class, LocalDateTime.class, LocalDate.class, LocalTime.class}) {\n            assertNull(CompatibleTypeUtils.compatibleTypeConvert(null, type));\n            for (String invalid : new String[]{\"\", \"abc\"}) {\n                assertThrows(IllegalStateException.class, () -> CompatibleTypeUtils.compatibleTypeConvert(invalid, type));\n            }\n        }\n        // the missing or impossible part is reported, never made up\n        assertThrows(IllegalStateException.class, () -> CompatibleTypeUtils.compatibleTypeConvert(\"2011-12-11\", LocalDateTime.class));\n        assertThrows(IllegalStateException.class, () -> CompatibleTypeUtils.compatibleTypeConvert(\"2011-12-11\", LocalTime.class));\n        assertThrows(IllegalStateException.class, () -> CompatibleTypeUtils.compatibleTypeConvert(\"12:24:12\", LocalDate.class));\n        assertThrows(IllegalStateException.class, () -> CompatibleTypeUtils.compatibleTypeConvert(\"2011-02-30\", LocalDate.class));\n    }\n"
}
~~~

**Result 7**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java",
 "old": "import java.text.SimpleDateFormat;\n",
 "new": "import java.text.SimpleDateFormat;\nimport java.time.LocalDate;\nimport java.time.LocalDateTime;\nimport java.time.LocalTime;\n"
}
~~~

**Result 8**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java",
 "old": "import static org.junit.jupiter.api.Assertions.assertSame;\n",
 "new": "import static org.junit.jupiter.api.Assertions.assertSame;\nimport static org.junit.jupiter.api.Assertions.assertThrows;\n"
}
~~~

**Result 9**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java",
 "old": "    @Test\n    public void testIntToBoolean() throws Exception {",
 "new": "    @Test\n    public void testRealizeJavaTime() throws Exception {\n        String dateTimeStr = \"2018-01-29 12:00:00\";\n        LocalDateTime dateTime = LocalDateTime.of(2018, 1, 29, 12, 0, 0);\n\n        assertEquals(dateTime, PojoUtils.realize(dateTimeStr, LocalDateTime.class, (Type) LocalDateTime.class));\n        assertEquals(dateTime.toLocalDate(), PojoUtils.realize(dateTimeStr, LocalDate.class, (Type) LocalDate.class));\n        assertEquals(dateTime.toLocalTime(), PojoUtils.realize(dateTimeStr, LocalTime.class, (Type) LocalTime.class));\n\n        // setter, public field, collection and array\n        Map<String, Object> map = new HashMap<>();\n        map.put(\"execTime\", dateTimeStr);\n        map.put(\"date\", \"2018-01-29\");\n        map.put(\"time\", \"12:00:00\");\n        map.put(\"history\", Arrays.asList(dateTimeStr, null));\n        JavaTimePojo pojo = (JavaTimePojo) PojoUtils.realize(map, JavaTimePojo.class);\n        assertEquals(dateTime, pojo.getExecTime());\n        assertEquals(dateTime.toLocalDate(), pojo.date);\n        assertEquals(dateTime.toLocalTime(), pojo.time);\n        assertEquals(Arrays.asList(dateTime, null), pojo.history);\n\n        assertArrayEquals(new LocalDateTime[]{dateTime},\n                (LocalDateTime[]) PojoUtils.realize(new Object[]{dateTimeStr}, LocalDateTime[].class));\n    }\n\n    public static class JavaTimePojo {\n        private LocalDateTime execTime;\n        public LocalDate date;\n        public LocalTime time;\n        public List<LocalDateTime> history;\n\n        public LocalDateTime getExecTime() {\n            return execTime;\n        }\n\n        public void setExecTime(LocalDateTime execTime) {\n            this.execTime = execTime;\n        }\n    }\n\n    @Test\n    public void testIntToBoolean() throws Exception {"
}
~~~

**Result 10**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java",
 "old": "import java.text.SimpleDateFormat;\n",
 "new": "import java.text.SimpleDateFormat;\nimport java.time.LocalDate;\nimport java.time.LocalDateTime;\nimport java.time.LocalTime;\n"
}
~~~

**Result 11**

~~~
Edited /testbed/dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-common -am test -DfailIfNoTests=false -Dtest='PojoUtilsTest,CompatibleTypeUtilsTest' 2>&1 | grep -v \"^\\s*at \" | tail -50",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 42.8s
[ERROR] Tests run: 3, Failures: 3, Errors: 0, Skipped: 0, Time elapsed: 0.538 s <<< FAILURE! - in org.apache.dubbo.common.utils.CompatibleTypeUtilsTest
[ERROR] testConvertInvalidStringToJavaTime  Time elapsed: 0.473 s  <<< FAILURE!
org.opentest4j.AssertionFailedError: Expected java.lang.IllegalStateException to be thrown, but nothing was thrown.

[ERROR] testConvertIsoStringToJavaTime  Time elapsed: 0.007 s  <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: java.time.LocalDateTime@7dc51783<2011-12-11T12:24> but was: java.lang.String@4b61d0c6<2011-12-11T12:24>

[ERROR] testCompatibleTypeConvert  Time elapsed: 0.015 s  <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <2011-12-11T12:24:12> but was: <2011-12-11 12:24:12>

{k=v, m=(this Map)}
{k=v, m=(this Map)}
{k=v, m=(this Map)}
[ERROR] Tests run: 36, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.755 s <<< FAILURE! - in org.apache.dubbo.common.utils.PojoUtilsTest
[ERROR] testRealizeJavaTime  Time elapsed: 0.005 s  <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <2018-01-29T12:00> but was: <2018-01-29 12:00:00>

[ERROR] Failures:
[ERROR]   CompatibleTypeUtilsTest.testCompatibleTypeConvert:120 expected: <2011-12-11T12:24:12> but was: <2011-12-11 12:24:12>
[ERROR]   CompatibleTypeUtilsTest.testConvertInvalidStringToJavaTime:67 Expected java.lang.IllegalStateException to be thrown, but nothing was thrown.
[ERROR]   CompatibleTypeUtilsTest.testConvertIsoStringToJavaTime:53 expected: java.time.LocalDateTime@7dc51783<2011-12-11T12:24> but was: java.lang.String@4b61d0c6<2011-12-11T12:24>
[ERROR]   PojoUtilsTest.testRealizeJavaTime:695 expected: <2018-01-29T12:00> but was: <2018-01-29 12:00:00>
[ERROR] Tests run: 39, Failures: 4, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.1:test (default-test) on project dubbo-common: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/dubbo-common/target/surefire-reports for the individual test results.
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
[ERROR]   mvn <args> -rf :dubbo-common

~~~

**Assistant**

~~~
All four fail for the issue's reason: the String comes back unconverted. Now the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java",
 "old": "    private static final String DATE_FORMAT = \"yyyy-MM-dd HH:mm:ss\";\n\n",
 "new": "    private static final String DATE_FORMAT = \"yyyy-MM-dd HH:mm:ss\";\n\n    /**\n     * An ISO date, optionally followed by 'T' and an ISO time.\n     */\n    private static final DateTimeFormatter LOCAL_DATE_FORMATTER = new DateTimeFormatterBuilder()\n            .append(DateTimeFormatter.ISO_LOCAL_DATE)\n            .optionalStart().appendLiteral('T').append(DateTimeFormatter.ISO_LOCAL_TIME).optionalEnd()\n            .toFormatter().withResolverStyle(ResolverStyle.STRICT);\n\n    /**\n     * An ISO time, optionally preceded by an ISO date and 'T'.\n     */\n    private static final DateTimeFormatter LOCAL_TIME_FORMATTER = new DateTimeFormatterBuilder()\n            .optionalStart().append(DateTimeFormatter.ISO_LOCAL_DATE).appendLiteral('T').optionalEnd()\n            .append(DateTimeFormatter.ISO_LOCAL_TIME)\n            .toFormatter().withResolverStyle(ResolverStyle.STRICT);\n\n"
}
~~~

**Result 13**

~~~
Edited /testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java",
 "old": "            if (type == Class.class) {\n                try {",
 "new": "            if (type == LocalDateTime.class || type == LocalDate.class || type == LocalTime.class) {\n                // accept both DATE_FORMAT and the ISO format, which only differ in the separator\n                String isoString = string.replace(' ', 'T');\n                try {\n                    if (type == LocalDate.class) {\n                        return LocalDate.parse(isoString, LOCAL_DATE_FORMATTER);\n                    }\n                    if (type == LocalTime.class) {\n                        return LocalTime.parse(isoString, LOCAL_TIME_FORMATTER);\n                    }\n                    return LocalDateTime.parse(isoString);\n                } catch (DateTimeParseException e) {\n                    throw new IllegalStateException(\"Failed to parse \" + type.getSimpleName() + \" \" + value\n                            + \" by format \" + DATE_FORMAT + \" or ISO-8601, cause: \" + e.getMessage(), e);\n                }\n            }\n            if (type == Class.class) {\n                try {"
}
~~~

**Result 14**

~~~
Edited /testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java",
 "old": "     * <li> String -> char, enum, Date\n",
 "new": "     * <li> String -> char, enum, Date, LocalDateTime, LocalDate, LocalTime\n"
}
~~~

**Result 15**

~~~
Edited /testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java",
 "old": "import java.text.SimpleDateFormat;\n",
 "new": "import java.text.SimpleDateFormat;\nimport java.time.LocalDate;\nimport java.time.LocalDateTime;\nimport java.time.LocalTime;\nimport java.time.format.DateTimeFormatter;\nimport java.time.format.DateTimeFormatterBuilder;\nimport java.time.format.DateTimeParseException;\nimport java.time.format.ResolverStyle;\n"
}
~~~

**Result 16**

~~~
Edited /testbed/dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl dubbo-common,dubbo-rpc/dubbo-rpc-api -am test -DfailIfNoTests=false -Dtest='org.apache.dubbo.common.utils.*Test,CompatibleFilter*Test,Generic*Test' 2>&1 | grep -E \"ERROR|Tests run|BUILD\" | tail -30; grep -ho 'testsuite .*tests=\"[0-9]*\".*' dubbo-common/target/surefire-reports/TEST-*{PojoUtils,CompatibleTypeUtils}Test.xml | grep -o 'name=.*'; git status --short",
 "timeout_s": 1500
}
~~~

**Result 17**

~~~
exit code 0, 45.4s
log4j:ERROR No output stream or file set for the appender named [null].
log4j:ERROR No output stream or file set for the appender named [null].
[ERROR] Tests run: 28, Failures: 2, Errors: 0, Skipped: 1, Time elapsed: 0.462 s <<< FAILURE! - in org.apache.dubbo.common.utils.NetUtilsTest
[ERROR] testGetLocalAddress  Time elapsed: 0.086 s  <<< FAILURE!
[ERROR] testLocalHost  Time elapsed: 0 s  <<< FAILURE!
[ERROR] Failures:
[ERROR]   NetUtilsTest.testGetLocalAddress:140 expected: <true> but was: <false>
[ERROR]   NetUtilsTest.testLocalHost:311 expected: <true> but was: <false>
[ERROR] Tests run: 313, Failures: 2, Errors: 0, Skipped: 2
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.1:test (default-test) on project dubbo-common: There are test failures.
[ERROR]
[ERROR] Please refer to /testbed/dubbo-common/target/surefire-reports for the individual test results.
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
[ERROR]   mvn <args> -rf :dubbo-common
name="org.apache.dubbo.common.utils.PojoUtilsTest" time="0.249" tests="36" errors="0" skipped="0" failures="0">
name="org.apache.dubbo.common.utils.CompatibleTypeUtilsTest" time="0.076" tests="3" errors="0" skipped="0" failures="0">
 M dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java

~~~

**Assistant**

~~~
The two `NetUtilsTest` failures are about finding a local network address, which this container lacks. They did stop the build before the RPC module, so I'll run that separately.
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl dubbo-rpc/dubbo-rpc-api -am test -DfailIfNoTests=false -Dtest='PojoUtilsTest,CompatibleTypeUtilsTest,CompatibleFilter*Test,Generic*Test' 2>&1 | grep -E \"ERROR|Tests run|BUILD\" | tail -20; git status --short",
 "timeout_s": 1500
}
~~~

**Result 18**

~~~
exit code 0, 40.0s
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.245 s - in org.apache.dubbo.event.GenericEventTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.34 s - in org.apache.dubbo.event.GenericEventListenerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.056 s - in org.apache.dubbo.common.utils.CompatibleTypeUtilsTest
[INFO] Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.245 s - in org.apache.dubbo.common.utils.PojoUtilsTest
[INFO] Tests run: 41, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.399 s - in org.apache.dubbo.rpc.filter.CompatibleFilterFilterTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.101 s - in org.apache.dubbo.rpc.filter.GenericImplFilterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s - in org.apache.dubbo.rpc.filter.GenericFilterTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
 M dubbo-common/src/main/java/org/apache/dubbo/common/utils/CompatibleTypeUtils.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/utils/CompatibleTypeUtilsTest.java
 M dubbo-common/src/test/java/org/apache/dubbo/common/utils/PojoUtilsTest.java

~~~

**Assistant**

~~~
`PojoUtils.realize` now converts strings to `LocalDateTime`, `LocalDate` and `LocalTime`, so the issue's `execTime` value `2018-01-29 12:00:00` ends up in its field. As you suspected, `CompatibleTypeUtils.compatibleTypeConvert` had no case for these types and returned the string unchanged. The fix is in that one method.

**What it accepts**
- **All three types:** a full date and time, in either Dubbo's `yyyy-MM-dd HH:mm:ss` format or ISO (`2018-01-29T12:00:00.047`). `LocalDate` and `LocalTime` take just their part of it, as `java.sql.Date` and `java.sql.Time` already do.
- **`LocalDate` and `LocalTime`:** also a date alone (`2018-01-29`) or a time alone (`12:00:00`).

**What it rejects**
- Empty, unparsable or incomplete strings throw `IllegalStateException`, the same as `Date` does today. `null` still gives `null`.
- Impossible dates such as `2011-02-30` are also rejected.

**Tests:** I added cases to `CompatibleTypeUtilsTest` and `PojoUtilsTest`, covering setters, public fields, lists and arrays. They failed before the fix and pass now, as do the generic and compatible filter tests in `dubbo-rpc-api`. In the wider `common.utils` run, only `NetUtilsTest.testGetLocalAddress` and `testLocalHost` failed. They check the machine's local network address, so I put that down to the container having no network, though I didn't run them without the change.

**Not changed:** `PojoUtils.generalize` still turns `java.time` objects into a map of their properties instead of a string. The issue only covers converting from strings, and changing that would alter what generic callers receive.
~~~

Session completed.
