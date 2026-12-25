# google__guava-5696

Local evaluation result: resolved.

Submitted patch SHA-256: `da99b7cfd25dcbd55b52a237357ae73deb481064bd35e70a4a868474b9ffa8dc`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; find . -name 'TopKSelector*'; cat guava/src/com/google/common/collect/TopKSelector.java; grep -rn "Arrays.sort(.*,.*,.*" --include=*.java guava/src android/guava/src | head -20
~~~

**Result 1**

~~~
exit code 0, 0.5s
d2c202add Mention the dangers of minimization/optimization for EventBus users.
fb109b051 Remove `ClassValue` implementation of `Futures.getChecked` from the Android flavor.
c7d9fef73 Copy the `setUp` and `tearDown` from the parent builder to derived test suites.
 D guava-gwt/pom.xml
 D guava-gwt/src-super/com/google/common/base/super/com/google/common/base/ExtraObjectsMethodsForWeb.java
 D guava-gwt/src-super/com/google/common/base/super/com/google/common/base/Platform.java
 D guava-gwt/src-super/com/google/common/base/super/com/google/common/base/Platform.native.js
 D guava-gwt/src-super/com/google/common/cache/super/com/google/common/cache/LocalCache.java
 D guava-gwt/src-super/com/google/common/cache/super/com/google/common/cache/LongAddables.java
 D guava-gwt/src-super/com/google/common/cache/super/com/google/common/cache/LongAdder.java
 D guava-gwt/src-super/com/google/common/collect/super/com/google/common/collect/AbstractSortedMultiset.java
 D guava-gwt/src-super/com/google/common/collect/super/com/google/common/collect/ArrayListMultimapGwtSerializationDependencies.java
 D guava-gwt/src-super/com/google/common/collect/super/com/google/common/collect/DescendingMultiset.java
./guava-tests/test/com/google/common/collect/TopKSelectorTest.java
./guava-tests/target/test-classes/com/google/common/collect/TopKSelectorTest$1.class
./guava-tests/target/test-classes/com/google/common/collect/TopKSelectorTest.class
./guava/src/com/google/common/collect/TopKSelector.java
./guava/target/classes/com/google/common/collect/TopKSelector.class
./android/guava-tests/test/com/google/common/collect/TopKSelectorTest.java
./android/guava/src/com/google/common/collect/TopKSelector.java
/*
 * Copyright (C) 2014 The Guava Authors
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

package com.google.common.collect;

import static com.google.common.base.Preconditions.checkArgument;
import static com.google.common.base.Preconditions.checkNotNull;
import static com.google.common.collect.NullnessCasts.uncheckedCastNullableTToT;

import com.google.common.annotations.GwtCompatible;
import com.google.common.math.IntMath;
import java.math.RoundingMode;
import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.Iterator;
import java.util.List;
import java.util.stream.Stream;
import javax.annotation.CheckForNull;
import org.checkerframework.checker.nullness.qual.Nullable;

/**
 * An accumulator that selects the "top" {@code k} elements added to it, relative to a provided
 * comparator. "Top" can mean the greatest or the lowest elements, specified in the factory used to
 * create the {@code TopKSelector} instance.
 *
 * <p>If your input data is available as a {@link Stream}, prefer passing {@link
 * Comparators#least(int)} to {@link Stream#collect(java.util.stream.Collector)}. If it is available
 * as an {@link Iterable} or {@link Iterator}, prefer {@link Ordering#leastOf(Iterable, int)}.
 *
 * <p>This uses the same efficient implementation as {@link Ordering#leastOf(Iterable, int)},
 * offering expected O(n + k log k) performance (worst case O(n log k)) for n calls to {@link
 * #offer} and a call to {@link #topK}, with O(k) memory. In comparison, quickselect has the same
 * asymptotics but requires O(n) memory, and a {@code PriorityQueue} implementation takes O(n log
 * k). In benchmarks, this implementation performs at least as well as either implementation, and
 * degrades more gracefully for worst-case input.
 *
 * <p>The implementation does not necessarily use a <i>stable</i> sorting algorithm; when multiple
 * equivalent elements are added to it, it is undefined which will come first in the output.
 *
 * @author Louis Wasserman
 */
@GwtCompatible
@ElementTypesAreNonnullByDefault
final class TopKSelector<
    T extends @Nullable Object> {

  /**
   * Returns a {@code TopKSelector} that collects the lowest {@code k} elements added to it,
   * relative to the natural ordering of the elements, and returns them via {@link #topK} in
   * ascending order.
   *
   * @throws IllegalArgumentException if {@code k < 0} or {@code k > Integer.MAX_VALUE / 2}
   */
  public static <T extends Comparable<? super T>> TopKSelector<T> least(int k) {
    return least(k, Ordering.natural());
  }

  /**
   * Returns a {@code TopKSelector} that collects the lowest {@code k} elements added to it,
   * relative to the specified comparator, and returns them via {@link #topK} in ascending order.
   *
   * @throws IllegalArgumentException if {@code k < 0} or {@code k > Integer.MAX_VALUE / 2}
   */
  public static <T extends @Nullable Object> TopKSelector<T> least(
      int k, Comparator<? super T> comparator) {
    return new TopKSelector<T>(comparator, k);
  }

  /**
   * Returns a {@code TopKSelector} that collects the greatest {@code k} elements added to it,
   * relative to the natural ordering of the elements, and returns them via {@link #topK} in
   * descending order.
   *
   * @throws IllegalArgumentException if {@code k < 0} or {@code k > Integer.MAX_VALUE / 2}
   */
  public static <T extends Comparable<? super T>> TopKSelector<T> greatest(int k) {
    return greatest(k, Ordering.natural());
  }

  /**
   * Returns a {@code TopKSelector} that collects the greatest {@code k} elements added to it,
   * relative to the specified comparator, and returns them via {@link #topK} in descending order.
   *
   * @throws IllegalArgumentException if {@code k < 0} or {@code k > Integer.MAX_VALUE / 2}
   */
  public static <T extends @Nullable Object> TopKSelector<T> greatest(
      int k, Comparator<? super T> comparator) {
    return new TopKSelector<T>(Ordering.from(comparator).reverse(), k);
  }

  private final int k;
  private final Comparator<? super T> comparator;

  /*
   * We are currently considering the elements in buffer in the range [0, bufferSize) as candidates
   * for the top k elements. Whenever the buffer is filled, we quickselect the top k elements to the
   * range [0, k) and ignore the remaining elements.
   */
  private final @Nullable T[] buffer;
  private int bufferSize;

  /**
   * The largest of the lowest k elements we've seen so far relative to this comparator. If
   * bufferSize ≥ k, then we can ignore any elements greater than this value.
   */
  @CheckForNull private T threshold;

  private TopKSelector(Comparator<? super T> comparator, int k) {
    this.comparator = checkNotNull(comparator, "comparator");
    this.k = k;
    checkArgument(k >= 0, "k (%s) must be >= 0", k);
    checkArgument(k <= Integer.MAX_VALUE / 2, "k (%s) must be <= Integer.MAX_VALUE / 2", k);
    this.buffer = (T[]) new Object[IntMath.checkedMultiply(k, 2)];
    this.bufferSize = 0;
    this.threshold = null;
  }

  /**
   * Adds {@code elem} as a candidate for the top {@code k} elements. This operation takes amortized
   * O(1) time.
   */
  public void offer(@ParametricNullness T elem) {
    if (k == 0) {
      return;
    } else if (bufferSize == 0) {
      buffer[0] = elem;
      threshold = elem;
      bufferSize = 1;
    } else if (bufferSize < k) {
      buffer[bufferSize++] = elem;
      // uncheckedCastNullableTToT is safe because bufferSize > 0.
      if (comparator.compare(elem, uncheckedCastNullableTToT(threshold)) > 0) {
        threshold = elem;
      }
      // uncheckedCastNullableTToT is safe because bufferSize > 0.
    } else if (comparator.compare(elem, uncheckedCastNullableTToT(threshold)) < 0) {
      // Otherwise, we can ignore elem; we've seen k better elements.
      buffer[bufferSize++] = elem;
      if (bufferSize == 2 * k) {
        trim();
      }
    }
  }

  /**
   * Quickselects the top k elements from the 2k elements in the buffer. O(k) expected time, O(k log
   * k) worst case.
   */
  private void trim() {
    int left = 0;
    int right = 2 * k - 1;

    int minThresholdPosition = 0;
    // The leftmost position at which the greatest of the k lower elements
    // -- the new value of threshold -- might be found.

    int iterations = 0;
    int maxIterations = IntMath.log2(right - left, RoundingMode.CEILING) * 3;
    while (left < right) {
      int pivotIndex = (left + right + 1) >>> 1;

      int pivotNewIndex = partition(left, right, pivotIndex);

      if (pivotNewIndex > k) {
        right = pivotNewIndex - 1;
      } else if (pivotNewIndex < k) {
        left = Math.max(pivotNewIndex, left + 1);
        minThresholdPosition = pivotNewIndex;
      } else {
        break;
      }
      iterations++;
      if (iterations >= maxIterations) {
        // We've already taken O(k log k), let's make sure we don't take longer than O(k log k).
        Arrays.sort(buffer, left, right, comparator);
        break;
      }
    }
    bufferSize = k;

    threshold = uncheckedCastNullableTToT(buffer[minThresholdPosition]);
    for (int i = minThresholdPosition + 1; i < k; i++) {
      if (comparator.compare(
              uncheckedCastNullableTToT(buffer[i]), uncheckedCastNullableTToT(threshold))
          > 0) {
        threshold = buffer[i];
      }
    }
  }

  /**
   * Partitions the contents of buffer in the range [left, right] around the pivot element
   * previously stored in buffer[pivotValue]. Returns the new index of the pivot element,
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ≤ pivotValue and everything in
   * (pivotNewIndex, right] is greater than pivotValue.
   */
  private int partition(int left, int right, int pivotIndex) {
    T pivotValue = uncheckedCastNullableTToT(buffer[pivotIndex]);
    buffer[pivotIndex] = buffer[right];

    int pivotNewIndex = left;
    for (int i = left; i < right; i++) {
      if (comparator.compare(uncheckedCastNullableTToT(buffer[i]), pivotValue) < 0) {
        swap(pivotNewIndex, i);
        pivotNewIndex++;
      }
    }
    buffer[right] = buffer[pivotNewIndex];
    buffer[pivotNewIndex] = pivotValue;
    return pivotNewIndex;
  }

  private void swap(int i, int j) {
    T tmp = buffer[i];
    buffer[i] = buffer[j];
    buffer[j] = tmp;
  }

  TopKSelector<T> combine(TopKSelector<T> other) {
    for (int i = 0; i < other.bufferSize; i++) {
      this.offer(uncheckedCastNullableTToT(other.buffer[i]));
    }
    return this;
  }

  /**
   * Adds each member of {@code elements} as a candidate for the top {@code k} elements. This
   * operation takes amortized linear time in the length of {@code elements}.
   *
   * <p>If all input data to this {@code TopKSelector} is in a single {@code Iterable}, prefer
   * {@link Ordering#leastOf(Iterable, int)}, which provides a simpler API for that use case.
   */
  public void offerAll(Iterable<? extends T> elements) {
    offerAll(elements.iterator());
  }

  /**
   * Adds each member of {@code elements} as a candidate for the top {@code k} elements. This
   * operation takes amortized linear time in the length of {@code elements}. The iterator is
   * consumed after this operation completes.
   *
   * <p>If all input data to this {@code TopKSelector} is in a single {@code Iterator}, prefer
   * {@link Ordering#leastOf(Iterator, int)}, which provides a simpler API for that use case.
   */
  public void offerAll(Iterator<? extends T> elements) {
    while (elements.hasNext()) {
      offer(elements.next());
    }
  }

  /**
   * Returns the top {@code k} elements offered to this {@code TopKSelector}, or all elements if
   * fewer than {@code k} have been offered, in the order specified by the factory used to create
   * this {@code TopKSelector}.
   *
   * <p>The returned list is an unmodifiable copy and will not be affected by further changes to
   * this {@code TopKSelector}. This method returns in O(k log k) time.
   */
  public List<T> topK() {
    Arrays.sort(buffer, 0, bufferSize, comparator);
    if (bufferSize > k) {
      Arrays.fill(buffer, k, buffer.length, null);
      bufferSize = k;
      threshold = buffer[k - 1];
    }
    // we have to support null elements, so no ImmutableList for us
    return Collections.unmodifiableList(Arrays.asList(Arrays.copyOf(buffer, bufferSize)));
  }
}
guava/src/com/google/common/collect/ImmutableSortedSet.java:373:    Arrays.sort(contents, 0, n, comparator);
guava/src/com/google/common/collect/ImmutableSortedSet.java:459:      Arrays.sort(elements, 0, n, comparator);
guava/src/com/google/common/collect/TopKSelector.java:189:        Arrays.sort(buffer, left, right, comparator);
guava/src/com/google/common/collect/TopKSelector.java:274:    Arrays.sort(buffer, 0, bufferSize, comparator);
guava/src/com/google/common/primitives/UnsignedInts.java:237:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/UnsignedInts.java:266:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/Doubles.java:437:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/SignedBytes.java:217:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/Shorts.java:480:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/Chars.java:456:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/Floats.java:432:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/Longs.java:576:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/UnsignedLongs.java:203:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/UnsignedLongs.java:232:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/Ints.java:480:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/UnsignedBytes.java:481:    Arrays.sort(array, fromIndex, toIndex);
guava/src/com/google/common/primitives/UnsignedBytes.java:510:    Arrays.sort(array, fromIndex, toIndex);
android/guava/src/com/google/common/collect/ImmutableSortedSet.java:352:    Arrays.sort(contents, 0, n, comparator);
android/guava/src/com/google/common/collect/TopKSelector.java:188:        Arrays.sort(buffer, left, right, comparator);
android/guava/src/com/google/common/collect/TopKSelector.java:266:    Arrays.sort(buffer, 0, bufferSize, comparator);

~~~

#### 2. bash

~~~
cd /testbed; cat guava-tests/test/com/google/common/collect/TopKSelectorTest.java; diff guava/src/com/google/common/collect/TopKSelector.java android/guava/src/com/google/common/collect/TopKSelector.java; diff {,android/}guava-tests/test/com/google/common/collect/TopKSelectorTest.java; git log --oneline -- guava/src/com/google/common/collect/TopKSelector.java | head; grep -rln TopKSelector --include=* . | grep -v '/target/' | head -20
~~~

**Result 2**

~~~
exit code 0, 4.2s
/*
 * Copyright (C) 2014 The Guava Authors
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

package com.google.common.collect;

import static com.google.common.truth.Truth.assertThat;

import com.google.common.math.IntMath;
import com.google.common.primitives.Ints;
import java.math.RoundingMode;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import junit.framework.TestCase;

/**
 * Tests for {@code TopKSelector}.
 *
 * @author Louis Wasserman
 */
public class TopKSelectorTest extends TestCase {

  public void testNegativeK() {
    try {
      TopKSelector.least(-1);
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      TopKSelector.greatest(-1);
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      TopKSelector.least(-1, Ordering.natural());
      fail();
    } catch (IllegalArgumentException expected) {
    }
    try {
      TopKSelector.greatest(-1, Ordering.natural());
      fail();
    } catch (IllegalArgumentException expected) {
    }
  }

  public void testZeroK() {
    TopKSelector<Integer> top = TopKSelector.least(0);
    for (int i = 0; i < 10; i++) {
      top.offer(i);
    }
    assertThat(top.topK()).isEmpty();
  }

  public void testNoElementsOffered() {
    TopKSelector<Integer> top = TopKSelector.least(10);
    assertThat(top.topK()).isEmpty();
  }

  public void testOfferedFewerThanK() {
    TopKSelector<Integer> top = TopKSelector.least(10);
    top.offer(3);
    top.offer(5);
    top.offer(2);
    assertThat(top.topK()).containsExactly(2, 3, 5).inOrder();
  }

  public void testOfferedKPlusOne() {
    for (List<Integer> list : Collections2.permutations(Ints.asList(1, 2, 3, 4, 5))) {
      TopKSelector<Integer> top = TopKSelector.least(4);
      top.offerAll(list);
      assertThat(top.topK()).containsExactly(1, 2, 3, 4).inOrder();
    }
  }

  public void testOfferedThreeK() {
    for (List<Integer> list : Collections2.permutations(Ints.asList(1, 2, 3, 4, 5, 6))) {
      TopKSelector<Integer> top = TopKSelector.least(2);
      top.offerAll(list);
      assertThat(top.topK()).containsExactly(1, 2).inOrder();
    }
  }

  public void testDifferentComparator() {
    TopKSelector<String> top = TopKSelector.least(3, String.CASE_INSENSITIVE_ORDER);
    top.offerAll(ImmutableList.of("a", "B", "c", "D", "e", "F"));
    assertThat(top.topK()).containsExactly("a", "B", "c").inOrder();
  }

  public void testWorstCase() {
    int n = 2000000;
    int k = 200000;
    final long[] compareCalls = {0};
    Comparator<Integer> cmp =
        new Comparator<Integer>() {
          @Override
          public int compare(Integer o1, Integer o2) {
            compareCalls[0]++;
            return o1.compareTo(o2);
          }
        };
    TopKSelector<Integer> top = TopKSelector.least(k, cmp);
    top.offer(1);
    for (int i = 1; i < n; i++) {
      top.offer(0);
    }
    assertThat(top.topK()).containsExactlyElementsIn(Collections.nCopies(k, 0));
    assertThat(compareCalls[0]).isAtMost(10L * n * IntMath.log2(k, RoundingMode.CEILING));
  }
}
31d30
< import java.util.stream.Stream;
40,42c39,41
<  * <p>If your input data is available as a {@link Stream}, prefer passing {@link
<  * Comparators#least(int)} to {@link Stream#collect(java.util.stream.Collector)}. If it is available
<  * as an {@link Iterable} or {@link Iterator}, prefer {@link Ordering#leastOf(Iterable, int)}.
---
>  * <p>If your input data is available as an {@link Iterable} or {@link Iterator}, prefer {@link
>  * Ordering#leastOf(Iterable, int)}, which provides the same implementation with an interface
>  * tailored to that use case.
231,237d229
<   }
<
<   TopKSelector<T> combine(TopKSelector<T> other) {
<     for (int i = 0; i < other.bufferSize; i++) {
<       this.offer(uncheckedCastNullableTToT(other.buffer[i]));
<     }
<     return this;
52f6c9495 Annotate most remaining classes in `collect` for nullness.
2b5579927 Internal change
4941afc8a Make TopKSelector ctor throw IllegalArgumentException when buffer size is too big to be held in memory.
9b4a9dbe4 Move type annotations immediately before the type they apply to
0a2258e66 Use the type annotation version of @Nullable in the Java 8 branch
7abf5990b Group overloads together.
63c096540 Add @NullableDecl on the field in TopKSelector.java
6f22af40e Migrate from jsr305 @Nullable to Checker Framework @NullableDecl. []
fd919e54a google-java-format MOST OF THE THINGS.
5f44518fd Advertise Comparators.least/greatest collectors from TopKSelector.
./.git/index
./.git/objects/pack/pack-fcf901a17d353cce0c01e686223b5b671298ced4.pack
./guava-tests/test/com/google/common/collect/TopKSelectorTest.java
./guava/src/com/google/common/collect/Comparators.java
./guava/src/com/google/common/collect/TopKSelector.java
./guava/src/com/google/common/collect/Ordering.java
./android/guava-tests/test/com/google/common/collect/TopKSelectorTest.java
./android/guava/src/com/google/common/collect/TopKSelector.java
./android/guava/src/com/google/common/collect/Ordering.java

~~~

**Solver note**

~~~
The bug is the inclusive `right` bound being passed to `Arrays.sort`'s exclusive end in `trim()`, and the Android copy has the same flaw. I'm writing tests for both versions first.


~~~

#### 3. bash

~~~
cd /testbed; grep -n "leastOf\|Random" guava-tests/test/com/google/common/collect/OrderingTest.java | head -40; grep -n "import\|least" guava-tests/test/com/google/common/collect/ComparatorsTest.java; grep -rn "new Random(" guava-tests/test/com/google/common/collect | head; grep -n "<source>\|<module>" pom.xml android/pom.xml
~~~

**Result 3**

~~~
exit code 0, 0.3s
41:import java.util.Random;
42:import java.util.RandomAccess;
232:    list = shuffledCopy(list, new Random(1));
494:    List<Integer> result = numberOrdering.leastOf(Arrays.<Integer>asList(), 0);
495:    assertTrue(result instanceof RandomAccess);
501:    List<Integer> result = numberOrdering.leastOf(Iterators.<Integer>emptyIterator(), 0);
502:    assertTrue(result instanceof RandomAccess);
508:    List<Integer> result = numberOrdering.leastOf(Arrays.<Integer>asList(), 1);
509:    assertTrue(result instanceof RandomAccess);
515:    List<Integer> result = numberOrdering.leastOf(Iterators.<Integer>emptyIterator(), 1);
516:    assertTrue(result instanceof RandomAccess);
523:      numberOrdering.leastOf(Arrays.asList(3, 4, 5, -1), -1);
531:      numberOrdering.leastOf(Iterators.forArray(3, 4, 5, -1), -1);
538:    List<Integer> result = numberOrdering.leastOf(Arrays.asList(3), 0);
539:    assertTrue(result instanceof RandomAccess);
545:    List<Integer> result = numberOrdering.leastOf(Iterators.singletonIterator(3), 0);
546:    assertTrue(result instanceof RandomAccess);
552:    List<Integer> result = numberOrdering.leastOf(Arrays.asList(3, 4, 5, -1), 0);
553:    assertTrue(result instanceof RandomAccess);
559:    List<Integer> result = numberOrdering.leastOf(Iterators.forArray(3, 4, 5, -1), 0);
560:    assertTrue(result instanceof RandomAccess);
566:    List<Integer> result = numberOrdering.leastOf(Arrays.asList(3, 4, 5, -1), 1);
567:    assertTrue(result instanceof RandomAccess);
573:    List<Integer> result = numberOrdering.leastOf(Iterators.forArray(3, 4, 5, -1), 1);
574:    assertTrue(result instanceof RandomAccess);
581:    List<Integer> result = Ordering.natural().nullsLast().leastOf(list, list.size() - 1);
582:    assertTrue(result instanceof RandomAccess);
589:    List<Integer> result = Ordering.natural().nullsLast().leastOf(itr, 3);
590:    assertTrue(result instanceof RandomAccess);
597:    List<Integer> result = numberOrdering.leastOf(list, list.size() - 1);
598:    assertTrue(result instanceof RandomAccess);
605:    List<Integer> result = numberOrdering.leastOf(list.iterator(), list.size() - 1);
606:    assertTrue(result instanceof RandomAccess);
613:    List<Integer> result = numberOrdering.leastOf(list, list.size());
614:    assertTrue(result instanceof RandomAccess);
621:    List<Integer> result = numberOrdering.leastOf(list.iterator(), list.size());
622:    assertTrue(result instanceof RandomAccess);
629:    List<Integer> result = Ordering.natural().nullsLast().leastOf(list, list.size());
630:    assertTrue(result instanceof RandomAccess);
637:    List<Integer> result = Ordering.natural().nullsLast().leastOf(list.iterator(), list.size());
19:import static com.google.common.truth.Truth.assertThat;
20:import static java.util.Arrays.asList;
21:import static java.util.Comparator.comparing;
22:import static java.util.Comparator.naturalOrder;
24:import com.google.common.annotations.GwtCompatible;
25:import com.google.common.collect.testing.Helpers;
26:import com.google.common.testing.CollectorTester;
27:import com.google.common.testing.EqualsTester;
28:import java.util.Arrays;
29:import java.util.Collections;
30:import java.util.Comparator;
31:import java.util.Optional;
32:import junit.framework.TestCase;
82:    CollectorTester.of(Comparators.<Integer>least(2, Comparator.naturalOrder()))
guava-tests/test/com/google/common/collect/OrderingTest.java:232:    list = shuffledCopy(list, new Random(1));
guava-tests/test/com/google/common/collect/OrderingTest.java:693:    Random random = new Random(42);
guava-tests/test/com/google/common/collect/OrderingTest.java:942:      shuffledList = shuffledCopy(shuffledList, new Random(5));
guava-tests/test/com/google/common/collect/OrderingTest.java:976:      shuffledList = shuffledCopy(shuffledList, new Random(5));
guava-tests/test/com/google/common/collect/MinMaxPriorityQueueTest.java:194:    Random random = new Random(0);
guava-tests/test/com/google/common/collect/MinMaxPriorityQueueTest.java:528:    Random random = new Random(0);
guava-tests/test/com/google/common/collect/MinMaxPriorityQueueTest.java:541:    long seed = new Random().nextLong();
guava-tests/test/com/google/common/collect/MinMaxPriorityQueueTest.java:542:    Random random = new Random(seed);
guava-tests/test/com/google/common/collect/MinMaxPriorityQueueTest.java:612:      int size = new Random().nextInt(256) + 16;
guava-tests/test/com/google/common/collect/MinMaxPriorityQueueTest.java:631:    insertRandomly(elements, q, new Random(seed));
pom.xml:60:    <module>guava</module>
pom.xml:61:    <module>guava-bom</module>
pom.xml:63:    <module>guava-testlib</module>
pom.xml:64:    <module>guava-tests</module>
pom.xml:121:            <source>1.8</source>
pom.xml:186:            <source>8</source>
android/pom.xml:60:    <module>guava</module>
android/pom.xml:61:    <module>guava-bom</module>
android/pom.xml:62:    <module>guava-testlib</module>
android/pom.xml:63:    <module>guava-tests</module>
android/pom.xml:120:            <source>1.8</source>
android/pom.xml:190:            <source>8</source>

~~~

#### 4. edit

~~~
{
 "path": "/testbed/guava-tests/test/com/google/common/collect/TopKSelectorTest.java",
 "old": "    assertThat(compareCalls[0]).isAtMost(10L * n * IntMath.log2(k, RoundingMode.CEILING));\n  }\n",
 "new": "    assertThat(compareCalls[0]).isAtMost(10L * n * IntMath.log2(k, RoundingMode.CEILING));\n  }\n\n  // Concatenated sorted runs make trim() exceed its iteration limit and fall back to Arrays.sort.\n  public void testLeast_exceedsMaxIterations() {\n    int k = 10000;\n    Random random = new Random(0);\n    for (int iter = 0; iter < 10; iter++) {\n      List<Integer> target = concatenatedSortedRuns(random, k, Ordering.<Integer>natural());\n\n      TopKSelector<Integer> top = TopKSelector.least(k, Ordering.<Integer>natural());\n      for (Integer value : target) {\n        top.offer(value);\n      }\n\n      Collections.sort(target);\n      assertEquals(target.subList(0, k), top.topK());\n    }\n  }\n\n  public void testGreatest_exceedsMaxIterations() {\n    int k = 10000;\n    Random random = new Random(0);\n    for (int iter = 0; iter < 10; iter++) {\n      List<Integer> target =\n          concatenatedSortedRuns(random, k, Ordering.<Integer>natural().reverse());\n\n      TopKSelector<Integer> top = TopKSelector.greatest(k);\n      top.offerAll(target);\n\n      Collections.sort(target, Collections.<Integer>reverseOrder());\n      assertEquals(target.subList(0, k), top.topK());\n    }\n  }\n\n  private static List<Integer> concatenatedSortedRuns(\n      Random random, int runLength, Comparator<Integer> comparator) {\n    List<Integer> result = new ArrayList<>();\n    for (int i = 0; i < 9; i++) {\n      List<Integer> run = new ArrayList<>();\n      for (int j = 0; j < runLength; j++) {\n        run.add(random.nextInt());\n      }\n      Collections.sort(run, comparator);\n      result.addAll(run);\n    }\n    return result;\n  }\n"
}
~~~

**Result 4**

~~~
Edited /testbed/guava-tests/test/com/google/common/collect/TopKSelectorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "/testbed/guava-tests/test/com/google/common/collect/TopKSelectorTest.java",
 "old": "import java.util.Collections;\nimport java.util.Comparator;\nimport java.util.List;\n",
 "new": "import java.util.ArrayList;\nimport java.util.Collections;\nimport java.util.Comparator;\nimport java.util.List;\nimport java.util.Random;\n"
}
~~~

**Result 5**

~~~
Edited /testbed/guava-tests/test/com/google/common/collect/TopKSelectorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/android/guava-tests/test/com/google/common/collect/TopKSelectorTest.java",
 "old": "    assertThat(compareCalls[0]).isAtMost(10L * n * IntMath.log2(k, RoundingMode.CEILING));\n  }\n",
 "new": "    assertThat(compareCalls[0]).isAtMost(10L * n * IntMath.log2(k, RoundingMode.CEILING));\n  }\n\n  // Concatenated sorted runs make trim() exceed its iteration limit and fall back to Arrays.sort.\n  public void testLeast_exceedsMaxIterations() {\n    int k = 10000;\n    Random random = new Random(0);\n    for (int iter = 0; iter < 10; iter++) {\n      List<Integer> target = concatenatedSortedRuns(random, k, Ordering.<Integer>natural());\n\n      TopKSelector<Integer> top = TopKSelector.least(k, Ordering.<Integer>natural());\n      for (Integer value : target) {\n        top.offer(value);\n      }\n\n      Collections.sort(target);\n      assertEquals(target.subList(0, k), top.topK());\n    }\n  }\n\n  public void testGreatest_exceedsMaxIterations() {\n    int k = 10000;\n    Random random = new Random(0);\n    for (int iter = 0; iter < 10; iter++) {\n      List<Integer> target =\n          concatenatedSortedRuns(random, k, Ordering.<Integer>natural().reverse());\n\n      TopKSelector<Integer> top = TopKSelector.greatest(k);\n      top.offerAll(target);\n\n      Collections.sort(target, Collections.<Integer>reverseOrder());\n      assertEquals(target.subList(0, k), top.topK());\n    }\n  }\n\n  private static List<Integer> concatenatedSortedRuns(\n      Random random, int runLength, Comparator<Integer> comparator) {\n    List<Integer> result = new ArrayList<>();\n    for (int i = 0; i < 9; i++) {\n      List<Integer> run = new ArrayList<>();\n      for (int j = 0; j < runLength; j++) {\n        run.add(random.nextInt());\n      }\n      Collections.sort(run, comparator);\n      result.addAll(run);\n    }\n    return result;\n  }\n"
}
~~~

**Result 6**

~~~
Edited /testbed/android/guava-tests/test/com/google/common/collect/TopKSelectorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/android/guava-tests/test/com/google/common/collect/TopKSelectorTest.java",
 "old": "import java.util.Collections;\nimport java.util.Comparator;\nimport java.util.List;\n",
 "new": "import java.util.ArrayList;\nimport java.util.Collections;\nimport java.util.Comparator;\nimport java.util.List;\nimport java.util.Random;\n"
}
~~~

**Result 7**

~~~
Edited /testbed/android/guava-tests/test/com/google/common/collect/TopKSelectorTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/tmp/topk/run.sh",
 "content": "#!/bin/bash\n# Compiles each flavor's TopKSelector + test over the prebuilt guava classes and runs JUnit.\ncd /testbed\nJARS=$(find ~/.m2 -name '*.jar' | grep -E '/(junit|hamcrest-core|truth|checker-qual|jsr305|error_prone_annotations|j2objc-annotations|failureaccess)-[0-9.]+(-[a-z]+)?\\.jar$' | tr '\\n' ':')\nfor f in . android; do\n  echo \"=== flavor $f\"\n  out=$(mktemp -d)\n  mkdir $out/src\n  cp /tmp/topk/IssueTest.java $out/src/\n  javac -nowarn -d $out -cp \"guava/target/classes:guava-testlib/target/classes:$JARS\" \\\n    $f/guava/src/com/google/common/collect/TopKSelector.java \\\n    $f/guava-tests/test/com/google/common/collect/TopKSelectorTest.java \\\n    $([ $f = . ] || echo guava/src/com/google/common/collect/Comparators.java | sed 's/.*//') \\\n    $out/src/IssueTest.java 2>&1 | grep -v '^Note\\|warning' | head -20\n  java -cp \"$out:guava/target/classes:guava-testlib/target/classes:$JARS\" org.junit.runner.JUnitCore \\\n    com.google.common.collect.TopKSelectorTest com.google.common.collect.IssueTest 2>&1 \\\n    | cut -c1-200 | grep -E '^[0-9]+\\) |^OK|^Tests run|Error|Exception' | head -20\ndone\n"
}
~~~

**Result 8**

~~~
Created /tmp/topk/run.sh.
~~~

#### 9. create

~~~
{
 "path": "/tmp/topk/IssueTest.java",
 "content": "package com.google.common.collect;\n\nimport java.util.ArrayList;\nimport java.util.List;\nimport java.util.Random;\nimport junit.framework.TestCase;\n\npublic class IssueTest extends TestCase {\n  public void testIssue() {\n    int n = 10000;\n    int k = 10000;\n    int testIteration = 10;\n    Random random = new Random(System.currentTimeMillis());\n    for (int iter = 0; iter < testIteration; iter ++) {\n      // target array to be sorted using TopKSelector\n      List<Integer> target = new ArrayList<>();\n      for (int i = 0; i < 9; i++) {\n        List<Integer> sortedArray = new ArrayList();\n        for (int j = 0; j < n; j++) {\n          sortedArray.add(random.nextInt());\n        }\n        sortedArray.sort(Integer::compareTo);\n        target.addAll(sortedArray);\n      }\n\n      TopKSelector<Integer> top = TopKSelector.least(k, Integer::compareTo);\n      for (int value : target) {\n        top.offer(value);\n      }\n\n      target.sort(Integer::compareTo);\n      assertEquals(top.topK(), target.subList(0, k));\n    }\n  }\n}\n"
}
~~~

**Result 9**

~~~
Created /tmp/topk/IssueTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

**Assistant**

~~~
Continuing with the pre-fix test run, to confirm the new tests fail for the issue's reason.
~~~

#### 10. bash

~~~
{
 "command": "bash /tmp/topk/run.sh",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 5.2s
=== flavor .
./guava/src/com/google/common/collect/TopKSelector.java:118: error: unmappable character (0xE2) for encoding US-ASCII
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                ^
./guava/src/com/google/common/collect/TopKSelector.java:118: error: unmappable character (0x89) for encoding US-ASCII
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                 ^
./guava/src/com/google/common/collect/TopKSelector.java:118: error: unmappable character (0xA5) for encoding US-ASCII
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                  ^
./guava/src/com/google/common/collect/TopKSelector.java:208: error: unmappable character (0xE2) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                   ^
./guava/src/com/google/common/collect/TopKSelector.java:208: error: unmappable character (0x89) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                    ^
./guava/src/com/google/common/collect/TopKSelector.java:208: error: unmappable character (0xA4) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                     ^
6 errors
OK (0 tests)
=== flavor android
android/guava/src/com/google/common/collect/TopKSelector.java:117: error: unmappable character (0xE2) for encoding US-ASCII
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                ^
android/guava/src/com/google/common/collect/TopKSelector.java:117: error: unmappable character (0x89) for encoding US-ASCII
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                 ^
android/guava/src/com/google/common/collect/TopKSelector.java:117: error: unmappable character (0xA5) for encoding US-ASCII
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                  ^
android/guava/src/com/google/common/collect/TopKSelector.java:207: error: unmappable character (0xE2) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                   ^
android/guava/src/com/google/common/collect/TopKSelector.java:207: error: unmappable character (0x89) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                    ^
android/guava/src/com/google/common/collect/TopKSelector.java:207: error: unmappable character (0xA4) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                     ^
6 errors
OK (0 tests)

~~~

**Assistant**

~~~
My script needs UTF-8. I'll fix that and drop its pointless line.
~~~

#### 11. edit

~~~
{
 "path": "/tmp/topk/run.sh",
 "old": "javac -nowarn -d",
 "new": "javac -encoding UTF-8 -nowarn -d"
}
~~~

**Result 11**

~~~
Edited /tmp/topk/run.sh (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/tmp/topk/run.sh",
 "old": "    $([ $f = . ] || echo guava/src/com/google/common/collect/Comparators.java | sed 's/.*//') \\\n",
 "new": ""
}
~~~

**Result 12**

~~~
Edited /tmp/topk/run.sh (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "bash /tmp/topk/run.sh",
 "timeout_s": 600
}
~~~

**Result 13**

~~~
exit code 0, 8.9s
=== flavor .
Exception in thread "main" java.lang.UnsupportedClassVersionError: com/google/common/collect/TopKSelectorTest has been compiled by a more recent version of the Java Runtime (class file version 61.0),
=== flavor android
Exception in thread "main" java.lang.UnsupportedClassVersionError: com/google/common/collect/TopKSelectorTest has been compiled by a more recent version of the Java Runtime (class file version 61.0),

~~~

#### 14. edit

~~~
{
 "path": "/tmp/topk/run.sh",
 "old": "javac -encoding UTF-8 -nowarn -d",
 "new": "javac --release 8 -encoding UTF-8 -nowarn -d"
}
~~~

**Result 14**

~~~
Edited /tmp/topk/run.sh (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "bash /tmp/topk/run.sh; java -version 2>&1 | head -1; javac -version",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 12.1s
=== flavor .
1) testLeast_exceedsMaxIterations(com.google.common.collect.TopKSelectorTest)
junit.framework.AssertionFailedError: expected:<[-2147481952, -2147461995, -2147354264, -2147203471, -2147191716, -2147102066, -2147101660, -2147090238, -2147087038, -2147031720, -2147022786, -2147015
2) testGreatest_exceedsMaxIterations(com.google.common.collect.TopKSelectorTest)
junit.framework.AssertionFailedError: expected:<[2147371361, 2147275354, 2147269224, 2147246844, 2147194999, 2147142565, 2147138370, 2147088010, 2146962847, 2146923991, 2146800665, 2146714833, 2146665
3) testIssue(com.google.common.collect.IssueTest)
junit.framework.AssertionFailedError: expected:<[-2147457952, -2147436762, -2147325327, -2147323570, -2147290191, -2147148446, -2147139427, -2147132080, -2147087568, -2147049375, -2147002126, -2146991
Tests run: 11,  Failures: 3
=== flavor android
1) testLeast_exceedsMaxIterations(com.google.common.collect.TopKSelectorTest)
junit.framework.AssertionFailedError: expected:<[-2147481952, -2147461995, -2147354264, -2147203471, -2147191716, -2147102066, -2147101660, -2147090238, -2147087038, -2147031720, -2147022786, -2147015
2) testGreatest_exceedsMaxIterations(com.google.common.collect.TopKSelectorTest)
junit.framework.AssertionFailedError: expected:<[2147371361, 2147275354, 2147269224, 2147246844, 2147194999, 2147142565, 2147138370, 2147088010, 2146962847, 2146923991, 2146800665, 2146714833, 2146665
3) testIssue(com.google.common.collect.IssueTest)
junit.framework.AssertionFailedError: expected:<[-2147278937, -2147213624, -2147204990, -2147166618, -2147095484, -2147095458, -2147090398, -2147003478, -2146999716, -2146872322, -2146862837, -2146780
Tests run: 11,  Failures: 3
openjdk version "1.8.0_462"
javac 17.0.16

~~~

**Assistant**

~~~
The new tests and the issue's own example fail in both flavors with wrong elements, as reported. Now the fix.
~~~

#### 16. edit

~~~
{
 "path": "/testbed/guava/src/com/google/common/collect/TopKSelector.java",
 "old": "        Arrays.sort(buffer, left, right, comparator);",
 "new": "        // `right` is inclusive, but the end index passed to Arrays.sort is exclusive.\n        Arrays.sort(buffer, left, right + 1, comparator);"
}
~~~

**Result 16**

~~~
Edited /testbed/guava/src/com/google/common/collect/TopKSelector.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/android/guava/src/com/google/common/collect/TopKSelector.java",
 "old": "        Arrays.sort(buffer, left, right, comparator);",
 "new": "        // `right` is inclusive, but the end index passed to Arrays.sort is exclusive.\n        Arrays.sort(buffer, left, right + 1, comparator);"
}
~~~

**Result 17**

~~~
Edited /testbed/android/guava/src/com/google/common/collect/TopKSelector.java (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "bash /tmp/topk/run.sh; cd /testbed; mvn -o -q -pl guava-tests -am -DfailIfNoTests=false -Dtest='TopKSelectorTest,OrderingTest,ComparatorsTest' test 2>&1 | cut -c1-250 | tail -30; git diff -- '*TopKSelector.java'; git status --short | grep -v '^ D'",
 "timeout_s": 1500
}
~~~

**Result 18**

~~~
exit code 0, 151.0s
=== flavor .
OK (11 tests)
=== flavor android
OK (11 tests)

Results :

Tests run: 0, Failures: 0, Errors: 0, Skipped: 0


-------------------------------------------------------
 T E S T S
-------------------------------------------------------
There are no tests to run.

Results :

Tests run: 0, Failures: 0, Errors: 0, Skipped: 0


-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running com.google.common.collect.ComparatorsTest
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.44 sec
Running com.google.common.collect.OrderingTest
Tests run: 69, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.779 sec
Running com.google.common.collect.TopKSelectorTest
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.963 sec

Results :

Tests run: 90, Failures: 0, Errors: 0, Skipped: 0

diff --git a/android/guava/src/com/google/common/collect/TopKSelector.java b/android/guava/src/com/google/common/collect/TopKSelector.java
index 108679a18..debe08c8a 100644
--- a/android/guava/src/com/google/common/collect/TopKSelector.java
+++ b/android/guava/src/com/google/common/collect/TopKSelector.java
@@ -185,7 +185,8 @@ final class TopKSelector<
       iterations++;
       if (iterations >= maxIterations) {
         // We've already taken O(k log k), let's make sure we don't take longer than O(k log k).
-        Arrays.sort(buffer, left, right, comparator);
+        // `right` is inclusive, but the end index passed to Arrays.sort is exclusive.
+        Arrays.sort(buffer, left, right + 1, comparator);
         break;
       }
     }
diff --git a/guava/src/com/google/common/collect/TopKSelector.java b/guava/src/com/google/common/collect/TopKSelector.java
index 69b32f40c..f934b7294 100644
--- a/guava/src/com/google/common/collect/TopKSelector.java
+++ b/guava/src/com/google/common/collect/TopKSelector.java
@@ -186,7 +186,8 @@ final class TopKSelector<
       iterations++;
       if (iterations >= maxIterations) {
         // We've already taken O(k log k), let's make sure we don't take longer than O(k log k).
-        Arrays.sort(buffer, left, right, comparator);
+        // `right` is inclusive, but the end index passed to Arrays.sort is exclusive.
+        Arrays.sort(buffer, left, right + 1, comparator);
         break;
       }
     }
 M android/guava-tests/test/com/google/common/collect/TopKSelectorTest.java
 M android/guava/src/com/google/common/collect/TopKSelector.java
 M guava-tests/test/com/google/common/collect/TopKSelectorTest.java
 M guava/src/com/google/common/collect/TopKSelector.java
 M pom.xml

~~~

**Assistant**

~~~
I've fixed the bug from the issue: `TopKSelector` now returns the right elements when `trim()` falls back to `Arrays.sort`.

**Cause:** in `trim()`, `right` is the index of the last element to include, but `Arrays.sort` treats its end index as exclusive. The last element of the range was left out of the sort, so a value that belonged in the top `k` could be dropped.

**Fix:** the call is now `Arrays.sort(buffer, left, right + 1, comparator)`, with a short comment explaining why. I made the same change in both copies of `TopKSelector.java`, the main one and the one under `android/`. `Ordering.leastOf`/`greatestOf` and `Comparators.least`/`greatest` use this class, so they get the fix too.

**Tests:** I added two tests to `TopKSelectorTest` in both versions. They run the issue's scenario with a fixed random seed, once for `least` and once for `greatest`.
- **Before the fix:** both new tests and the issue's own example failed in both versions.
- **After the fix:** all of them pass, along with the existing `TopKSelectorTest` cases. `OrderingTest` and `ComparatorsTest` also pass through Maven on the main version.
- **Android:** I ran only `TopKSelectorTest` and the issue's example, compiled directly against the main version's prebuilt classes. I didn't run the Android Maven build.

`pom.xml` also shows as modified in the working tree, and files under `guava-gwt` show as deleted. I didn't make either of those changes.
~~~

Session completed.
