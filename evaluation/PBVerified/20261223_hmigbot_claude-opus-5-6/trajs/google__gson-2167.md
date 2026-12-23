# google__gson-2167

Local evaluation result: resolved.

Submitted patch SHA-256: `8c3d99a58db470c76e7894bfb771b1f5e1b98d703f07cd7fcbb01acd282038ec`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java; grep -rn "LinkedTreeMap\|LinkedHashTreeMap" --include=*.java . | grep -v "^./gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java"
~~~

**Result 1**

~~~
exit code 0, 0.6s
a1d2ebc8 Fix #1702: Gson.toJson creates CharSequence which does not implement toString (#1703)
4552db26 Prefer existing adapter for concurrent `Gson.getAdapter` calls (#2153)
a45c5573 Improve ArrayTypeAdapter for Object[] (#1716)
5f2513a4 Improve AppendableWriter performance (#1706)
a4290c52 Update CHANGELOG.md with 2.9.1 changes.
/*
 * Copyright (C) 2010 The Android Open Source Project
 * Copyright (C) 2012 Google Inc.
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

package com.google.gson.internal;

import java.io.IOException;
import java.io.InvalidObjectException;
import java.io.ObjectInputStream;
import java.io.ObjectStreamException;
import java.io.Serializable;
import java.util.AbstractMap;
import java.util.AbstractSet;
import java.util.Comparator;
import java.util.ConcurrentModificationException;
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.NoSuchElementException;
import java.util.Set;

/**
 * A map of comparable keys to values. Unlike {@code TreeMap}, this class uses
 * insertion order for iteration order. Comparison order is only used as an
 * optimization for efficient insertion and removal.
 *
 * <p>This implementation was derived from Android 4.1's TreeMap class.
 */
public final class LinkedTreeMap<K, V> extends AbstractMap<K, V> implements Serializable {
  @SuppressWarnings({ "unchecked", "rawtypes" }) // to avoid Comparable<Comparable<Comparable<...>>>
  private static final Comparator<Comparable> NATURAL_ORDER = new Comparator<Comparable>() {
    @Override public int compare(Comparable a, Comparable b) {
      return a.compareTo(b);
    }
  };

  Comparator<? super K> comparator;
  Node<K, V> root;
  int size = 0;
  int modCount = 0;

  // Used to preserve iteration order
  final Node<K, V> header = new Node<>();

  /**
   * Create a natural order, empty tree map whose keys must be mutually
   * comparable and non-null.
   */
  @SuppressWarnings("unchecked") // unsafe! this assumes K is comparable
  public LinkedTreeMap() {
    this((Comparator<? super K>) NATURAL_ORDER);
  }

  /**
   * Create a tree map ordered by {@code comparator}. This map's keys may only
   * be null if {@code comparator} permits.
   *
   * @param comparator the comparator to order elements with, or {@code null} to
   *     use the natural ordering.
   */
  @SuppressWarnings({ "unchecked", "rawtypes" }) // unsafe! if comparator is null, this assumes K is comparable
  public LinkedTreeMap(Comparator<? super K> comparator) {
    this.comparator = comparator != null
        ? comparator
        : (Comparator) NATURAL_ORDER;
  }

  @Override public int size() {
    return size;
  }

  @Override public V get(Object key) {
    Node<K, V> node = findByObject(key);
    return node != null ? node.value : null;
  }

  @Override public boolean containsKey(Object key) {
    return findByObject(key) != null;
  }

  @Override public V put(K key, V value) {
    if (key == null) {
      throw new NullPointerException("key == null");
    }
    Node<K, V> created = find(key, true);
    V result = created.value;
    created.value = value;
    return result;
  }

  @Override public void clear() {
    root = null;
    size = 0;
    modCount++;

    // Clear iteration order
    Node<K, V> header = this.header;
    header.next = header.prev = header;
  }

  @Override public V remove(Object key) {
    Node<K, V> node = removeInternalByKey(key);
    return node != null ? node.value : null;
  }

  /**
   * Returns the node at or adjacent to the given key, creating it if requested.
   *
   * @throws ClassCastException if {@code key} and the tree's keys aren't
   *     mutually comparable.
   */
  Node<K, V> find(K key, boolean create) {
    Comparator<? super K> comparator = this.comparator;
    Node<K, V> nearest = root;
    int comparison = 0;

    if (nearest != null) {
      // Micro-optimization: avoid polymorphic calls to Comparator.compare().
      @SuppressWarnings("unchecked") // Throws a ClassCastException below if there's trouble.
          Comparable<Object> comparableKey = (comparator == NATURAL_ORDER)
          ? (Comparable<Object>) key
          : null;

      while (true) {
        comparison = (comparableKey != null)
            ? comparableKey.compareTo(nearest.key)
            : comparator.compare(key, nearest.key);

        // We found the requested key.
        if (comparison == 0) {
          return nearest;
        }

        // If it exists, the key is in a subtree. Go deeper.
        Node<K, V> child = (comparison < 0) ? nearest.left : nearest.right;
        if (child == null) {
          break;
        }

        nearest = child;
      }
    }

    // The key doesn't exist in this tree.
    if (!create) {
      return null;
    }

    // Create the node and add it to the tree or the table.
    Node<K, V> header = this.header;
    Node<K, V> created;
    if (nearest == null) {
      // Check that the value is comparable if we didn't do any comparisons.
      if (comparator == NATURAL_ORDER && !(key instanceof Comparable)) {
        throw new ClassCastException(key.getClass().getName() + " is not Comparable");
      }
      created = new Node<>(nearest, key, header, header.prev);
      root = created;
    } else {
      created = new Node<>(nearest, key, header, header.prev);
      if (comparison < 0) { // nearest.key is higher
        nearest.left = created;
      } else { // comparison > 0, nearest.key is lower
        nearest.right = created;
      }
      rebala
...[5129 characters omitted]...
lta == 0 && !insert)) {
          rotateRight(node); // AVL left left
        } else {
          assert (leftDelta == -1);
          rotateLeft(left); // AVL left right
          rotateRight(node);
        }
        if (insert) {
          break; // no further rotations will be necessary
        }

      } else if (delta == 0) {
        node.height = leftHeight + 1; // leftHeight == rightHeight
        if (insert) {
          break; // the insert caused balance, so rebalancing is done!
        }

      } else {
        assert (delta == -1 || delta == 1);
        node.height = Math.max(leftHeight, rightHeight) + 1;
        if (!insert) {
          break; // the height hasn't changed, so rebalancing is done!
        }
      }
    }
  }

  /**
   * Rotates the subtree so that its root's right child is the new root.
   */
  private void rotateLeft(Node<K, V> root) {
    Node<K, V> left = root.left;
    Node<K, V> pivot = root.right;
    Node<K, V> pivotLeft = pivot.left;
    Node<K, V> pivotRight = pivot.right;

    // move the pivot's left child to the root's right
    root.right = pivotLeft;
    if (pivotLeft != null) {
      pivotLeft.parent = root;
    }

    replaceInParent(root, pivot);

    // move the root to the pivot's left
    pivot.left = root;
    root.parent = pivot;

    // fix heights
    root.height = Math.max(left != null ? left.height : 0,
        pivotLeft != null ? pivotLeft.height : 0) + 1;
    pivot.height = Math.max(root.height,
        pivotRight != null ? pivotRight.height : 0) + 1;
  }

  /**
   * Rotates the subtree so that its root's left child is the new root.
   */
  private void rotateRight(Node<K, V> root) {
    Node<K, V> pivot = root.left;
    Node<K, V> right = root.right;
    Node<K, V> pivotLeft = pivot.left;
    Node<K, V> pivotRight = pivot.right;

    // move the pivot's right child to the root's left
    root.left = pivotRight;
    if (pivotRight != null) {
      pivotRight.parent = root;
    }

    replaceInParent(root, pivot);

    // move the root to the pivot's right
    pivot.right = root;
    root.parent = pivot;

    // fixup heights
    root.height = Math.max(right != null ? right.height : 0,
        pivotRight != null ? pivotRight.height : 0) + 1;
    pivot.height = Math.max(root.height,
        pivotLeft != null ? pivotLeft.height : 0) + 1;
  }

  private EntrySet entrySet;
  private KeySet keySet;

  @Override public Set<Entry<K, V>> entrySet() {
    EntrySet result = entrySet;
    return result != null ? result : (entrySet = new EntrySet());
  }

  @Override public Set<K> keySet() {
    KeySet result = keySet;
    return result != null ? result : (keySet = new KeySet());
  }

  static final class Node<K, V> implements Entry<K, V> {
    Node<K, V> parent;
    Node<K, V> left;
    Node<K, V> right;
    Node<K, V> next;
    Node<K, V> prev;
    final K key;
    V value;
    int height;

    /** Create the header entry */
    Node() {
      key = null;
      next = prev = this;
    }

    /** Create a regular entry */
    Node(Node<K, V> parent, K key, Node<K, V> next, Node<K, V> prev) {
      this.parent = parent;
      this.key = key;
      this.height = 1;
      this.next = next;
      this.prev = prev;
      prev.next = this;
      next.prev = this;
    }

    @Override public K getKey() {
      return key;
    }

    @Override public V getValue() {
      return value;
    }

    @Override public V setValue(V value) {
      V oldValue = this.value;
      this.value = value;
      return oldValue;
    }

    @SuppressWarnings("rawtypes")
    @Override public boolean equals(Object o) {
      if (o instanceof Entry) {
        Entry other = (Entry) o;
        return (key == null ? other.getKey() == null : key.equals(other.getKey()))
            && (value == null ? other.getValue() == null : value.equals(other.getValue()));
      }
      return false;
    }

    @Override public int hashCode() {
      return (key == null ? 0 : key.hashCode())
          ^ (value == null ? 0 : value.hashCode());
    }

    @Override public String toString() {
      return key + "=" + value;
    }

    /**
     * Returns the first node in this subtree.
     */
    public Node<K, V> first() {
      Node<K, V> node = this;
      Node<K, V> child = node.left;
      while (child != null) {
        node = child;
        child = node.left;
      }
      return node;
    }

    /**
     * Returns the last node in this subtree.
     */
    public Node<K, V> last() {
      Node<K, V> node = this;
      Node<K, V> child = node.right;
      while (child != null) {
        node = child;
        child = node.right;
      }
      return node;
    }
  }

  private abstract class LinkedTreeMapIterator<T> implements Iterator<T> {
    Node<K, V> next = header.next;
    Node<K, V> lastReturned = null;
    int expectedModCount = modCount;

    LinkedTreeMapIterator() {
    }

    @Override public final boolean hasNext() {
      return next != header;
    }

    final Node<K, V> nextNode() {
      Node<K, V> e = next;
      if (e == header) {
        throw new NoSuchElementException();
      }
      if (modCount != expectedModCount) {
        throw new ConcurrentModificationException();
      }
      next = e.next;
      return lastReturned = e;
    }

    @Override public final void remove() {
      if (lastReturned == null) {
        throw new IllegalStateException();
      }
      removeInternal(lastReturned, true);
      lastReturned = null;
      expectedModCount = modCount;
    }
  }

  class EntrySet extends AbstractSet<Entry<K, V>> {
    @Override public int size() {
      return size;
    }

    @Override public Iterator<Entry<K, V>> iterator() {
      return new LinkedTreeMapIterator<Entry<K, V>>() {
        @Override public Entry<K, V> next() {
          return nextNode();
        }
      };
    }

    @Override public boolean contains(Object o) {
      return o instanceof Entry && findByEntry((Entry<?, ?>) o) != null;
    }

    @Override public boolean remove(Object o) {
      if (!(o instanceof Entry)) {
        return false;
      }

      Node<K, V> node = findByEntry((Entry<?, ?>) o);
      if (node == null) {
        return false;
      }
      removeInternal(node, true);
      return true;
    }

    @Override public void clear() {
      LinkedTreeMap.this.clear();
    }
  }

  final class KeySet extends AbstractSet<K> {
    @Override public int size() {
      return size;
    }

    @Override public Iterator<K> iterator() {
      return new LinkedTreeMapIterator<K>() {
        @Override public K next() {
          return nextNode().key;
        }
      };
    }

    @Override public boolean contains(Object o) {
      return containsKey(o);
    }

    @Override public boolean remove(Object key) {
      return removeInternalByKey(key) != null;
    }

    @Override public void clear() {
      LinkedTreeMap.this.clear();
    }
  }

  /**
   * If somebody is unlucky enough to have to serialize one of these, serialize
   * it as a LinkedHashMap so that they won't need Gson on the other side to
   * deserialize it. Using serialization defeats our DoS defence, so most apps
   * shouldn't use it.
   */
  private Object writeReplace() throws ObjectStreamException {
    return new LinkedHashMap<>(this);
  }

  private void readObject(ObjectInputStream in) throws IOException {
    // Don't permit directly deserializing this class; writeReplace() should have written a replacement
    throw new InvalidObjectException("Deserialization is unsupported");
  }
}
./gson/src/main/java/com/google/gson/JsonObject.java:19:import com.google.gson.internal.LinkedTreeMap;
./gson/src/main/java/com/google/gson/JsonObject.java:33:  private final LinkedTreeMap<String, JsonElement> members = new LinkedTreeMap<>();
./gson/src/main/java/com/google/gson/internal/bind/ObjectTypeAdapter.java:24:import com.google.gson.internal.LinkedTreeMap;
./gson/src/main/java/com/google/gson/internal/bind/ObjectTypeAdapter.java:85:        return new LinkedTreeMap<>();
./gson/src/main/java/com/google/gson/internal/ConstructorConstructor.java:333:            return (T) new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:35:public final class LinkedTreeMapTest extends TestCase {
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:38:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:47:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:60:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:69:    LinkedTreeMap<Object, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:77:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:83:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:89:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:101:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:109:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:124:    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:134:    LinkedTreeMap<String, Integer> map1 = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:140:    LinkedTreeMap<String, Integer> map2 = new LinkedTreeMap<>();
./gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java:152:    Map<String, Integer> map = new LinkedTreeMap<>();

~~~

#### 2. bash

~~~
cd /testbed; cat gson/src/main/java/com/google/gson/JsonObject.java gson/src/test/java/com/google/gson/JsonObjectTest.java gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java; cat gson/src/main/java/com/google/gson/JsonArray.java | grep -n "null" ; ls gson/src/test/java/com/google/gson gson/src/test/java/com/google/gson/internal
~~~

**Result 2**

~~~
exit code 0, 0.3s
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

package com.google.gson;

import com.google.gson.internal.LinkedTreeMap;

import java.util.Map;
import java.util.Set;

/**
 * A class representing an object type in Json. An object consists of name-value pairs where names
 * are strings, and values are any other type of {@link JsonElement}. This allows for a creating a
 * tree of JsonElements. The member elements of this object are maintained in order they were added.
 *
 * @author Inderjeet Singh
 * @author Joel Leitch
 */
public final class JsonObject extends JsonElement {
  private final LinkedTreeMap<String, JsonElement> members = new LinkedTreeMap<>();

  /**
   * Creates a deep copy of this element and all its children
   * @since 2.8.2
   */
  @Override
  public JsonObject deepCopy() {
    JsonObject result = new JsonObject();
    for (Map.Entry<String, JsonElement> entry : members.entrySet()) {
      result.add(entry.getKey(), entry.getValue().deepCopy());
    }
    return result;
  }

  /**
   * Adds a member, which is a name-value pair, to self. The name must be a String, but the value
   * can be an arbitrary JsonElement, thereby allowing you to build a full tree of JsonElements
   * rooted at this node.
   *
   * @param property name of the member.
   * @param value the member object.
   */
  public void add(String property, JsonElement value) {
    members.put(property, value == null ? JsonNull.INSTANCE : value);
  }

  /**
   * Removes the {@code property} from this {@link JsonObject}.
   *
   * @param property name of the member that should be removed.
   * @return the {@link JsonElement} object that is being removed.
   * @since 1.3
   */
  public JsonElement remove(String property) {
    return members.remove(property);
  }

  /**
   * Convenience method to add a primitive member. The specified value is converted to a
   * JsonPrimitive of String.
   *
   * @param property name of the member.
   * @param value the string value associated with the member.
   */
  public void addProperty(String property, String value) {
    add(property, value == null ? JsonNull.INSTANCE : new JsonPrimitive(value));
  }

  /**
   * Convenience method to add a primitive member. The specified value is converted to a
   * JsonPrimitive of Number.
   *
   * @param property name of the member.
   * @param value the number value associated with the member.
   */
  public void addProperty(String property, Number value) {
    add(property, value == null ? JsonNull.INSTANCE : new JsonPrimitive(value));
  }

  /**
   * Convenience method to add a boolean member. The specified value is converted to a
   * JsonPrimitive of Boolean.
   *
   * @param property name of the member.
   * @param value the number value associated with the member.
   */
  public void addProperty(String property, Boolean value) {
    add(property, value == null ? JsonNull.INSTANCE : new JsonPrimitive(value));
  }

  /**
   * Convenience method to add a char member. The specified value is converted to a
   * JsonPrimitive of Character.
   *
   * @param property name of the member.
   * @param value the number value associated with the member.
   */
  public void addProperty(String property, Character value) {
    add(property, value == null ? JsonNull.INSTANCE : new JsonPrimitive(value));
  }

  /**
   * Returns a set of members of this object. The set is ordered, and the order is in which the
   * elements were added.
   *
   * @return a set of members of this object.
   */
  public Set<Map.Entry<String, JsonElement>> entrySet() {
    return members.entrySet();
  }

  /**
   * Returns a set of members key values.
   *
   * @return a set of member keys as Strings
   * @since 2.8.1
   */
  public Set<String> keySet() {
    return members.keySet();
  }

  /**
   * Returns the number of key/value pairs in the object.
   *
   * @return the number of key/value pairs in the object.
   */
  public int size() {
    return members.size();
  }

  /**
   * Convenience method to check if a member with the specified name is present in this object.
   *
   * @param memberName name of the member that is being checked for presence.
   * @return true if there is a member with the specified name, false otherwise.
   */
  public boolean has(String memberName) {
    return members.containsKey(memberName);
  }

  /**
   * Returns the member with the specified name.
   *
   * @param memberName name of the member that is being requested.
   * @return the member matching the name. Null if no such member exists.
   */
  public JsonElement get(String memberName) {
    return members.get(memberName);
  }

  /**
   * Convenience method to get the specified member as a JsonPrimitive element.
   *
   * @param memberName name of the member being requested.
   * @return the JsonPrimitive corresponding to the specified member.
   */
  public JsonPrimitive getAsJsonPrimitive(String memberName) {
    return (JsonPrimitive) members.get(memberName);
  }

  /**
   * Convenience method to get the specified member as a JsonArray.
   *
   * @param memberName name of the member being requested.
   * @return the JsonArray corresponding to the specified member.
   */
  public JsonArray getAsJsonArray(String memberName) {
    return (JsonArray) members.get(memberName);
  }

  /**
   * Convenience method to get the specified member as a JsonObject.
   *
   * @param memberName name of the member being requested.
   * @return the JsonObject
...[3200 characters omitted]...
ertyName);
    assertNotNull(jsonElement);
    assertEquals(value, jsonElement.getAsString());
  }

  public void testAddingCharacterProperties() throws Exception {
    String propertyName = "property";
    char value = 'a';

    JsonObject jsonObj = new JsonObject();
    jsonObj.addProperty(propertyName, value);

    assertTrue(jsonObj.has(propertyName));

    JsonElement jsonElement = jsonObj.get(propertyName);
    assertNotNull(jsonElement);
    assertEquals(String.valueOf(value), jsonElement.getAsString());

    @SuppressWarnings("deprecation")
    char character = jsonElement.getAsCharacter();
    assertEquals(value, character);
  }

  /**
   * From bug report http://code.google.com/p/google-gson/issues/detail?id=182
   */
  public void testPropertyWithQuotes() {
    JsonObject jsonObj = new JsonObject();
    jsonObj.add("a\"b", new JsonPrimitive("c\"d"));
    String json = new Gson().toJson(jsonObj);
    assertEquals("{\"a\\\"b\":\"c\\\"d\"}", json);
  }

  /**
   * From issue 227.
   */
  public void testWritePropertyWithEmptyStringName() {
    JsonObject jsonObj = new JsonObject();
    jsonObj.add("", new JsonPrimitive(true));
    assertEquals("{\"\":true}", new Gson().toJson(jsonObj));

  }

  public void testReadPropertyWithEmptyStringName() {
    JsonObject jsonObj = JsonParser.parseString("{\"\":true}").getAsJsonObject();
    assertEquals(true, jsonObj.get("").getAsBoolean());
  }

  public void testEqualsOnEmptyObject() {
    MoreAsserts.assertEqualsAndHashCode(new JsonObject(), new JsonObject());
  }

  public void testEqualsNonEmptyObject() {
    JsonObject a = new JsonObject();
    JsonObject b = new JsonObject();

    assertEquals(a, a);

    a.add("foo", new JsonObject());
    assertFalse(a.equals(b));
    assertFalse(b.equals(a));

    b.add("foo", new JsonObject());
    MoreAsserts.assertEqualsAndHashCode(a, b);

    a.add("bar", new JsonObject());
    assertFalse(a.equals(b));
    assertFalse(b.equals(a));

    b.add("bar", JsonNull.INSTANCE);
    assertFalse(a.equals(b));
    assertFalse(b.equals(a));
  }

  public void testSize() {
    JsonObject o = new JsonObject();
    assertEquals(0, o.size());

    o.add("Hello", new JsonPrimitive(1));
    assertEquals(1, o.size());

    o.add("Hi", new JsonPrimitive(1));
    assertEquals(2, o.size());

    o.remove("Hello");
    assertEquals(1, o.size());
  }

  public void testDeepCopy() {
    JsonObject original = new JsonObject();
    JsonArray firstEntry = new JsonArray();
    original.add("key", firstEntry);

    JsonObject copy = original.deepCopy();
    firstEntry.add(new JsonPrimitive("z"));

    assertEquals(1, original.get("key").getAsJsonArray().size());
    assertEquals(0, copy.get("key").getAsJsonArray().size());
  }

  /**
   * From issue 941
   */
  public void testKeySet() {
    JsonObject a = new JsonObject();

    a.add("foo", new JsonArray());
    a.add("bar", new JsonObject());

    assertEquals(2, a.size());
    assertEquals(2, a.keySet().size());
    assertTrue(a.keySet().contains("foo"));
    assertTrue(a.keySet().contains("bar"));
  }
}
/*
 * Copyright (C) 2012 Google Inc.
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

package com.google.gson.internal;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Iterator;
import java.util.Map;
import java.util.Random;

import junit.framework.TestCase;

import com.google.gson.common.MoreAsserts;

public final class LinkedTreeMapTest extends TestCase {

  public void testIterationOrder() {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    map.put("a", "android");
    map.put("c", "cola");
    map.put("b", "bbq");
    assertIterationOrder(map.keySet(), "a", "c", "b");
    assertIterationOrder(map.values(), "android", "cola", "bbq");
  }

  public void testRemoveRootDoesNotDoubleUnlink() {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    map.put("a", "android");
    map.put("c", "cola");
    map.put("b", "bbq");
    Iterator<Map.Entry<String,String>> it = map.entrySet().iterator();
    it.next();
    it.next();
    it.next();
    it.remove();
    assertIterationOrder(map.keySet(), "a", "c");
  }

  public void testPutNullKeyFails() {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    try {
      map.put(null, "android");
      fail();
    } catch (NullPointerException expected) {
    }
  }

  public void testPutNonComparableKeyFails() {
    LinkedTreeMap<Object, String> map = new LinkedTreeMap<>();
    try {
      map.put(new Object(), "android");
      fail();
    } catch (ClassCastException expected) {}
  }

  public void testContainsNonComparableKeyReturnsFalse() {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    map.put("a", "android");
    assertFalse(map.containsKey(new Object()));
  }

  public void testContainsNullKeyIsAlwaysFalse() {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    map.put("a", "android");
    assertFalse(map.containsKey(null));
  }

  public void testPutOverrides() throws Exception {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    assertNull(map.put("d", "donut"));
    assertNull(map.put("e", "eclair"));
    assertNull(map.put("f", "froyo"));
    assertEquals(3, map.size());

    assertEquals("donut", map.get("d"));
    assertEquals("donut", map.put("d", "done"));
    assertEquals(3, map.size());
  }

  public void testEmptyStringValues() {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    map.put("a", "");
    assertTrue(map.containsKey("a"));
    assertEquals("", map.get("a"));
  }

  public void testLargeSetOfRandomKeys() throws Exception {
    Random random = new Random(1367593214724L);
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    String[] keys = new String[1000];
    for (int i = 0; i < keys.length; i++) {
      keys[i] = Integer.toString(Math.abs(random.nextInt()), 36) + "-" + i;
      map.put(keys[i], "" + i);
    }

    for (int i = 0; i < keys.length; i++) {
      String key = keys[i];
      assertTrue(map.containsKey(key));
      assertEquals("" + i, map.get(key));
    }
  }

  public void testClear() {
    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();
    map.put("a", "android");
    map.put("c", "cola");
    map.put("b", "bbq");
    map.clear();
    assertIterationOrder(map.keySet());
    assertEquals(0, map.size());
  }

  public void testEqualsAndHashCode() throws Exception {
    LinkedTreeMap<String, Integer> map1 = new LinkedTreeMap<>();
    map1.put("A", 1);
    map1.put("B", 2);
    map1.put("C", 3);
    map1.put("D", 4);

    LinkedTreeMap<String, Integer> map2 = new LinkedTreeMap<>();
    map2.put("C", 3);
    map2.put("B", 2);
    map2.put("D", 4);
    map2.put("A", 1);

    MoreAsserts.assertEqualsAndHashCode(map1, map2);
  }

  public void testJavaSerialization() throws IOException, ClassNotFoundException {
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    ObjectOutputStream objOut = new ObjectOutputStream(out);
    Map<String, Integer> map = new LinkedTreeMap<>();
    map.put("a", 1);
    objOut.writeObject(map);
    objOut.close();

    ObjectInputStream objIn = new ObjectInputStream(new ByteArrayInputStream(out.toByteArray()));
    @SuppressWarnings("unchecked")
    Map<String, Integer> deserialized = (Map<String, Integer>) objIn.readObject();
    assertEquals(Collections.singletonMap("a", 1), deserialized);
  }

  @SafeVarargs
  private final <T> void assertIterationOrder(Iterable<T> actual, T... expected) {
    ArrayList<T> actualList = new ArrayList<>();
    for (T t : actual) {
      actualList.add(t);
    }
    assertEquals(Arrays.asList(expected), actualList);
  }
}
69:    elements.add(bool == null ? JsonNull.INSTANCE : new JsonPrimitive(bool));
78:    elements.add(character == null ? JsonNull.INSTANCE : new JsonPrimitive(character));
87:    elements.add(number == null ? JsonNull.INSTANCE : new JsonPrimitive(number));
96:    elements.add(string == null ? JsonNull.INSTANCE : new JsonPrimitive(string));
105:    if (element == null) {
122:   *   Element can be null.
gson/src/test/java/com/google/gson:
CommentsTest.java
DefaultInetAddressTypeAdapterTest.java
DefaultMapJsonSerializerTest.java
ExposeAnnotationExclusionStrategyTest.java
FieldAttributesTest.java
FieldNamingPolicyTest.java
GenericArrayTypeTest.java
GsonBuilderTest.java
GsonTest.java
GsonTypeAdapterTest.java
InnerClassExclusionStrategyTest.java
JavaSerializationTest.java
JsonArrayTest.java
JsonNullTest.java
JsonObjectTest.java
JsonParserParameterizedTest.java
JsonParserTest.java
JsonPrimitiveTest.java
JsonStreamParserTest.java
LongSerializationPolicyTest.java
MixedStreamTest.java
MockExclusionStrategy.java
ObjectTypeAdapterParameterizedTest.java
ObjectTypeAdapterTest.java
OverrideCoreTypeAdaptersTest.java
ParameterizedTypeFixtures.java
ParameterizedTypeTest.java
PrimitiveTypeAdapter.java
ToNumberPolicyTest.java
TypeAdapterTest.java
VersionExclusionStrategyTest.java
common
functional
internal
metrics
reflect
regression
stream

gson/src/test/java/com/google/gson/internal:
ConstructorConstructorTest.java
GsonBuildConfigTest.java
GsonTypesTest.java
JavaVersionTest.java
LazilyParsedNumberTest.java
LinkedTreeMapTest.java
StreamsTest.java
UnsafeAllocatorInstantiationTest.java
bind
sql

~~~

**Solver note**

~~~
The JsonObject map is shared with plain Map deserialisation, where nulls must stay allowed, so the null restriction needs to be opt-in per map. I'm writing the tests first.


~~~

#### 3. bash

~~~
cd /testbed; sed -n 17,75p gson/src/test/java/com/google/gson/JsonObjectTest.java; git log --oneline -- gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java | head; grep -n "header\|new Node" gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java
~~~

**Result 3**

~~~
exit code 0, 0.3s
package com.google.gson;

import com.google.gson.common.MoreAsserts;

import junit.framework.TestCase;

/**
 * Unit test for the {@link JsonObject} class.
 *
 * @author Joel Leitch
 */
public class JsonObjectTest extends TestCase {

  public void testAddingAndRemovingObjectProperties() throws Exception {
    JsonObject jsonObj = new JsonObject();
    String propertyName = "property";
    assertFalse(jsonObj.has(propertyName));
    assertNull(jsonObj.get(propertyName));

    JsonPrimitive value = new JsonPrimitive("blah");
    jsonObj.add(propertyName, value);
    assertEquals(value, jsonObj.get(propertyName));

    JsonElement removedElement = jsonObj.remove(propertyName);
    assertEquals(value, removedElement);
    assertFalse(jsonObj.has(propertyName));
    assertNull(jsonObj.get(propertyName));
  }

  public void testAddingNullPropertyValue() throws Exception {
    String propertyName = "property";
    JsonObject jsonObj = new JsonObject();
    jsonObj.add(propertyName, null);

    assertTrue(jsonObj.has(propertyName));

    JsonElement jsonElement = jsonObj.get(propertyName);
    assertNotNull(jsonElement);
    assertTrue(jsonElement.isJsonNull());
  }

  public void testAddingNullOrEmptyPropertyName() throws Exception {
    JsonObject jsonObj = new JsonObject();
    try {
      jsonObj.add(null, JsonNull.INSTANCE);
      fail("Should not allow null property names.");
    } catch (NullPointerException expected) { }

    jsonObj.add("", JsonNull.INSTANCE);
    jsonObj.add("   \t", JsonNull.INSTANCE);
  }

  public void testAddingBooleanProperties() throws Exception {
    String propertyName = "property";
    JsonObject jsonObj = new JsonObject();
    jsonObj.addProperty(propertyName, true);

    assertTrue(jsonObj.has(propertyName));

4dda4ec5 Use diamond operator when creating generic instances (#2104)
dc28951f Change target Java version to 7 (#2043)
e6fae590 Prevent Java deserialization of internal classes (#1991)
361292f1 Fix warnings
f88eee09 removed some eclipse warnings
f29d5bc3 Create a LinkedTreeMap based on the LinkedHashTreeMap; however, removed all the hashing from it as resorted to a single tree. The insertion order is still preserved.
af6aa5f7 Use the LinkedHashTreeMap instead of LinkedTreeMap and delete the LinkedTreeMap version.
3f2efac9 Stop blowing up on a null key, but rather return that the element is not found.
14f16e2d Adding Red-Black Tree implementation and tying it into the Gson bindings.
2fef8379 Optimizations and bug fixes for LinkedHashTreeMap.
55:  final Node<K, V> header = new Node<>();
109:    Node<K, V> header = this.header;
110:    header.next = header.prev = header;
162:    Node<K, V> header = this.header;
169:      created = new Node<>(nearest, key, header, header.prev);
172:      created = new Node<>(nearest, key, header, header.prev);
452:    /** Create the header entry */
530:    Node<K, V> next = header.next;
538:      return next != header;
543:      if (e == header) {

~~~

#### 4. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java",
 "old": "  public void testContainsNonComparableKeyReturnsFalse() {",
 "new": "  public void testPutNullValue() {\n    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();\n    map.put(\"a\", null);\n    assertEquals(1, map.size());\n    assertTrue(map.containsKey(\"a\"));\n    assertNull(map.get(\"a\"));\n  }\n\n  public void testPutNullValue_Forbidden() {\n    LinkedTreeMap<String, String> map = new LinkedTreeMap<>(false);\n    try {\n      map.put(\"a\", null);\n      fail();\n    } catch (NullPointerException e) {\n      assertEquals(\"value == null\", e.getMessage());\n    }\n    assertEquals(0, map.size());\n    assertFalse(map.containsKey(\"a\"));\n    assertNull(map.get(\"a\"));\n  }\n\n  public void testPutNullValue_ForbiddenKeepsExistingValue() {\n    LinkedTreeMap<String, String> map = new LinkedTreeMap<>(false);\n    map.put(\"a\", \"1\");\n    try {\n      map.put(\"a\", null);\n      fail();\n    } catch (NullPointerException e) {\n      assertEquals(\"value == null\", e.getMessage());\n    }\n    assertEquals(1, map.size());\n    assertEquals(\"1\", map.get(\"a\"));\n  }\n\n  public void testEntrySetValueNull() {\n    LinkedTreeMap<String, String> map = new LinkedTreeMap<>();\n    map.put(\"a\", \"1\");\n    Map.Entry<String, String> entry = map.entrySet().iterator().next();\n    assertEquals(\"a\", entry.getKey());\n    assertEquals(\"1\", entry.getValue());\n    assertEquals(\"1\", entry.setValue(null));\n    assertNull(entry.getValue());\n\n    assertTrue(map.containsKey(\"a\"));\n    assertNull(map.get(\"a\"));\n  }\n\n  public void testEntrySetValueNull_Forbidden() {\n    LinkedTreeMap<String, String> map = new LinkedTreeMap<>(false);\n    map.put(\"a\", \"1\");\n    map.put(\"b\", \"2\");\n    // Covers both the root node and a child node\n    for (Map.Entry<String, String> entry : map.entrySet()) {\n      String oldValue = entry.getValue();\n      try {\n        entry.setValue(null);\n        fail();\n      } catch (NullPointerException e) {\n        assertEquals(\"value == null\", e.getMessage());\n      }\n      assertEquals(oldValue, entry.getValue());\n      assertEquals(oldValue, map.get(entry.getKey()));\n    }\n  }\n\n  public void testContainsNonComparableKeyReturnsFalse() {"
}
~~~

**Result 4**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/JsonObjectTest.java",
 "old": "    assertTrue(a.keySet().contains(\"bar\"));\n  }\n}",
 "new": "    assertTrue(a.keySet().contains(\"bar\"));\n  }\n\n  public void testEntrySet() {\n    JsonObject o = new JsonObject();\n    assertEquals(0, o.entrySet().size());\n\n    o.addProperty(\"b\", true);\n    o.add(\"a\", null);\n    assertEquals(2, o.entrySet().size());\n\n    Iterator<Map.Entry<String, JsonElement>> iterator = o.entrySet().iterator();\n    Map.Entry<String, JsonElement> first = iterator.next();\n    assertEquals(\"b\", first.getKey());\n    assertEquals(new JsonPrimitive(true), first.getValue());\n    Map.Entry<String, JsonElement> second = iterator.next();\n    assertEquals(\"a\", second.getKey());\n    assertEquals(JsonNull.INSTANCE, second.getValue());\n    assertFalse(iterator.hasNext());\n\n    assertEquals(new JsonPrimitive(true), first.setValue(new JsonPrimitive(\"x\")));\n    assertEquals(new JsonPrimitive(\"x\"), o.get(\"b\"));\n\n    // JsonNull, in contrast to Java null, is permitted\n    first.setValue(JsonNull.INSTANCE);\n    assertEquals(JsonNull.INSTANCE, o.get(\"b\"));\n  }\n\n  public void testEntrySetSetValueNull() {\n    JsonObject created = new JsonObject();\n    created.addProperty(\"test\", 1);\n    JsonObject parsed = JsonParser.parseString(\"{\\\"test\\\":1}\").getAsJsonObject();\n\n    for (JsonObject o : new JsonObject[] {created, created.deepCopy(), parsed}) {\n      Map.Entry<String, JsonElement> entry = o.entrySet().iterator().next();\n      try {\n        entry.setValue(null);\n        fail();\n      } catch (NullPointerException e) {\n        assertEquals(\"value == null\", e.getMessage());\n      }\n      assertTrue(o.has(\"test\"));\n      assertEquals(\"1\", o.getAsJsonPrimitive(\"test\").toString());\n    }\n  }\n}"
}
~~~

**Result 5**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/JsonObjectTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/gson/src/test/java/com/google/gson/JsonObjectTest.java",
 "old": "import com.google.gson.common.MoreAsserts;\n\nimport junit",
 "new": "import com.google.gson.common.MoreAsserts;\n\nimport java.util.Iterator;\nimport java.util.Map;\n\nimport junit"
}
~~~

**Result 6**

~~~
Edited /testbed/gson/src/test/java/com/google/gson/JsonObjectTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl gson -am -DskipTests -Dmaven.test.skip=true compile 2>&1 | tail -20\nCP=gson/target/classes:$(find ~/.m2 -name 'junit-4*.jar' -o -name 'hamcrest-core*.jar' | tr '\\n' ':')\nmkdir -p /tmp/red && javac -nowarn -d /tmp/red -cp $CP gson/src/test/java/com/google/gson/JsonObjectTest.java gson/src/test/java/com/google/gson/common/MoreAsserts.java && java -cp /tmp/red:$CP org.junit.runner.JUnitCore com.google.gson.JsonObjectTest | grep -v \"^\tat [js]\"; git status --short",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 8.7s
Exception in thread "main" java.lang.UnsupportedClassVersionError: com/google/gson/JsonObjectTest has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0
	at java.base/java.lang.ClassLoader.defineClass1(Native Method)
	at java.base/java.lang.ClassLoader.defineClass(ClassLoader.java:1022)
	at java.base/java.security.SecureClassLoader.defineClass(SecureClassLoader.java:174)
	at java.base/jdk.internal.loader.BuiltinClassLoader.defineClass(BuiltinClassLoader.java:800)
	at java.base/jdk.internal.loader.BuiltinClassLoader.findClassOnClassPathOrNull(BuiltinClassLoader.java:698)
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClassOrNull(BuiltinClassLoader.java:621)
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:579)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:178)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:527)
	at java.base/java.lang.Class.forName0(Native Method)
	at java.base/java.lang.Class.forName(Class.java:398)
	at org.junit.internal.Classes.getClass(Classes.java:42)
	at org.junit.internal.Classes.getClass(Classes.java:27)
	at org.junit.runner.JUnitCommandLineParseResult.parseParameters(JUnitCommandLineParseResult.java:98)
	at org.junit.runner.JUnitCommandLineParseResult.parseArgs(JUnitCommandLineParseResult.java:50)
	at org.junit.runner.JUnitCommandLineParseResult.parse(JUnitCommandLineParseResult.java:44)
	at org.junit.runner.JUnitCore.runMain(JUnitCore.java:72)
	at org.junit.runner.JUnitCore.main(JUnitCore.java:36)
JUnit version 4.13.2
 M gson/src/test/java/com/google/gson/JsonObjectTest.java
 M gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java

~~~

#### 8. bash (JSON string)

~~~
"cd /testbed; \nCP=gson/target/classes:$(find ~/.m2 -name 'junit-4*.jar' -o -name 'hamcrest-core*.jar' | tr '\\n' ':')\njavac --release 11 -nowarn -d /tmp/red -cp $CP gson/src/test/java/com/google/gson/JsonObjectTest.java gson/src/test/java/com/google/gson/common/MoreAsserts.java && java -cp /tmp/red:$CP org.junit.runner.JUnitCore com.google.gson.JsonObjectTest | grep -v \"^\tat [js]\""
~~~

**Result 8**

~~~
exit code 0, 2.4s
JUnit version 4.13.2
.E...............
Time: 0.067
There was 1 failure:
1) testEntrySetSetValueNull(com.google.gson.JsonObjectTest)
junit.framework.AssertionFailedError
	at com.google.gson.JsonObjectTest.testEntrySetSetValueNull(JsonObjectTest.java:242)

FAILURES!!!
Tests run: 16,  Failures: 1


~~~

**Assistant**

~~~
Fails for exactly the issue's reason. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java",
 "old": "  Comparator<? super K> comparator;\n  Node<K, V> root;",
 "new": "  private final Comparator<? super K> comparator;\n  private final boolean allowNullValues;\n  Node<K, V> root;"
}
~~~

**Result 9**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java",
 "old": "  final Node<K, V> header = new Node<>();\n\n  /**\n   * Create a natural order, empty tree map whose keys must be mutually\n   * comparable and non-null.\n   */\n  @SuppressWarnings(\"unchecked\") // unsafe! this assumes K is comparable\n  public LinkedTreeMap() {\n    this((Comparator<? super K>) NATURAL_ORDER);\n  }\n\n  /**\n   * Create a tree map ordered by {@code comparator}. This map's keys may only\n   * be null if {@code comparator} permits.\n   *\n   * @param comparator the comparator to order elements with, or {@code null} to\n   *     use the natural ordering.\n   */\n  @SuppressWarnings({ \"unchecked\", \"rawtypes\" }) // unsafe! if comparator is null, this assumes K is comparable\n  public LinkedTreeMap(Comparator<? super K> comparator) {\n    this.comparator = comparator != null\n        ? comparator\n        : (Comparator) NATURAL_ORDER;\n  }",
 "new": "  final Node<K, V> header;\n\n  /**\n   * Create a natural order, empty tree map whose keys must be mutually\n   * comparable and non-null, and whose values can be {@code null}.\n   */\n  public LinkedTreeMap() {\n    this(true);\n  }\n\n  /**\n   * Create a natural order, empty tree map whose keys must be mutually\n   * comparable and non-null.\n   *\n   * @param allowNullValues whether {@code null} is allowed as entry value\n   */\n  @SuppressWarnings(\"unchecked\") // unsafe! this assumes K is comparable\n  public LinkedTreeMap(boolean allowNullValues) {\n    this((Comparator<? super K>) NATURAL_ORDER, allowNullValues);\n  }\n\n  /**\n   * Create a tree map ordered by {@code comparator}. This map's keys may only\n   * be null if {@code comparator} permits. Its values can be {@code null}.\n   *\n   * @param comparator the comparator to order elements with, or {@code null} to\n   *     use the natural ordering.\n   */\n  public LinkedTreeMap(Comparator<? super K> comparator) {\n    this(comparator, true);\n  }\n\n  /**\n   * Create a tree map ordered by {@code comparator}. This map's keys may only\n   * be null if {@code comparator} permits.\n   *\n   * @param comparator the comparator to order elements with, or {@code null} to\n   *     use the natural ordering.\n   * @param allowNullValues whether {@code null} is allowed as entry value\n   */\n  @SuppressWarnings({ \"unchecked\", \"rawtypes\" }) // unsafe! if comparator is null, this assumes K is comparable\n  public LinkedTreeMap(Comparator<? super K> comparator, boolean allowNullValues) {\n    this.comparator = comparator != null\n        ? comparator\n        : (Comparator) NATURAL_ORDER;\n    this.allowNullValues = allowNullValues;\n    this.header = new Node<>(allowNullValues);\n  }"
}
~~~

**Result 10**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java",
 "old": "      throw new NullPointerException(\"key == null\");\n    }\n",
 "new": "      throw new NullPointerException(\"key == null\");\n    }\n    if (value == null && !allowNullValues) {\n      throw new NullPointerException(\"value == null\");\n    }\n"
}
~~~

**Result 11**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java",
 "old": "new Node<>(nearest, key, header, header.prev);",
 "new": "new Node<>(allowNullValues, nearest, key, header, header.prev);",
 "replace_all": true
}
~~~

**Result 12**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java (2 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java",
 "old": "    final K key;\n    V value;\n    int height;\n\n    /** Create the header entry */\n    Node() {\n      key = null;\n      next = prev = this;\n    }\n\n    /** Create a regular entry */\n    Node(Node<K, V> parent, K key, Node<K, V> next, Node<K, V> prev) {\n      this.parent = parent;",
 "new": "    final K key;\n    final boolean allowNullValue;\n    V value;\n    int height;\n\n    /** Create the header entry */\n    Node(boolean allowNullValue) {\n      key = null;\n      this.allowNullValue = allowNullValue;\n      next = prev = this;\n    }\n\n    /** Create a regular entry */\n    Node(boolean allowNullValue, Node<K, V> parent, K key, Node<K, V> next, Node<K, V> prev) {\n      this.allowNullValue = allowNullValue;\n      this.parent = parent;"
}
~~~

**Result 13**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java",
 "old": "    @Override public V setValue(V value) {\n",
 "new": "    @Override public V setValue(V value) {\n      if (value == null && !allowNullValue) {\n        throw new NullPointerException(\"value == null\");\n      }\n"
}
~~~

**Result 14**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/JsonObject.java",
 "old": "members = new LinkedTreeMap<>();",
 "new": "members = new LinkedTreeMap<>(false);"
}
~~~

**Result 15**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/JsonObject.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/gson/src/main/java/com/google/gson/JsonObject.java",
 "old": "   * elements were added.\n   *\n   * @return a set of members of this object.",
 "new": "   * elements were added. Calling {@link Map.Entry#setValue(Object)} with {@code null} on an entry\n   * of the set throws a {@link NullPointerException}; use {@link JsonNull#INSTANCE} instead.\n   *\n   * @return a set of members of this object."
}
~~~

**Result 16**

~~~
Edited /testbed/gson/src/main/java/com/google/gson/JsonObject.java (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; mvn -o -pl gson -am -DfailIfNoTests=false test 2>&1 | grep -E \"Tests run|ERROR|WARN|FAIL|BUILD\" | tail -30; git status --short; git diff gson/src/main",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 29.6s
[INFO] Tests run: 44, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.052 s - in com.google.gson.functional.ObjectTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s - in com.google.gson.functional.ExposeFieldsTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.functional.SecurityTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s - in com.google.gson.functional.FieldExclusionTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s - in com.google.gson.functional.MapAsArrayTypeAdapterTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.functional.ReusedTypeVariablesFullyResolveTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.functional.InternationalizationTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.PrettyPrintingTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s - in com.google.gson.functional.TypeVariableTest
[INFO] Tests run: 29, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s - in com.google.gson.functional.CollectionTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.functional.MoreSpecificTypeSerializationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.google.gson.functional.TreeTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.CustomSerializerTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 s - in com.google.gson.functional.JavaUtilConcurrentAtomicTest
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s - in com.google.gson.functional.JsonAdapterAnnotationOnFieldsTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s - in com.google.gson.functional.UncategorizedTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.functional.EnumWithObfuscatedTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.functional.NullObjectAndFieldTest
[INFO] Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.038 s - in com.google.gson.functional.StreamingTypeAdaptersTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.079 s - in com.google.gson.functional.ReflectionAccessTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s - in com.google.gson.functional.SerializedNameTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s - in com.google.gson.functional.JsonAdapterSerializerDeserializerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.functional.TypeHierarchyAdapterTest
[INFO] Tests run: 57, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.052 s - in com.google.gson.functional.DefaultTypeAdaptersTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in com.google.gson.GsonTypeAdapterTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.google.gson.InnerClassExclusionStrategyTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in com.google.gson.CommentsTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s - in com.google.gson.reflect.TypeTokenTest
[WARNING] Tests run: 1149, Failures: 0, Errors: 0, Skipped: 1
[INFO] BUILD SUCCESS
 M gson/src/main/java/com/google/gson/JsonObject.java
 M gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java
 M gson/src/test/java/com/google/gson/JsonObjectTest.java
 M gson/src/test/java/com/google/gson/internal/LinkedTreeMapTest.java
diff --git a/gson/src/main/java/com/google/gson/JsonObject.java b/gson/src/main/java/com/google/gson/JsonObject.java
index 285a8429..a836d6ba 100644
--- a/gson/src/main/java/com/google/gson/JsonObject.java
+++ b/gson/src/main/java/com/google/gson/JsonObject.java
@@ -30,7 +30,7 @@ import java.util.Set;
  * @author Joel Leitch
  */
 public final class JsonObject extends JsonElement {
-  private final LinkedTreeMap<String, JsonElement> members = new LinkedTreeMap<>();
+  private final LinkedTreeMap<String, JsonElement> members = new LinkedTreeMap<>(false);

   /**
    * Creates a deep copy of this element and all its children
@@ -114,7 +114,8 @@ public final class JsonObject extends JsonElement {

   /**
    * Returns a set of members of this object. The set is ordered, and the order is in which the
-   * elements were added.
+   * elements were added. Calling {@link Map.Entry#setValue(Object)} with {@code null} on an entry
+   * of the set throws a {@link NullPointerException}; use {@link JsonNull#INSTANCE} instead.
    *
    * @return a set of members of this object.
    */
diff --git a/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java b/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java
index 40eb8bb1..4408c223 100644
--- a/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java
+++ b/gson/src/main/java/com/google/gson/internal/LinkedTreeMap.java
@@ -46,21 +46,43 @@ public final class LinkedTreeMap<K, V> extends AbstractMap<K, V> implements Seri
     }
   };

-  Comparator<? super K> comparator;
+  private final Comparator<? super K> comparator;
+  private final boolean allowNullValues;
   Node<K, V> root;
   int size = 0;
   int modCount = 0;

   // Used to preserve iteration order
-  final Node<K, V> header = new Node<>();
+  final Node<K, V> header;
+
+  /**
+   * Create a natural order, empty tree map whose keys must be mutually
+   * comparable and non-null, and whose values can be {@code null}.
+   */
+  public LinkedTreeMap() {
+    this(true);
+  }

   /**
    * Create a natural order, empty tree map whose keys must be mutually
    * comparable and non-null.
+   *
+   * @param allowNullValues whether {@code null} is allowed as entry value
    */
   @SuppressWarnings("unchecked") // unsafe! this assumes K is comparable
-  public LinkedTreeMap() {
-    this((Comparator<? super K>) NATURAL_ORDER);
+  public LinkedTreeMap(boolean allowNullValues) {
+    this((Comparator<? super K>) NATURAL_ORDER, allowNullValues);
+  }
+
+  /**
+   * Create a tree map ordered by {@code comparator}. This map's keys may only
+   * be null if {@code comparator} permits. Its values can be {@code null}.
+   *
+   * @param comparator the comparator to order elements with, or {@code null} to
+   *     use the natural ordering.
+   */
+  public LinkedTreeMap(Comparator<? super K> comparator) {
+    this(comparator, true);
   }

   /**
@@ -69,12 +91,15 @@ public final class LinkedTreeMap<K, V> extends AbstractMap<K, V> implements Seri
    *
    * @param comparator the comparator to order elements with, or {@code null} to
    *     use the natural ordering.
+   * @param allowNullValues whether {@code null} is allowed as entry value
    */
   @SuppressWarnings({ "unchecked", "rawtypes" }) // unsafe! if comparator is null, this assumes K is comparable
-  public LinkedTreeMap(Comparator<? super K> comparator) {
+  public LinkedTreeMap(Comparator<? super K> comparator, boolean allowNullValues) {
     this.comparator = comparator != null
         ? comparator
         : (Comparator) NATURAL_ORDER;
+    this.allowNullValues = allowNullValues;
+    this.header = new Node<>(allowNullValues);
   }

   @Override public int size() {
@@ -94,6 +119,9 @@ public final class LinkedTreeMap<K, V> extends AbstractMap<K, V> implements Seri
     if (key == null) {
       throw new NullPointerException("key == null");
     }
+    if (value == null && !allowNullValues) {
+      throw new NullPointerException("value == null");
+    }
     Node<K, V> created = find(key, true);
     V result = created.value;
     created.value = value;
@@ -166,10 +194,10 @@ public final class LinkedTreeMap<K, V> extends AbstractMap<K, V> implements Seri
       if (comparator == NATURAL_ORDER && !(key instanceof Comparable)) {
         throw new ClassCastException(key.getClass().getName() + " is not Comparable");
       }
-      created = new Node<>(nearest, key, header, header.prev);
+      created = new Node<>(allowNullValues, nearest, key, header, header.prev);
       root = created;
     } else {
-      created = new Node<>(nearest, key, header, header.prev);
+      created = new Node<>(allowNullValues, nearest, key, header, header.prev);
       if (comparison < 0) { // nearest.key is higher
         nearest.left = created;
       } else { // comparison > 0, nearest.key is lower
@@ -446,17 +474,20 @@ public final class LinkedTreeMap<K, V> extends AbstractMap<K, V> implements Seri
     Node<K, V> next;
     Node<K, V> prev;
     final K key;
+    final boolean allowNullValue;
     V value;
     int height;

     /** Create the header entry */
-    Node() {
+    Node(boolean allowNullValue) {
       key = null;
+      this.allowNullValue = allowNullValue;
       next = prev = this;
     }

     /** Create a regular entry */
-    Node(Node<K, V> parent, K key, Node<K, V> next, Node<K, V> prev) {
+    Node(boolean allowNullValue, Node<K, V> parent, K key, Node<K, V> next, Node<K, V> prev) {
+      this.allowNullValue = allowNullValue;
       this.parent = parent;
       this.key = key;
       this.height = 1;
@@ -475,6 +506,9 @@ public final class LinkedTreeMap<K, V> extends AbstractMap<K, V> implements Seri
     }

     @Override public V setValue(V value) {
+      if (value == null && !allowNullValue) {
+        throw new NullPointerException("value == null");
+      }
       V oldValue = this.value;
       this.value = value;
       return oldValue;

~~~

**Assistant**

~~~
The entries returned by `JsonObject.entrySet()` now throw a `NullPointerException` ("value == null") when `setValue(null)` is called, and the existing value stays in place. The full `gson` module test suite passes. Before the fix, the new test based on the issue's example failed as the issue describes.

- **`LinkedTreeMap`**: this internal map now has an optional `allowNullValues` setting, passed through two new constructors. When it is `false`, both `put(key, null)` and `Entry.setValue(null)` are rejected before anything changes. The existing constructors still allow null values, because Gson also uses this map when it deserialises ordinary maps, where a JSON `null` becomes a Java `null`. I also made its `comparator` field `private final`.
- **`JsonObject`**: it now creates its map with null values disallowed. `add(name, null)` still stores `JsonNull.INSTANCE`, and entries still accept `JsonNull.INSTANCE`. The `entrySet()` Javadoc now mentions the exception.

I added tests to `JsonObjectTest` and `LinkedTreeMapTest`:
- the issue's scenario on created, copied and parsed objects
- normal `entrySet()` behaviour
- the map with nulls allowed and with nulls forbidden
~~~

Session completed.
