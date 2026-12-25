# google__guava-3971

Local evaluation result: resolved.

Submitted patch SHA-256: `c3e6bc02fa5b847d563f60391db665c31fb153c37718fcda267b02170d121704`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; find . -name 'Uninterruptibles*'; cat guava/src/com/google/common/util/concurrent/Uninterruptibles.java; grep -rln "awaitTerminationUninterruptibly\|awaitUninterruptibly" --include=* . | grep -v '/target/\|\.git/' | head -30
~~~

#### 2. bash

~~~
cd /testbed; cat guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java; git log --oneline -8 -- guava/src/com/google/common/util/concurrent/Uninterruptibles.java
~~~

**Result 1**

~~~
exit code 0, 4.6s
028116342 Warn about stack overflows from directExecutor, add more warnings (including on AbstractFuture.set* and cancel), and move warnings to directExecutor itself.
6410f18c0 Add @DoNotMock to Traverser.
da9360189 Unconditionally call setException for RejectedExecutionException.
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
./guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$2.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$TimedPutQueue.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$CountDown.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$TestCondition.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$DelayedActionRunnable.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$EnableReads.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$TimedTakeQueue.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$TimedThread.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$EnableWrites.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$1.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$TimedSemaphore.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$TestCondition$1.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$Release.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$Completion.class
./guava-tests/target/test-classes/com/google/common/util/concurrent/UninterruptiblesTest$JoinTarget.class
./guava/src/com/google/common/util/concurrent/Uninterruptibles.java
./guava/target/classes/com/google/common/util/concurrent/Uninterruptibles.class
./android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
./android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java
/*
 * Copyright (C) 2011 The Guava Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except
 * in compliance with the License. You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software distributed under the License
 * is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express
 * or implied. See the License for the specific language governing permissions and limitations under
 * the License.
 */

package com.google.common.util.concurrent;

import static com.google.common.util.concurrent.Internal.toNanosSaturated;
import static java.util.concurrent.TimeUnit.NANOSECONDS;

import com.google.common.annotations.Beta;
import com.google.common.annotations.GwtCompatible;
import com.google.common.annotations.GwtIncompatible;
import com.google.common.base.Preconditions;
import com.google.errorprone.annotations.CanIgnoreReturnValue;
import java.time.Duration;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.CancellationException;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;
import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.Lock;

/**
 * Utilities for treating interruptible operations as uninterruptible. In all cases, if a thread is
 * interrupted during such a call, the call continues to block until the result is available or the
 * timeout elapses, and only then re-interrupts the thread.
 *
 * @author Anthony Zana
 * @since 10.0
 */
@GwtCompatible(emulated = true)
public final class Uninterruptibles {

  // Implementation Note: As of 3-7-11, the logic for each blocking/timeout
  // methods is identical, save for method being invoked.

  /** Invokes {@code latch.}{@link CountDownLatch#await() await()} uninterruptibly. */
  @GwtIncompatible // concurrency
  public static void awaitUninterruptibly(CountDownLatch latch) {
    boolean interrupted = false;
    try {
      while (true) {
        try {
          latch.await();
          return;
        } catch (InterruptedException e) {
          interrupted = true;
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }

  /**
   * Invokes {@code latch.}{@link CountDownLatch#await(long, TimeUnit) await(timeout, unit)}
   * uninterruptibly.
   *
   * @since 28.0
   */
  @CanIgnoreReturnValue // TODO(cpovirk
...[6129 characters omitted]...
e
  @GwtIncompatible // java.time.Duration
  @Beta
  public static <V> V getUninterruptibly(Future<V> future, Duration timeout)
      throws ExecutionException, TimeoutException {
    return getUninterruptibly(future, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
  }

  /**
   * Invokes {@code future.}{@link Future#get(long, TimeUnit) get(timeout, unit)} uninterruptibly.
   *
   * <p>Similar methods:
   *
   * <ul>
   *   <li>To retrieve a result from a {@code Future} that is already done, use {@link
   *       Futures#getDone Futures.getDone}.
   *   <li>To treat {@link InterruptedException} uniformly with other exceptions, use {@link
   *       Futures#getChecked(Future, Class, long, TimeUnit) Futures.getChecked}.
   *   <li>To get uninterruptibility and remove checked exceptions, use {@link
   *       Futures#getUnchecked}.
   * </ul>
   *
   * @throws ExecutionException if the computation threw an exception
   * @throws CancellationException if the computation was cancelled
   * @throws TimeoutException if the wait timed out
   */
  @CanIgnoreReturnValue
  @GwtIncompatible // TODO
  @SuppressWarnings("GoodTime") // should accept a java.time.Duration
  public static <V> V getUninterruptibly(Future<V> future, long timeout, TimeUnit unit)
      throws ExecutionException, TimeoutException {
    boolean interrupted = false;
    try {
      long remainingNanos = unit.toNanos(timeout);
      long end = System.nanoTime() + remainingNanos;

      while (true) {
        try {
          // Future treats negative timeouts just like zero.
          return future.get(remainingNanos, NANOSECONDS);
        } catch (InterruptedException e) {
          interrupted = true;
          remainingNanos = end - System.nanoTime();
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }

  /** Invokes {@code queue.}{@link BlockingQueue#take() take()} uninterruptibly. */
  @GwtIncompatible // concurrency
  public static <E> E takeUninterruptibly(BlockingQueue<E> queue) {
    boolean interrupted = false;
    try {
      while (true) {
        try {
          return queue.take();
        } catch (InterruptedException e) {
          interrupted = true;
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }

  /**
   * Invokes {@code queue.}{@link BlockingQueue#put(Object) put(element)} uninterruptibly.
   *
   * @throws ClassCastException if the class of the specified element prevents it from being added
   *     to the given queue
   * @throws IllegalArgumentException if some property of the specified element prevents it from
   *     being added to the given queue
   */
  @GwtIncompatible // concurrency
  public static <E> void putUninterruptibly(BlockingQueue<E> queue, E element) {
    boolean interrupted = false;
    try {
      while (true) {
        try {
          queue.put(element);
          return;
        } catch (InterruptedException e) {
          interrupted = true;
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }

  // TODO(user): Support Sleeper somehow (wrapper or interface method)?
  /**
   * Invokes {@code unit.}{@link TimeUnit#sleep(long) sleep(sleepFor)} uninterruptibly.
   *
   * @since 28.0
   */
  @GwtIncompatible // concurrency
  @Beta
  public static void sleepUninterruptibly(Duration sleepFor) {
    sleepUninterruptibly(toNanosSaturated(sleepFor), TimeUnit.NANOSECONDS);
  }

  // TODO(user): Support Sleeper somehow (wrapper or interface method)?
  /** Invokes {@code unit.}{@link TimeUnit#sleep(long) sleep(sleepFor)} uninterruptibly. */
  @GwtIncompatible // concurrency
  @SuppressWarnings("GoodTime") // should accept a java.time.Duration
  public static void sleepUninterruptibly(long sleepFor, TimeUnit unit) {
    boolean interrupted = false;
    try {
      long remainingNanos = unit.toNanos(sleepFor);
      long end = System.nanoTime() + remainingNanos;
      while (true) {
        try {
          // TimeUnit.sleep() treats negative timeouts just like zero.
          NANOSECONDS.sleep(remainingNanos);
          return;
        } catch (InterruptedException e) {
          interrupted = true;
          remainingNanos = end - System.nanoTime();
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }

  /**
   * Invokes {@code semaphore.}{@link Semaphore#tryAcquire(int, long, TimeUnit) tryAcquire(1,
   * timeout, unit)} uninterruptibly.
   *
   * @since 28.0
   */
  @GwtIncompatible // concurrency
  @Beta
  public static boolean tryAcquireUninterruptibly(Semaphore semaphore, Duration timeout) {
    return tryAcquireUninterruptibly(semaphore, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
  }

  /**
   * Invokes {@code semaphore.}{@link Semaphore#tryAcquire(int, long, TimeUnit) tryAcquire(1,
   * timeout, unit)} uninterruptibly.
   *
   * @since 18.0
   */
  @GwtIncompatible // concurrency
  @SuppressWarnings("GoodTime") // should accept a java.time.Duration
  public static boolean tryAcquireUninterruptibly(
      Semaphore semaphore, long timeout, TimeUnit unit) {
    return tryAcquireUninterruptibly(semaphore, 1, timeout, unit);
  }

  /**
   * Invokes {@code semaphore.}{@link Semaphore#tryAcquire(int, long, TimeUnit) tryAcquire(permits,
   * timeout, unit)} uninterruptibly.
   *
   * @since 28.0
   */
  @GwtIncompatible // concurrency
  @Beta
  public static boolean tryAcquireUninterruptibly(
      Semaphore semaphore, int permits, Duration timeout) {
    return tryAcquireUninterruptibly(
        semaphore, permits, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
  }

  /**
   * Invokes {@code semaphore.}{@link Semaphore#tryAcquire(int, long, TimeUnit) tryAcquire(permits,
   * timeout, unit)} uninterruptibly.
   *
   * @since 18.0
   */
  @GwtIncompatible // concurrency
  @SuppressWarnings("GoodTime") // should accept a java.time.Duration
  public static boolean tryAcquireUninterruptibly(
      Semaphore semaphore, int permits, long timeout, TimeUnit unit) {
    boolean interrupted = false;
    try {
      long remainingNanos = unit.toNanos(timeout);
      long end = System.nanoTime() + remainingNanos;

      while (true) {
        try {
          // Semaphore treats negative timeouts just like zero.
          return semaphore.tryAcquire(permits, remainingNanos, NANOSECONDS);
        } catch (InterruptedException e) {
          interrupted = true;
          remainingNanos = end - System.nanoTime();
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }

  /**
   * Invokes {@code lock.}{@link Lock#tryLock(long, TimeUnit) tryLock(timeout, unit)}
   * uninterruptibly.
   *
   * @since NEXT
   */
  @GwtIncompatible // concurrency
  @Beta
  public static boolean tryLockUninterruptibly(Lock lock, Duration timeout) {
    return tryLockUninterruptibly(lock, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
  }

  /**
   * Invokes {@code lock.}{@link Lock#tryLock(long, TimeUnit) tryLock(timeout, unit)}
   * uninterruptibly.
   *
   * @since NEXT
   */
  @GwtIncompatible // concurrency
  @SuppressWarnings("GoodTime") // should accept a java.time.Duration
  public static boolean tryLockUninterruptibly(Lock lock, long timeout, TimeUnit unit) {
    boolean interrupted = false;
    try {
      long remainingNanos = unit.toNanos(timeout);
      long end = System.nanoTime() + remainingNanos;

      while (true) {
        try {
          return lock.tryLock(remainingNanos, NANOSECONDS);
        } catch (InterruptedException e) {
          interrupted = true;
          remainingNanos = end - System.nanoTime();
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }

  // TODO(user): Add support for waitUninterruptibly.

  private Uninterruptibles() {}
}
./guava-tests/test/com/google/common/collect/MapMakerTest.java
./guava-tests/test/com/google/common/eventbus/DispatcherTest.java
./guava-tests/test/com/google/common/util/concurrent/InterruptibleTaskTest.java
./guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
./guava-tests/test/com/google/common/util/concurrent/FuturesTest.java
./guava-tests/test/com/google/common/util/concurrent/ServiceManagerTest.java
./guava-tests/test/com/google/common/util/concurrent/GeneratedMonitorTest.java
./guava-tests/test/com/google/common/util/concurrent/FuturesTransformAsyncTest.java
./guava-tests/test/com/google/common/util/concurrent/SequentialExecutorTest.java
./guava-tests/test/com/google/common/util/concurrent/AbstractFutureTest.java
./guava/src/com/google/common/util/concurrent/Monitor.java
./guava/src/com/google/common/util/concurrent/ForwardingCondition.java
./guava/src/com/google/common/util/concurrent/Uninterruptibles.java
./android/guava-tests/test/com/google/common/collect/MapMakerTest.java
./android/guava-tests/test/com/google/common/eventbus/DispatcherTest.java
./android/guava-tests/test/com/google/common/util/concurrent/InterruptibleTaskTest.java
./android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
./android/guava-tests/test/com/google/common/util/concurrent/FuturesTest.java
./android/guava-tests/test/com/google/common/util/concurrent/ServiceManagerTest.java
./android/guava-tests/test/com/google/common/util/concurrent/GeneratedMonitorTest.java
./android/guava-tests/test/com/google/common/util/concurrent/FuturesTransformAsyncTest.java
./android/guava-tests/test/com/google/common/util/concurrent/SequentialExecutorTest.java
./android/guava-tests/test/com/google/common/util/concurrent/AbstractFutureTest.java
./android/guava/src/com/google/common/util/concurrent/Monitor.java
./android/guava/src/com/google/common/util/concurrent/ForwardingCondition.java
./android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java

~~~

**Result 2**

~~~
exit code 0, 0.2s
/*
 * Copyright (C) 2011 The Guava Authors
 *
 * Licensed under the Apache License, Version 2.0 (the "License"); you may not
 * use this file except in compliance with the License. You may obtain a copy of
 * the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
 * WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
 * License for the specific language governing permissions and limitations under
 * the License.
 */

package com.google.common.util.concurrent;

import static com.google.common.util.concurrent.InterruptionUtil.repeatedlyInterruptTestThread;
import static com.google.common.util.concurrent.Uninterruptibles.awaitUninterruptibly;
import static com.google.common.util.concurrent.Uninterruptibles.joinUninterruptibly;
import static com.google.common.util.concurrent.Uninterruptibles.putUninterruptibly;
import static com.google.common.util.concurrent.Uninterruptibles.takeUninterruptibly;
import static com.google.common.util.concurrent.Uninterruptibles.tryAcquireUninterruptibly;
import static com.google.common.util.concurrent.Uninterruptibles.tryLockUninterruptibly;
import static java.util.concurrent.TimeUnit.MILLISECONDS;
import static java.util.concurrent.TimeUnit.SECONDS;

import com.google.common.base.Preconditions;
import com.google.common.base.Stopwatch;
import com.google.common.testing.NullPointerTester;
import com.google.common.testing.TearDown;
import com.google.common.testing.TearDownStack;
import com.google.errorprone.annotations.CanIgnoreReturnValue;
import java.util.Date;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;
import junit.framework.TestCase;

/**
 * Tests for {@link Uninterruptibles}.
 *
 * @author Anthony Zana
 */

public class UninterruptiblesTest extends TestCase {
  private static final String EXPECTED_TAKE = "expectedTake";

  /** Timeout to use when we don't expect the timeout to expire. */
  private static final long LONG_DELAY_MS = 2500;

  private static final long SLEEP_SLACK = 2;

  private final TearDownStack tearDownStack = new TearDownStack();

  // NOTE: All durations in these tests are expressed in milliseconds
  @Override
  protected void setUp() {
    // Clear any previous interrupt before running the test.
    if (Thread.currentThread().isInterrupted()) {
      throw new AssertionError(
          "Thread interrupted on test entry. "
              + "Some test probably didn't clear the interrupt state");
    }

    tearDownStack.addTearDown(
        new TearDown() {
          @Override
          public void tearDown() {
            Thread.interrupted();
          }
        });
  }

  @Override
  protected void tearDown() {
    tearDownStack.runTearDown();
  }

  public void testNull() throws Exception {
    new NullPointerTester()
        .setDefault(CountDownLatch.class, new CountDownLatch(0))
        .setDefault(Semaphore.class, new Semaphore(999))
        .testAllPublicStaticMethods(Uninterruptibles.class);
  }

  // IncrementableCountDownLatch.await() tests

  // CountDownLatch.await() tests

  // Condition.await() tests
  public void testConditionAwaitTimeoutExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Condition condition = TestCondition.create();

    boolean signaledBeforeTimeout = awaitUninterruptibly(condition, 500, MILLISECONDS);

    assertFalse(signaledBeforeTimeout);
    assertAtLeastTimePassed(stopwatch, 500);
    assertNotInterrupted();
  }

  public void testConditionAwaitTimeoutNotExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Condition condition = TestCondition.createAndSignalAfter(500, MILLISECONDS);

    boolean signaledBeforeTimeout = awaitUninterruptibly(condition, 1500, MILLISECONDS);

    assertTrue(signaledBeforeTimeout);
    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);
    assertNotInterrupted();
  }

  public void testConditionAwaitInterruptedTimeoutExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Condition condition = TestCondition.create();
    requestInterruptIn(500);

    boolean signaledBeforeTimeout = awaitUninterruptibly(condition, 1000, MILLISECONDS);

    assertFalse(signaledBeforeTimeout);
    assertAtLeastTimePassed(stopwatch, 1000);
    assertInterrupted();
  }

  public void testConditionAwaitInterruptedTimeoutNotExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Condition condition = TestCondition.createAndSignalAfter(1000, MILLISECONDS);
    requestInterruptIn(500);

    boolean signaledBeforeTimeout = awaitUninterruptibly(condition, 1500, MILLISECONDS);

    assertTrue(signaledBeforeTimeout);
    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);
    assertInterrupted();
  }

  // Lock.tryLock() tests
  public void testTryLockTimeoutExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Lock lock = new ReentrantLock();
    Thread lockThread = acquireFor(lock, 5, SECONDS);

    boolean lockAcquired = tryLockUninterruptibly(lock, 500, MILLISECONDS);

    assertFalse(lockAcquired);
    assertAtLeastTimePassed(stopwatch, 500);
    assertNotInterrupted();

    // finish locking thread
    lockThread.interrupt();
  }

  public void testTryLockTimeoutNotExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Lock lock = new ReentrantLock();
    acquireFor(lock, 500, MILLISECONDS);

    boolean signaledBeforeTimeout = tryLockUninterruptibly(lock, 1500, MILLISECONDS);

    assertTrue(signaledBeforeTime
...[14537 characters omitted]...
blerThread.start();
    }
  }

  /** Manages a {@link Semaphore} and associated timings. */
  private static final class TimedSemaphore {
    final Semaphore semaphore;
    final Completion completed;

    /**
     * Create a {@link Release} which will release a semaphore permit in {@code countdownInMillis}.
     */
    static TimedSemaphore createWithDelay(long countdownInMillis) {
      return new TimedSemaphore(countdownInMillis);
    }

    private TimedSemaphore(long countdownInMillis) {
      this.semaphore = new Semaphore(0);
      this.completed = new Completion(countdownInMillis);
      scheduleRelease(countdownInMillis);
    }

    /**
     * Requests a permit from the semaphore with a timeout and asserts that operation completed in
     * the expected timeframe.
     */
    void tryAcquireSuccessfully(long timeoutMillis) {
      assertTrue(tryAcquireUninterruptibly(semaphore, timeoutMillis, MILLISECONDS));
      completed.assertCompletionExpected();
    }

    void tryAcquireSuccessfully(int permits, long timeoutMillis) {
      assertTrue(tryAcquireUninterruptibly(semaphore, permits, timeoutMillis, MILLISECONDS));
      completed.assertCompletionExpected();
    }

    /**
     * Requests a permit from the semaphore with a timeout and asserts that the wait returned within
     * the expected timeout.
     */
    private void tryAcquireUnsuccessfully(long timeoutMillis) {
      assertFalse(tryAcquireUninterruptibly(semaphore, timeoutMillis, MILLISECONDS));
      completed.assertCompletionNotExpected(timeoutMillis);
    }

    private void tryAcquireUnsuccessfully(int permits, long timeoutMillis) {
      assertFalse(tryAcquireUninterruptibly(semaphore, permits, timeoutMillis, MILLISECONDS));
      completed.assertCompletionNotExpected(timeoutMillis);
    }

    private void scheduleRelease(long countdownInMillis) {
      DelayedActionRunnable toRun = new Release(semaphore, countdownInMillis);
      // TODO(cpovirk): automatically fail the test if this thread throws
      Thread releaserThread = new Thread(toRun);
      releaserThread.start();
    }
  }

  private abstract static class DelayedActionRunnable implements Runnable {
    private final long tMinus;

    protected DelayedActionRunnable(long tMinus) {
      this.tMinus = tMinus;
    }

    @Override
    public final void run() {
      try {
        Thread.sleep(tMinus);
      } catch (InterruptedException e) {
        throw new AssertionError(e);
      }
      doAction();
    }

    protected abstract void doAction();
  }

  private static class CountDown extends DelayedActionRunnable {
    private final CountDownLatch latch;

    public CountDown(CountDownLatch latch, long tMinus) {
      super(tMinus);
      this.latch = latch;
    }

    @Override
    protected void doAction() {
      latch.countDown();
    }
  }

  private static class EnableWrites extends DelayedActionRunnable {
    private final BlockingQueue<String> queue;

    public EnableWrites(BlockingQueue<String> queue, long tMinus) {
      super(tMinus);
      assertFalse(queue.isEmpty());
      assertFalse(queue.offer("shouldBeRejected"));
      this.queue = queue;
    }

    @Override
    protected void doAction() {
      assertNotNull(queue.remove());
    }
  }

  private static class EnableReads extends DelayedActionRunnable {
    private final BlockingQueue<String> queue;

    public EnableReads(BlockingQueue<String> queue, long tMinus) {
      super(tMinus);
      assertTrue(queue.isEmpty());
      this.queue = queue;
    }

    @Override
    protected void doAction() {
      assertTrue(queue.offer(EXPECTED_TAKE));
    }
  }

  private static final class TimedThread {
    private final Thread thread;
    private final Completion completed;

    static TimedThread createWithDelay(long countdownInMillis) {
      return new TimedThread(countdownInMillis);
    }

    private TimedThread(long expectedCompletionWaitMillis) {
      completed = new Completion(expectedCompletionWaitMillis);
      thread = new Thread(new JoinTarget(expectedCompletionWaitMillis));
      thread.start();
    }

    void joinSuccessfully() {
      Uninterruptibles.joinUninterruptibly(thread);
      completed.assertCompletionExpected();
      assertEquals(Thread.State.TERMINATED, thread.getState());
    }

    void joinSuccessfully(long timeoutMillis) {
      Uninterruptibles.joinUninterruptibly(thread, timeoutMillis, MILLISECONDS);
      completed.assertCompletionExpected();
      assertEquals(Thread.State.TERMINATED, thread.getState());
    }

    void joinUnsuccessfully(long timeoutMillis) {
      Uninterruptibles.joinUninterruptibly(thread, timeoutMillis, MILLISECONDS);
      completed.assertCompletionNotExpected(timeoutMillis);
      assertFalse(Thread.State.TERMINATED.equals(thread.getState()));
    }
  }

  private static class JoinTarget extends DelayedActionRunnable {
    public JoinTarget(long tMinus) {
      super(tMinus);
    }

    @Override
    protected void doAction() {}
  }

  private static class Release extends DelayedActionRunnable {
    private final Semaphore semaphore;

    public Release(Semaphore semaphore, long tMinus) {
      super(tMinus);
      this.semaphore = semaphore;
    }

    @Override
    protected void doAction() {
      semaphore.release(10);
    }
  }

  private static void sleepSuccessfully(long sleepMillis) {
    Completion completed = new Completion(sleepMillis - SLEEP_SLACK);
    Uninterruptibles.sleepUninterruptibly(sleepMillis, MILLISECONDS);
    completed.assertCompletionExpected();
  }

  private static void assertTimeNotPassed(Stopwatch stopwatch, long timelimitMillis) {
    long elapsedMillis = stopwatch.elapsed(MILLISECONDS);
    assertTrue(elapsedMillis < timelimitMillis);
  }

  /**
   * Await an interrupt, then clear the interrupt status. Similar to {@code
   * assertTrue(Thread.interrupted())} except that this version tolerates late interrupts.
   */
  private static void assertInterrupted() {
    try {
      /*
       * The sleep() will end immediately if we've already been interrupted or
       * wait patiently for the interrupt if not.
       */
      Thread.sleep(LONG_DELAY_MS);
      fail("Dude, where's my interrupt?");
    } catch (InterruptedException expected) {
    }
  }

  private static void assertNotInterrupted() {
    assertFalse(Thread.interrupted());
  }

  private static void requestInterruptIn(long millis) {
    InterruptionUtil.requestInterruptIn(millis, MILLISECONDS);
  }

  @CanIgnoreReturnValue
  private static Thread acquireFor(final Lock lock, final long duration, final TimeUnit unit) {
    final CountDownLatch latch = new CountDownLatch(1);
    Thread thread =
        new Thread() {
          @Override
          public void run() {
            lock.lock();
            latch.countDown();
            try {
              Thread.sleep(unit.toMillis(duration));
            } catch (InterruptedException e) {
              // simply finish execution
            } finally {
              lock.unlock();
            }
          }
        };
    thread.setDaemon(true);
    thread.start();
    awaitUninterruptibly(latch);
    return thread;
  }

  private static class TestCondition implements Condition {
    private final Lock lock;
    private final Condition condition;

    private TestCondition(Lock lock, Condition condition) {
      this.lock = lock;
      this.condition = condition;
    }

    static TestCondition createAndSignalAfter(long delay, TimeUnit unit) {
      final TestCondition testCondition = create();

      ScheduledExecutorService scheduledPool = Executors.newScheduledThreadPool(1);
      // If signal() fails somehow, we should see a failed test, even without looking at the Future.
      Future<?> unused =
          scheduledPool.schedule(
              new Runnable() {
                @Override
                public void run() {
                  testCondition.signal();
                }
              },
              delay,
              unit);

      return testCondition;
    }

    static TestCondition create() {
      Lock lock = new ReentrantLock();
      Condition condition = lock.newCondition();
      return new TestCondition(lock, condition);
    }

    @Override
    public void await() throws InterruptedException {
      lock.lock();
      try {
        condition.await();
      } finally {
        lock.unlock();
      }
    }

    @Override
    public boolean await(long time, TimeUnit unit) throws InterruptedException {
      lock.lock();
      try {
        return condition.await(time, unit);
      } finally {
        lock.unlock();
      }
    }

    @Override
    public void awaitUninterruptibly() {
      lock.lock();
      try {
        condition.awaitUninterruptibly();
      } finally {
        lock.unlock();
      }
    }

    @Override
    public long awaitNanos(long nanosTimeout) throws InterruptedException {
      lock.lock();
      try {
        return condition.awaitNanos(nanosTimeout);
      } finally {
        lock.unlock();
      }
    }

    @Override
    public boolean awaitUntil(Date deadline) throws InterruptedException {
      lock.lock();
      try {
        return condition.awaitUntil(deadline);
      } finally {
        lock.unlock();
      }
    }

    @Override
    public void signal() {
      lock.lock();
      try {
        condition.signal();
      } finally {
        lock.unlock();
      }
    }

    @Override
    public void signalAll() {
      lock.lock();
      try {
        condition.signalAll();
      } finally {
        lock.unlock();
      }
    }
  }
}
181807f39 Implement tryLockUninterruptibly
7752a0b19 Rename package-private Duration APIs:   saturatedToNanos() -> toNanosSaturated()   saturatedToMillis() -> toMillisSaturated()
bf9e8fa95 Prepare for release 28.0.
401afeabb Add Duration-based overloads to Uninterruptibles.
6242bdd27 Remove @Beta from APIs:
a5cafa67d Enable GoodTime API checker for Guava
7abf5990b Group overloads together.
5cb62f8b8 Prepare for release 23.6.

~~~

#### 3. bash

~~~
cd /testbed; git show --stat 181807f39 | cat; diff guava/src/com/google/common/util/concurrent/Uninterruptibles.java android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java; diff guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java && echo same; sed -n 160,260p guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java; grep -rn "tryLockUninterruptibly" --include=* . -l | grep -v '/target/\|\.git/'; ls; find . -name '*UninterruptiblesTest_gwt*' ; git log --oneline -5 -S'Uninterruptibly(' -- guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
~~~

**Result 3**

~~~
exit code 0, 0.8s
commit 181807f3951db714f0fb77f24c031460612ce916
Author: [author removed]
Date:   Tue May 5 13:29:11 2020 -0700

    Implement tryLockUninterruptibly

    Fixes #3880

    RELNOTES=n/a

    -------------
    Created by MOE: https://github.com/google/moe
    MOE_MIGRATED_REVID=310009910

 .../util/concurrent/UninterruptiblesTest.java      | 84 ++++++++++++++++++++++
 .../common/util/concurrent/Uninterruptibles.java   | 30 ++++++++
 .../util/concurrent/UninterruptiblesTest.java      | 84 ++++++++++++++++++++++
 .../common/util/concurrent/Uninterruptibles.java   | 42 +++++++++++
 4 files changed, 240 insertions(+)
17d16
< import static com.google.common.util.concurrent.Internal.toNanosSaturated;
20d18
< import com.google.common.annotations.Beta;
25d22
< import java.time.Duration;
74,86d70
<    *
<    * @since 28.0
<    */
<   @CanIgnoreReturnValue // TODO(cpovirk): Consider being more strict.
<   @GwtIncompatible // concurrency
<   @Beta
<   public static boolean awaitUninterruptibly(CountDownLatch latch, Duration timeout) {
<     return awaitUninterruptibly(latch, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
<   }
<
<   /**
<    * Invokes {@code latch.}{@link CountDownLatch#await(long, TimeUnit) await(timeout, unit)}
<    * uninterruptibly.
117,128d100
<    * @since 28.0
<    */
<   @GwtIncompatible // concurrency
<   @Beta
<   public static boolean awaitUninterruptibly(Condition condition, Duration timeout) {
<     return awaitUninterruptibly(condition, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
<   }
<
<   /**
<    * Invokes {@code condition.}{@link Condition#await(long, TimeUnit) await(timeout, unit)}
<    * uninterruptibly.
<    *
177,188d148
<    *
<    * @since 28.0
<    */
<   @GwtIncompatible // concurrency
<   @Beta
<   public static void joinUninterruptibly(Thread toJoin, Duration timeout) {
<     joinUninterruptibly(toJoin, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
<   }
<
<   /**
<    * Invokes {@code unit.}{@link TimeUnit#timedJoin(Thread, long) timedJoin(toJoin, timeout)}
<    * uninterruptibly.
267,293d226
<    * @since 28.0
<    */
<   @CanIgnoreReturnValue
<   @GwtIncompatible // java.time.Duration
<   @Beta
<   public static <V> V getUninterruptibly(Future<V> future, Duration timeout)
<       throws ExecutionException, TimeoutException {
<     return getUninterruptibly(future, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
<   }
<
<   /**
<    * Invokes {@code future.}{@link Future#get(long, TimeUnit) get(timeout, unit)} uninterruptibly.
<    *
<    * <p>Similar methods:
<    *
<    * <ul>
<    *   <li>To retrieve a result from a {@code Future} that is already done, use {@link
<    *       Futures#getDone Futures.getDone}.
<    *   <li>To treat {@link InterruptedException} uniformly with other exceptions, use {@link
<    *       Futures#getChecked(Future, Class, long, TimeUnit) Futures.getChecked}.
<    *   <li>To get uninterruptibility and remove checked exceptions, use {@link
<    *       Futures#getUnchecked}.
<    * </ul>
<    *
<    * @throws ExecutionException if the computation threw an exception
<    * @throws CancellationException if the computation was cancelled
<    * @throws TimeoutException if the wait timed out
368,379d300
<   /**
<    * Invokes {@code unit.}{@link TimeUnit#sleep(long) sleep(sleepFor)} uninterruptibly.
<    *
<    * @since 28.0
<    */
<   @GwtIncompatible // concurrency
<   @Beta
<   public static void sleepUninterruptibly(Duration sleepFor) {
<     sleepUninterruptibly(toNanosSaturated(sleepFor), TimeUnit.NANOSECONDS);
<   }
<
<   // TODO(user): Support Sleeper somehow (wrapper or interface method)?
409,420d329
<    * @since 28.0
<    */
<   @GwtIncompatible // concurrency
<   @Beta
<   public static boolean tryAcquireUninterruptibly(Semaphore semaphore, Duration timeout) {
<     return tryAcquireUninterruptibly(semaphore, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
<   }
<
<   /**
<    * Invokes {@code semaphore.}{@link Semaphore#tryAcquire(int, long, TimeUnit) tryAcquire(1,
<    * timeout, unit)} uninterruptibly.
<    *
434,447d342
<    * @since 28.0
<    */
<   @GwtIncompatible // concurrency
<   @Beta
<   public static boolean tryAcquireUninterruptibly(
<       Semaphore semaphore, int permits, Duration timeout) {
<     return tryAcquireUninterruptibly(
<         semaphore, permits, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
<   }
<
<   /**
<    * Invokes {@code semaphore.}{@link Semaphore#tryAcquire(int, long, TimeUnit) tryAcquire(permits,
<    * timeout, unit)} uninterruptibly.
<    *
473,484d367
<   }
<
<   /**
<    * Invokes {@code lock.}{@link Lock#tryLock(long, TimeUnit) tryLock(timeout, unit)}
<    * uninterruptibly.
<    *
<    * @since NEXT
<    */
<   @GwtIncompatible // concurrency
<   @Beta
<   public static boolean tryLockUninterruptibly(Lock lock, Duration timeout) {
<     return tryLockUninterruptibly(lock, toNanosSaturated(timeout), TimeUnit.NANOSECONDS);
same
    lockThread.interrupt();
  }

  public void testTryLockTimeoutNotExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Lock lock = new ReentrantLock();
    acquireFor(lock, 500, MILLISECONDS);

    boolean signaledBeforeTimeout = tryLockUninterruptibly(lock, 1500, MILLISECONDS);

    assertTrue(signaledBeforeTimeout);
    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);
    assertNotInterrupted();
  }

  public void testTryLockInterruptedTimeoutExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Lock lock = new ReentrantLock();
    Thread lockThread = acquireFor(lock, 5, SECONDS);
    requestInterruptIn(500);

    boolean signaledBeforeTimeout = tryLockUninterruptibly(lock, 1000, MILLISECONDS);

    assertFalse(signaledBeforeTimeout);
    assertAtLeastTimePassed(stopwatch, 1000);
    assertInterrupted();

    // finish locking thread
    lockThread.interrupt();
  }

  public void testTryLockInterruptedTimeoutNotExceeded() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    Lock lock = new ReentrantLock();
    acquireFor(lock, 1000, MILLISECONDS);
    requestInterruptIn(500);

    boolean signaledBeforeTimeout = tryLockUninterruptibly(lock, 1500, MILLISECONDS);

    assertTrue(signaledBeforeTimeout);
    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);
    assertInterrupted();
  }

  // BlockingQueue.put() tests
  public void testPutWithNoWait() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    BlockingQueue<String> queue = new ArrayBlockingQueue<>(999);
    putUninterruptibly(queue, "");
    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);
    assertEquals("", queue.peek());
  }

  public void testPutNoInterrupt() {
    TimedPutQueue queue = TimedPutQueue.createWithDelay(20);
    queue.putSuccessfully();
    assertNotInterrupted();
  }

  public void testPutSingleInterrupt() {
    TimedPutQueue queue = TimedPutQueue.createWithDelay(50);
    requestInterruptIn(10);
    queue.putSuccessfully();
    assertInterrupted();
  }

  public void testPutMultiInterrupt() {
    TimedPutQueue queue = TimedPutQueue.createWithDelay(100);
    repeatedlyInterruptTestThread(20, tearDownStack);
    queue.putSuccessfully();
    assertInterrupted();
  }

  // BlockingQueue.take() tests
  public void testTakeWithNoWait() {
    Stopwatch stopwatch = Stopwatch.createStarted();
    BlockingQueue<String> queue = new ArrayBlockingQueue<>(1);
    assertTrue(queue.offer(""));
    assertEquals("", takeUninterruptibly(queue));
    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);
  }

  public void testTakeNoInterrupt() {
    TimedTakeQueue queue = TimedTakeQueue.createWithDelay(20);
    queue.takeSuccessfully();
    assertNotInterrupted();
  }

  public void testTakeSingleInterrupt() {
    TimedTakeQueue queue = TimedTakeQueue.createWithDelay(50);
    requestInterruptIn(10);
    queue.takeSuccessfully();
    assertInterrupted();
  }

  public void testTakeMultiInterrupt() {
    TimedTakeQueue queue = TimedTakeQueue.createWithDelay(100);
    repeatedlyInterruptTestThread(20, tearDownStack);
    queue.takeSuccessfully();
    assertInterrupted();
  }
./guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
./guava/src/com/google/common/util/concurrent/Uninterruptibles.java
./android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
./android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java
CONTRIBUTING.md
CONTRIBUTORS
COPYING
README.md
android
cycle_whitelist.txt
futures
guava
guava-bom
guava-testlib
guava-tests
javadoc-stylesheet.css
pom.xml
refactorings
target
util
181807f39 Implement tryLockUninterruptibly
794a8ca43 Add Uninterruptibles methods for Condition.
8d8eebc9f Release most of UninterruptiblesTest and UninterruptibleFutureTest to Guava. I've excluded the CountDownLatch tests, which are currently intertwined with some other Google-internal tests.

~~~

#### 4. bash

~~~
cd /testbed; grep -n "Duration\|toNanosSaturated" -r guava/src/com/google/common/util/concurrent/Internal.java; grep -n "createWithDelay\|class Completion" -A25 guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java | sed -n '/class Completion/,$p' | head -60; cat guava-tests/test/com/google/common/util/concurrent/InterruptionUtil.java | sed -n 30,140p; ls guava/target guava-tests/target guava-testlib/target android/guava/target 2>&1 | head -40; grep -rn "awaitTermination(" guava/src android/guava/src | head -20
~~~

**Result 4**

~~~
exit code 0, 0.2s
18:import java.time.Duration;
21:@GwtIncompatible // java.time.Duration
31:  static long toNanosSaturated(Duration duration) {
472:  private static final class Completion {
473-    final Stopwatch stopwatch;
474-    final long expectedCompletionWaitMillis;
475-
476-    Completion(long expectedCompletionWaitMillis) {
477-      this.expectedCompletionWaitMillis = expectedCompletionWaitMillis;
478-      stopwatch = Stopwatch.createStarted();
479-    }
480-
481-    /**
482-     * Asserts that the expected completion time has passed (and not "too much" time beyond that).
483-     */
484-    void assertCompletionExpected() {
485-      assertAtLeastTimePassed(stopwatch, expectedCompletionWaitMillis);
486-      assertTimeNotPassed(stopwatch, expectedCompletionWaitMillis + LONG_DELAY_MS);
487-    }
488-
489-    /**
490-     * Asserts that at least {@code timeout} has passed but the expected completion time has not.
491-     */
492-    void assertCompletionNotExpected(long timeout) {
493-      Preconditions.checkArgument(timeout < expectedCompletionWaitMillis);
494-      assertAtLeastTimePassed(stopwatch, timeout);
495-      assertTimeNotPassed(stopwatch, expectedCompletionWaitMillis);
496-    }
497-  }
--
522:    static TimedPutQueue createWithDelay(long countdownInMillis) {
523-      return new TimedPutQueue(countdownInMillis);
524-    }
525-
526-    private TimedPutQueue(long countdownInMillis) {
527-      this.queue = new ArrayBlockingQueue<>(1);
528-      assertTrue(queue.offer("blocksPutCallsUntilRemoved"));
529-      this.completed = new Completion(countdownInMillis);
530-      scheduleEnableWrites(this.queue, countdownInMillis);
531-    }
532-
533-    /** Perform a {@code put} and assert that operation completed in the expected timeframe. */
534-    void putSuccessfully() {
535-      putUninterruptibly(queue, "");
536-      completed.assertCompletionExpected();
537-      assertEquals("", queue.peek());
538-    }
539-
540-    private static void scheduleEnableWrites(BlockingQueue<String> queue, long countdownInMillis) {
541-      Runnable toRun = new EnableWrites(queue, countdownInMillis);
542-      // TODO(cpovirk): automatically fail the test if this thread throws
543-      Thread enablerThread = new Thread(toRun);
544-      enablerThread.start();
545-    }
546-  }
547-
--
557:    static TimedTakeQueue createWithDelay(long countdownInMillis) {
558-      return new TimedTakeQueue(countdownInMillis);
559-    }
560-
561-    private TimedTakeQueue(long countdownInMillis) {
562-      this.queue = new ArrayBlockingQueue<>(1);
 * Utilities for performing thread interruption in tests
 *
 * @author Kevin Bourrillion
 * @author Chris Povirk
 */
final class InterruptionUtil {
  private static final Logger logger = Logger.getLogger(InterruptionUtil.class.getName());

  /** Runnable which will interrupt the target thread repeatedly when run. */
  private static final class Interruptenator implements Runnable {
    private final long everyMillis;
    private final Thread interruptee;
    private volatile boolean shouldStop = false;

    Interruptenator(Thread interruptee, long everyMillis) {
      this.everyMillis = everyMillis;
      this.interruptee = interruptee;
    }

    @Override
    public void run() {
      while (true) {
        try {
          Thread.sleep(everyMillis);
        } catch (InterruptedException e) {
          // ok. just stop sleeping.
        }
        if (shouldStop) {
          break;
        }
        interruptee.interrupt();
      }
    }

    void stopInterrupting() {
      shouldStop = true;
    }
  }

  /** Interrupts the current thread after sleeping for the specified delay. */
  static void requestInterruptIn(final long time, final TimeUnit unit) {
    checkNotNull(unit);
    final Thread interruptee = Thread.currentThread();
    new Thread(
            new Runnable() {
              @Override
              public void run() {
                try {
                  unit.sleep(time);
                } catch (InterruptedException wontHappen) {
                  throw new AssertionError(wontHappen);
                }
                interruptee.interrupt();
              }
            })
        .start();
  }

  static void repeatedlyInterruptTestThread(
      long interruptPeriodMillis, TearDownAccepter tearDownAccepter) {
    final Interruptenator interruptingTask =
        new Interruptenator(Thread.currentThread(), interruptPeriodMillis);
    final Thread interruptingThread = new Thread(interruptingTask);
    interruptingThread.start();
    tearDownAccepter.addTearDown(
        new TearDown() {
          @Override
          public void tearDown() throws Exception {
            interruptingTask.stopInterrupting();
            interruptingThread.interrupt();
            joinUninterruptibly(interruptingThread, 2500, MILLISECONDS);
            Thread.interrupted();
            if (interruptingThread.isAlive()) {
              // This will be hidden by test-output redirection:
              logger.severe("InterruptenatorTask did not exit; future tests may be affected");
              /*
               * This won't do any good under JUnit 3, but I'll leave it around in
               * case we ever switch to JUnit 4:
               */
              fail();
            }
          }
        });
  }

  // TODO(cpovirk): promote to Uninterruptibles, and add untimed version
  private static void joinUninterruptibly(Thread thread, long timeout, TimeUnit unit) {
    boolean interrupted = false;
    try {
      long remainingNanos = unit.toNanos(timeout);
      long end = System.nanoTime() + remainingNanos;

      while (true) {
        try {
          // TimeUnit.timedJoin() treats negative timeouts just like zero.
          NANOSECONDS.timedJoin(thread, remainingNanos);
          return;
        } catch (InterruptedException e) {
          interrupted = true;
          remainingNanos = end - System.nanoTime();
        }
      }
    } finally {
      if (interrupted) {
        Thread.currentThread().interrupt();
      }
    }
  }
}
ls: cannot access 'android/guava/target': No such file or directory
guava-testlib/target:
classes
generated-sources
generated-test-sources
maven-status
reports
surefire
test-classes

guava-tests/target:
generated-test-sources
maven-status
reports
surefire
surefire-reports
test-classes

guava/target:
classes
dependency-maven-plugin-markers
generated-sources
jdk-sources
maven-status
reports
surefire
guava/src/com/google/common/util/concurrent/ForwardingExecutorService.java:48:  public boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
guava/src/com/google/common/util/concurrent/ForwardingExecutorService.java:49:    return delegate().awaitTermination(timeout, unit);
guava/src/com/google/common/util/concurrent/MoreExecutors.java:275:                    service.awaitTermination(terminationTimeout, timeUnit);
guava/src/com/google/common/util/concurrent/MoreExecutors.java:359:    public boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
guava/src/com/google/common/util/concurrent/MoreExecutors.java:586:    public final boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
guava/src/com/google/common/util/concurrent/MoreExecutors.java:587:      return delegate.awaitTermination(timeout, unit);
guava/src/com/google/common/util/concurrent/MoreExecutors.java:1077:      if (!service.awaitTermination(halfTimeoutNanos, TimeUnit.NANOSECONDS)) {
guava/src/com/google/common/util/concurrent/MoreExecutors.java:1081:        service.awaitTermination(halfTimeoutNanos, TimeUnit.NANOSECONDS);
guava/src/com/google/common/util/concurrent/WrappingExecutorService.java:159:  public final boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
guava/src/com/google/common/util/concurrent/WrappingExecutorService.java:160:    return delegate.awaitTermination(timeout, unit);
android/guava/src/com/google/common/util/concurrent/ForwardingExecutorService.java:48:  public boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
android/guava/src/com/google/common/util/concurrent/ForwardingExecutorService.java:49:    return delegate().awaitTermination(timeout, unit);
android/guava/src/com/google/common/util/concurrent/MoreExecutors.java:214:                    service.awaitTermination(terminationTimeout, timeUnit);
android/guava/src/com/google/common/util/concurrent/MoreExecutors.java:298:    public boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
android/guava/src/com/google/common/util/concurrent/MoreExecutors.java:525:    public final boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
android/guava/src/com/google/common/util/concurrent/MoreExecutors.java:526:      return delegate.awaitTermination(timeout, unit);
android/guava/src/com/google/common/util/concurrent/MoreExecutors.java:972:      if (!service.awaitTermination(halfTimeoutNanos, TimeUnit.NANOSECONDS)) {
android/guava/src/com/google/common/util/concurrent/MoreExecutors.java:976:        service.awaitTermination(halfTimeoutNanos, TimeUnit.NANOSECONDS);
android/guava/src/com/google/common/util/concurrent/WrappingExecutorService.java:159:  public final boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
android/guava/src/com/google/common/util/concurrent/WrappingExecutorService.java:160:    return delegate.awaitTermination(timeout, unit);

~~~

**Solver note**

~~~
Siblings need a `Duration` overload in both trees, so I'm writing the tests first for the issue's two methods and that form.


~~~

#### 5. edit

~~~
{
 "path": "guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "  // BlockingQueue.put() tests\n",
 "new": "  // ExecutorService.awaitTermination() tests\n  public void testAwaitTerminationNoTimeout() {\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(executor.isTerminated());\n    assertNotInterrupted();\n  }\n\n  public void testAwaitTerminationNoTimeoutAlreadyTerminated() {\n    ExecutorService executor = Executors.newFixedThreadPool(1);\n    executor.shutdown();\n    Thread.currentThread().interrupt();\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationNoTimeoutMultiInterrupt() {\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    repeatedlyInterruptTestThread(20, tearDownStack);\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationTimeoutExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(2000);\n    assertFalse(awaitTerminationUninterruptibly(executor, 500, MILLISECONDS));\n    assertAtLeastTimePassed(stopwatch, 500);\n    assertFalse(executor.isTerminated());\n    assertNotInterrupted();\n  }\n\n  public void testAwaitTerminationTimeoutNotExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));\n    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);\n    assertTrue(executor.isTerminated());\n    assertNotInterrupted();\n  }\n\n  public void testAwaitTerminationInterruptedTimeoutExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(3000);\n    requestInterruptIn(500);\n    assertFalse(awaitTerminationUninterruptibly(executor, 1000, MILLISECONDS));\n    assertAtLeastTimePassed(stopwatch, 1000);\n    assertFalse(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationInterruptedTimeoutNotExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(1000);\n    requestInterruptIn(500);\n    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));\n    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationMaxTimeoutInterrupted() {\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    requestInterruptIn(100);\n    assertTrue(awaitTerminationUninterruptibly(executor, Long.MAX_VALUE, SECONDS));\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationZeroAndNegativeTimeout() {\n    ExecutorService executor = Executors.newFixedThreadPool(1);\n    assertFalse(awaitTerminationUninterruptibly(executor, 0, MILLISECONDS));\n    assertFalse(awaitTerminationUninterruptibly(executor, -1, MILLISECONDS));\n    executor.shutdown();\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(awaitTerminationUninterruptibly(executor, 0, MILLISECONDS));\n    assertTrue(awaitTerminationUninterruptibly(executor, -1, MILLISECONDS));\n    assertNotInterrupted();\n  }\n\n  public void testAwaitTerminationDurationInterruptedTimeoutExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(3000);\n    requestInterruptIn(500);\n    assertFalse(awaitTerminationUninterruptibly(executor, Duration.ofMillis(1000)));\n    assertAtLeastTimePassed(stopwatch, 1000);\n    assertFalse(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationDurationInterruptedTimeoutNotExceeded() {\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    requestInterruptIn(100);\n    // Too long to be represented in nanoseconds, so this also tests saturation.\n    assertTrue(awaitTerminationUninterruptibly(executor, Duration.ofSeconds(Long.MAX_VALUE)));\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  // BlockingQueue.put() tests\n"
}
~~~

**Result 5**

~~~
Edited guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "  @CanIgnoreReturnValue\n  private static Thread acquireFor(",
 "new": "  /** Returns an executor that is shut down but has a task that runs for the given time. */\n  private static ExecutorService shutDownExecutorTerminatingAfter(long millis) {\n    ExecutorService executor = Executors.newFixedThreadPool(1);\n    executor.execute(new JoinTarget(millis));\n    executor.shutdown();\n    return executor;\n  }\n\n  @CanIgnoreReturnValue\n  private static Thread acquireFor("
}
~~~

**Result 6**

~~~
Edited guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "import static com.google.common.util.concurrent.Uninterruptibles.awaitUninterruptibly;\n",
 "new": "import static com.google.common.util.concurrent.Uninterruptibles.awaitTerminationUninterruptibly;\nimport static com.google.common.util.concurrent.Uninterruptibles.awaitUninterruptibly;\n"
}
~~~

**Result 7**

~~~
Edited guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "import java.util.Date;\nimport java.util.concurrent.ArrayBlockingQueue;\nimport java.util.concurrent.BlockingQueue;\nimport java.util.concurrent.CountDownLatch;\n",
 "new": "import java.time.Duration;\nimport java.util.Date;\nimport java.util.concurrent.ArrayBlockingQueue;\nimport java.util.concurrent.BlockingQueue;\nimport java.util.concurrent.CountDownLatch;\nimport java.util.concurrent.ExecutorService;\n"
}
~~~

**Result 8**

~~~
Edited guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "  // BlockingQueue.put() tests\n",
 "new": "  // ExecutorService.awaitTermination() tests\n  public void testAwaitTerminationNoTimeout() {\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(executor.isTerminated());\n    assertNotInterrupted();\n  }\n\n  public void testAwaitTerminationNoTimeoutAlreadyTerminated() {\n    ExecutorService executor = Executors.newFixedThreadPool(1);\n    executor.shutdown();\n    Thread.currentThread().interrupt();\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationNoTimeoutMultiInterrupt() {\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    repeatedlyInterruptTestThread(20, tearDownStack);\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationTimeoutExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(2000);\n    assertFalse(awaitTerminationUninterruptibly(executor, 500, MILLISECONDS));\n    assertAtLeastTimePassed(stopwatch, 500);\n    assertFalse(executor.isTerminated());\n    assertNotInterrupted();\n  }\n\n  public void testAwaitTerminationTimeoutNotExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));\n    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);\n    assertTrue(executor.isTerminated());\n    assertNotInterrupted();\n  }\n\n  public void testAwaitTerminationInterruptedTimeoutExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(3000);\n    requestInterruptIn(500);\n    assertFalse(awaitTerminationUninterruptibly(executor, 1000, MILLISECONDS));\n    assertAtLeastTimePassed(stopwatch, 1000);\n    assertFalse(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationInterruptedTimeoutNotExceeded() {\n    Stopwatch stopwatch = Stopwatch.createStarted();\n    ExecutorService executor = shutDownExecutorTerminatingAfter(1000);\n    requestInterruptIn(500);\n    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));\n    assertTimeNotPassed(stopwatch, LONG_DELAY_MS);\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationMaxTimeoutInterrupted() {\n    ExecutorService executor = shutDownExecutorTerminatingAfter(500);\n    requestInterruptIn(100);\n    assertTrue(awaitTerminationUninterruptibly(executor, Long.MAX_VALUE, SECONDS));\n    assertTrue(executor.isTerminated());\n    assertInterrupted();\n  }\n\n  public void testAwaitTerminationZeroAndNegativeTimeout() {\n    ExecutorService executor = Executors.newFixedThreadPool(1);\n    assertFalse(awaitTerminationUninterruptibly(executor, 0, MILLISECONDS));\n    assertFalse(awaitTerminationUninterruptibly(executor, -1, MILLISECONDS));\n    executor.shutdown();\n    awaitTerminationUninterruptibly(executor);\n    assertTrue(awaitTerminationUninterruptibly(executor, 0, MILLISECONDS));\n    assertTrue(awaitTerminationUninterruptibly(executor, -1, MILLISECONDS));\n    assertNotInterrupted();\n  }\n\n  // BlockingQueue.put() tests\n"
}
~~~

**Result 9**

~~~
Edited android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "  @CanIgnoreReturnValue\n  private static Thread acquireFor(",
 "new": "  /** Returns an executor that is shut down but has a task that runs for the given time. */\n  private static ExecutorService shutDownExecutorTerminatingAfter(long millis) {\n    ExecutorService executor = Executors.newFixedThreadPool(1);\n    executor.execute(new JoinTarget(millis));\n    executor.shutdown();\n    return executor;\n  }\n\n  @CanIgnoreReturnValue\n  private static Thread acquireFor("
}
~~~

**Result 10**

~~~
Edited android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "import static com.google.common.util.concurrent.Uninterruptibles.awaitUninterruptibly;\n",
 "new": "import static com.google.common.util.concurrent.Uninterruptibles.awaitTerminationUninterruptibly;\nimport static com.google.common.util.concurrent.Uninterruptibles.awaitUninterruptibly;\n"
}
~~~

**Result 11**

~~~
Edited android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java",
 "old": "import java.util.concurrent.CountDownLatch;\n",
 "new": "import java.util.concurrent.CountDownLatch;\nimport java.util.concurrent.ExecutorService;\n"
}
~~~

**Result 12**

~~~
Edited android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/run.sh <<'E'\n# usage: run.sh <prefix dir>\ncd /testbed/$1\nCP=$(find ~/.m2 -name '*.jar' | grep -E '/(junit|hamcrest[^/]*|truth|checker[^/]*|error_prone_annotations|j2objc-annotations|jsr305|animal-sniffer-annotations|failureaccess|mockito-core|easymock)/' | tr '\\n' ':')\nO=/tmp/out$(echo $1 | tr / _); rm -rf $O; mkdir -p $O\nT=guava-tests/test/com/google/common/util/concurrent\njavac -nowarn -proc:none -d $O -cp \"$CP\" -sourcepath guava/src:guava-testlib/src $T/UninterruptiblesTest.java $T/InterruptionUtil.java 2>&1 | grep -v '^Note\\|warning' | tail -40\njava -cp \"$O:$CP\" junit.textui.TestRunner com.google.common.util.concurrent.UninterruptiblesTest 2>&1 | tail -30\nE\nbash /tmp/run.sh . ; bash /tmp/run.sh android",
 "timeout_s": 400
}
~~~

**Result 13**

~~~
exit code 0, 18.8s
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                 ^
guava/src/com/google/common/collect/TopKSelector.java:111: error: unmappable character (0xA5) for encoding US-ASCII
   * bufferSize ??? k, then we can ignore any elements greater than this value.
                  ^
guava/src/com/google/common/collect/TopKSelector.java:197: error: unmappable character (0xE2) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                   ^
guava/src/com/google/common/collect/TopKSelector.java:197: error: unmappable character (0x89) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                    ^
guava/src/com/google/common/collect/TopKSelector.java:197: error: unmappable character (0xA4) for encoding US-ASCII
   * pivotNewIndex, so that everything in [left, pivotNewIndex] is ??? pivotValue and everything in
                                                                     ^
import sun.misc.Unsafe;
               ^
guava/src/com/google/common/collect/ContiguousSet.java:228: error: unmappable character (0xE2) for encoding US-ASCII
   * [1..???)}.
         ^
guava/src/com/google/common/collect/ContiguousSet.java:228: error: unmappable character (0x88) for encoding US-ASCII
   * [1..???)}.
          ^
guava/src/com/google/common/collect/ContiguousSet.java:228: error: unmappable character (0x9E) for encoding US-ASCII
   * [1..???)}.
           ^
      static final Unsafe theUnsafe = getUnsafe();
                   ^
      private static sun.misc.Unsafe getUnsafe() {
                             ^
          return sun.misc.Unsafe.getUnsafe();
                         ^
              new java.security.PrivilegedExceptionAction<sun.misc.Unsafe>() {
                                                                  ^
                public sun.misc.Unsafe run() throws Exception {
                               ^
                  Class<sun.misc.Unsafe> k = sun.misc.Unsafe.class;
                                ^
                  Class<sun.misc.Unsafe> k = sun.misc.Unsafe.class;
                                                     ^
87 errors
Class not found "com.google.common.util.concurrent.UninterruptiblesTest"
    /** Works for inputs ??? FLOOR_SQRT_MAX_LONG. */
                          ^
guava/src/com/google/common/math/LongMath.java:1068: error: unmappable character (0xA4) for encoding US-ASCII
    /** Works for inputs ??? FLOOR_SQRT_MAX_LONG. */
                           ^
import sun.misc.Unsafe;
               ^
guava/src/com/google/common/collect/CompactLinkedHashSet.java:104: error: unmappable character (0xE2) for encoding US-ASCII
   * first node in insertion order; all values at indices ??? {@link #size()} are UNSET.
                                                          ^
guava/src/com/google/common/collect/CompactLinkedHashSet.java:104: error: unmappable character (0x89) for encoding US-ASCII
   * first node in insertion order; all values at indices ??? {@link #size()} are UNSET.
                                                           ^
guava/src/com/google/common/collect/CompactLinkedHashSet.java:104: error: unmappable character (0xA5) for encoding US-ASCII
   * first node in insertion order; all values at indices ??? {@link #size()} are UNSET.
                                                            ^
guava/src/com/google/common/collect/CompactLinkedHashSet.java:110: error: unmappable character (0xE2) for encoding US-ASCII
   * node in insertion order; all values at indices ??? {@link #size()} are UNSET.
                                                    ^
guava/src/com/google/common/collect/CompactLinkedHashSet.java:110: error: unmappable character (0x89) for encoding US-ASCII
   * node in insertion order; all values at indices ??? {@link #size()} are UNSET.
                                                     ^
guava/src/com/google/common/collect/CompactLinkedHashSet.java:110: error: unmappable character (0xA5) for encoding US-ASCII
   * node in insertion order; all values at indices ??? {@link #size()} are UNSET.
                                                      ^
      static final Unsafe theUnsafe = getUnsafe();
                   ^
      private static sun.misc.Unsafe getUnsafe() {
                             ^
          return sun.misc.Unsafe.getUnsafe();
                         ^
              new java.security.PrivilegedExceptionAction<sun.misc.Unsafe>() {
                                                                  ^
                public sun.misc.Unsafe run() throws Exception {
                               ^
                  Class<sun.misc.Unsafe> k = sun.misc.Unsafe.class;
                                ^
                  Class<sun.misc.Unsafe> k = sun.misc.Unsafe.class;
                                                     ^
82 errors
Class not found "com.google.common.util.concurrent.UninterruptiblesTest"

~~~

**Assistant**

~~~
Encoding noise; fixing the runner and re-running before touching the source.
~~~

#### 14. bash

~~~
{
 "command": "sed -i 's/javac -nowarn/javac -encoding UTF-8 -XDignore.symbol.file -nowarn/; s/| tail -40/| grep -A3 \"error\" | head -40/' /tmp/run.sh; bash /tmp/run.sh . ; bash /tmp/run.sh android",
 "timeout_s": 400
}
~~~

**Result 14**

~~~
exit code 0, 18.8s
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:20: error: cannot find symbol
import static com.google.common.util.concurrent.Uninterruptibles.awaitTerminationUninterruptibly;
^
  symbol:   static awaitTerminationUninterruptibly
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:210: error: cannot find symbol
    awaitTerminationUninterruptibly(executor);
    ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:219: error: cannot find symbol
    awaitTerminationUninterruptibly(executor);
    ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:227: error: cannot find symbol
    awaitTerminationUninterruptibly(executor);
    ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:235: error: cannot find symbol
    assertFalse(awaitTerminationUninterruptibly(executor, 500, MILLISECONDS));
                ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:244: error: cannot find symbol
    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));
               ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:254: error: cannot find symbol
    assertFalse(awaitTerminationUninterruptibly(executor, 1000, MILLISECONDS));
                ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:264: error: cannot find symbol
    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));
               ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
Class not found "com.google.common.util.concurrent.UninterruptiblesTest"
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:20: error: cannot find symbol
import static com.google.common.util.concurrent.Uninterruptibles.awaitTerminationUninterruptibly;
^
  symbol:   static awaitTerminationUninterruptibly
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:209: error: cannot find symbol
    awaitTerminationUninterruptibly(executor);
    ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:218: error: cannot find symbol
    awaitTerminationUninterruptibly(executor);
    ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:226: error: cannot find symbol
    awaitTerminationUninterruptibly(executor);
    ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:234: error: cannot find symbol
    assertFalse(awaitTerminationUninterruptibly(executor, 500, MILLISECONDS));
                ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:243: error: cannot find symbol
    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));
               ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:253: error: cannot find symbol
    assertFalse(awaitTerminationUninterruptibly(executor, 1000, MILLISECONDS));
                ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java:263: error: cannot find symbol
    assertTrue(awaitTerminationUninterruptibly(executor, 1500, MILLISECONDS));
               ^
  symbol:   method awaitTerminationUninterruptibly(ExecutorService,int,TimeUnit)
--
Class not found "com.google.common.util.concurrent.UninterruptiblesTest"

~~~

**Assistant**

~~~
Only the missing methods fail. Implementing now.
~~~

#### 15. edit

~~~
{
 "path": "guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "  // TODO(user): Add support for waitUninterruptibly.\n",
 "new": "  /**\n   * Invokes {@code executor.}{@link ExecutorService#awaitTermination(long, TimeUnit)\n   * awaitTermination(timeout, unit)} uninterruptibly with no timeout. This method does not itself\n   * shut down the executor, so it blocks until some thread has done so and all tasks have completed.\n   *\n   * @since NEXT\n   */\n  @GwtIncompatible // concurrency\n  @Beta\n  public static void awaitTerminationUninterruptibly(ExecutorService executor) {\n    // Long.MAX_VALUE nanoseconds is about 292 years, so the wait does not time out in practice.\n    verify(awaitTerminationUninterruptibly(executor, Long.MAX_VALUE, NANOSECONDS));\n  }\n\n  /**\n   * Invokes {@code executor.}{@link ExecutorService#awaitTermination(long, TimeUnit)\n   * awaitTermination(timeout, unit)} uninterruptibly.\n   *\n   * @return {@code true} if the executor terminated or {@code false} if the timeout elapsed before\n   *     termination\n   * @since NEXT\n   */\n  @GwtIncompatible // concurrency\n  @Beta\n  public static boolean awaitTerminationUninterruptibly(\n      ExecutorService executor, Duration timeout) {\n    return awaitTerminationUninterruptibly(executor, toNanosSaturated(timeout), NANOSECONDS);\n  }\n\n  /**\n   * Invokes {@code executor.}{@link ExecutorService#awaitTermination(long, TimeUnit)\n   * awaitTermination(timeout, unit)} uninterruptibly.\n   *\n   * @return {@code true} if the executor terminated or {@code false} if the timeout elapsed before\n   *     termination\n   * @since NEXT\n   */\n  @GwtIncompatible // concurrency\n  @Beta\n  @SuppressWarnings(\"GoodTime\") // should accept a java.time.Duration\n  public static boolean awaitTerminationUninterruptibly(\n      ExecutorService executor, long timeout, TimeUnit unit) {\n    boolean interrupted = false;\n    try {\n      long remainingNanos = unit.toNanos(timeout);\n      long end = System.nanoTime() + remainingNanos;\n\n      while (true) {\n        try {\n          return executor.awaitTermination(remainingNanos, NANOSECONDS);\n        } catch (InterruptedException e) {\n          interrupted = true;\n          remainingNanos = end - System.nanoTime();\n        }\n      }\n    } finally {\n      if (interrupted) {\n        Thread.currentThread().interrupt();\n      }\n    }\n  }\n\n  // TODO(user): Add support for waitUninterruptibly.\n"
}
~~~

**Result 15**

~~~
Edited guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "import static com.google.common.util.concurrent.Internal.toNanosSaturated;\n",
 "new": "import static com.google.common.base.Verify.verify;\nimport static com.google.common.util.concurrent.Internal.toNanosSaturated;\n"
}
~~~

**Result 16**

~~~
Edited guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "import java.util.concurrent.ExecutionException;\n",
 "new": "import java.util.concurrent.ExecutionException;\nimport java.util.concurrent.ExecutorService;\n"
}
~~~

**Result 17**

~~~
Edited guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "  // TODO(user): Add support for waitUninterruptibly.\n",
 "new": "  /**\n   * Invokes {@code executor.}{@link ExecutorService#awaitTermination(long, TimeUnit)\n   * awaitTermination(timeout, unit)} uninterruptibly with no timeout. This method does not itself\n   * shut down the executor, so it blocks until some thread has done so and all tasks have completed.\n   *\n   * @since NEXT\n   */\n  @GwtIncompatible // concurrency\n  @Beta\n  public static void awaitTerminationUninterruptibly(ExecutorService executor) {\n    // Long.MAX_VALUE nanoseconds is about 292 years, so the wait does not time out in practice.\n    verify(awaitTerminationUninterruptibly(executor, Long.MAX_VALUE, NANOSECONDS));\n  }\n\n  /**\n   * Invokes {@code executor.}{@link ExecutorService#awaitTermination(long, TimeUnit)\n   * awaitTermination(timeout, unit)} uninterruptibly.\n   *\n   * @return {@code true} if the executor terminated or {@code false} if the timeout elapsed before\n   *     termination\n   * @since NEXT\n   */\n  @GwtIncompatible // concurrency\n  @Beta\n  @SuppressWarnings(\"GoodTime\") // should accept a java.time.Duration\n  public static boolean awaitTerminationUninterruptibly(\n      ExecutorService executor, long timeout, TimeUnit unit) {\n    boolean interrupted = false;\n    try {\n      long remainingNanos = unit.toNanos(timeout);\n      long end = System.nanoTime() + remainingNanos;\n\n      while (true) {\n        try {\n          return executor.awaitTermination(remainingNanos, NANOSECONDS);\n        } catch (InterruptedException e) {\n          interrupted = true;\n          remainingNanos = end - System.nanoTime();\n        }\n      }\n    } finally {\n      if (interrupted) {\n        Thread.currentThread().interrupt();\n      }\n    }\n  }\n\n  // TODO(user): Add support for waitUninterruptibly.\n"
}
~~~

**Result 18**

~~~
Edited android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "import static java.util.concurrent.TimeUnit.NANOSECONDS;\n\n",
 "new": "import static com.google.common.base.Verify.verify;\nimport static java.util.concurrent.TimeUnit.NANOSECONDS;\n\nimport com.google.common.annotations.Beta;\n"
}
~~~

**Result 19**

~~~
Edited android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "import java.util.concurrent.ExecutionException;\n",
 "new": "import java.util.concurrent.ExecutionException;\nimport java.util.concurrent.ExecutorService;\n"
}
~~~

**Result 20**

~~~
Edited android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; git ls-files | grep -i uninterruptibles; bash /tmp/run.sh . ; bash /tmp/run.sh android; mvn -o -q -pl guava-tests -am -DfailIfNoTests=false -Dtest=UninterruptiblesTest test 2>&1 | tail -30; awk 'length>100' {.,android}/guava/src/com/google/common/util/concurrent/Uninterruptibles.java; git diff --stat -- guava guava-tests android",
 "timeout_s": 1500
}
~~~

**Result 21**

~~~
exit code 0, 75.9s
android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java
guava-gwt/src-super/com/google/common/util/concurrent/super/com/google/common/util/concurrent/Uninterruptibles.java
guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
guava/src/com/google/common/util/concurrent/Uninterruptibles.java
Exception in thread "main" java.lang.UnsupportedClassVersionError: com/google/common/util/concurrent/UninterruptiblesTest has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:756)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
	at java.net.URLClassLoader.defineClass(URLClassLoader.java:473)
	at java.net.URLClassLoader.access$100(URLClassLoader.java:74)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:369)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:363)
	at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:362)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:418)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:352)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:351)
	at java.lang.Class.forName0(Native Method)
	at java.lang.Class.forName(Class.java:264)
	at junit.runner.BaseTestRunner.loadSuiteClass(BaseTestRunner.java:213)
	at junit.runner.BaseTestRunner.getTest(BaseTestRunner.java:102)
	at junit.textui.TestRunner.start(TestRunner.java:182)
	at junit.textui.TestRunner.main(TestRunner.java:137)
Exception in thread "main" java.lang.UnsupportedClassVersionError: com/google/common/util/concurrent/UninterruptiblesTest has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0
	at java.lang.ClassLoader.defineClass1(Native Method)
	at java.lang.ClassLoader.defineClass(ClassLoader.java:756)
	at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
	at java.net.URLClassLoader.defineClass(URLClassLoader.java:473)
	at java.net.URLClassLoader.access$100(URLClassLoader.java:74)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:369)
	at java.net.URLClassLoader$1.run(URLClassLoader.java:363)
	at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:362)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:418)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:352)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:351)
	at java.lang.Class.forName0(Native Method)
	at java.lang.Class.forName(Class.java:264)
	at junit.runner.BaseTestRunner.loadSuiteClass(BaseTestRunner.java:213)
	at junit.runner.BaseTestRunner.getTest(BaseTestRunner.java:102)
	at junit.textui.TestRunner.start(TestRunner.java:182)
	at junit.textui.TestRunner.main(TestRunner.java:137)
-------------------------------------------------------
 T E S T S
-------------------------------------------------------
There are no tests to run.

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
Running com.google.common.util.concurrent.UninterruptiblesTest
Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 14.25 sec

Results :

Tests run: 55, Failures: 0, Errors: 0, Skipped: 0

   * shut down the executor, so it blocks until some thread has done so and all tasks have completed.
   * shut down the executor, so it blocks until some thread has done so and all tasks have completed.
 .../util/concurrent/UninterruptiblesTest.java      |  92 +++++++++++++++++
 .../common/util/concurrent/Uninterruptibles.java   |  50 +++++++++
 .../util/concurrent/UninterruptiblesTest.java      | 112 +++++++++++++++++++++
 .../common/util/concurrent/Uninterruptibles.java   |  64 ++++++++++++
 4 files changed, 318 insertions(+)

~~~

**Assistant**

~~~
The main tree passes under Maven. Two Javadoc lines exceed 100 columns, so I'll rewrap them; the Android run needs a Java 8 target.
~~~

#### 22. edit

~~~
{
 "path": "guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "   * shut down the executor, so it blocks until some thread has done so and all tasks have completed.",
 "new": "   * shut down the executor, so it blocks until some thread has done so and all tasks have\n   * completed."
}
~~~

**Result 22**

~~~
Edited guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java",
 "old": "   * shut down the executor, so it blocks until some thread has done so and all tasks have completed.",
 "new": "   * shut down the executor, so it blocks until some thread has done so and all tasks have\n   * completed."
}
~~~

**Result 23**

~~~
Edited android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java (1 replacement(s)).
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; sed -i 's/javac -encoding/javac -source 8 -target 8 -encoding/' /tmp/run.sh; J=$(java -XshowSettings:properties -version 2>&1 | sed -n 's/.*java.home = //p'); ls $J/lib/rt.jar; sed -i \"s#-XDignore#-bootclasspath $J/lib/rt.jar -XDignore#\" /tmp/run.sh; bash /tmp/run.sh . | tail -8; bash /tmp/run.sh android | tail -30; git status --short guava guava-tests guava-testlib android | head",
 "timeout_s": 600
}
~~~

**Result 24**

~~~
exit code 0, 53.7s
/usr/lib/jvm/java-1.8.0-amazon-corretto.x86_64/jre/lib/rt.jar
.........................................
..............
Time: 14.172

OK (55 tests)

.........................................
............
Time: 12.59

OK (53 tests)

 M android/guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
 M android/guava/src/com/google/common/util/concurrent/Uninterruptibles.java
 M guava-tests/test/com/google/common/util/concurrent/UninterruptiblesTest.java
 M guava/src/com/google/common/util/concurrent/Uninterruptibles.java

~~~

**Assistant**

~~~
I've added `awaitTerminationUninterruptibly` to `Uninterruptibles`, in both the main and Android versions of Guava. All of `UninterruptiblesTest` passes in both: 55 tests for main (also run through Maven) and 53 for Android, which I compiled and ran directly with `javac` and JUnit. I didn't run the rest of Guava's test suite.

**New methods**
- **`boolean awaitTerminationUninterruptibly(ExecutorService, long, TimeUnit)`**: returns `true` if the executor terminated and `false` if the timeout ran out first. If the thread is interrupted, it keeps waiting for the time that's left, then restores the interrupt before returning.
- **`void awaitTerminationUninterruptibly(ExecutorService)`**: waits with no practical limit (about 292 years). If an executor wrongly reports a timeout, it throws an exception instead of returning as if it had terminated.
- **`boolean awaitTerminationUninterruptibly(ExecutorService, Duration)`**: not in the issue, but the other timed methods in this class have a `Duration` version. It is main only, because the Android version has no `java.time`.

None of these shut the executor down, so the version without a timeout blocks until something else does; its Javadoc says so. All three are marked `@Beta` and `@since NEXT`.

**Tests:** I added cases to both copies of `UninterruptiblesTest`. They cover finishing before and after the timeout, single and repeated interrupts, an executor that has already terminated, and zero, negative and very large timeouts. The existing null check picks up the new methods automatically.
~~~

Session completed.
