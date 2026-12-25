# apache__rocketmq-516

Local evaluation result: resolved.

Submitted patch SHA-256: `d4f927dd9908aaa37a61e80f5ef9d44588ca9dd1dc77d8d329a4e9d3110bdb7f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; ls common/src/main/java/org/apache/rocketmq/common/stats; cat common/src/main/java/org/apache/rocketmq/common/stats/{StatsItemSet,MomentStatsItemSet,StatsItem,MomentStatsItem}.java | grep -v '^ \*'; find . -path '*test*' -name '*Stats*'
~~~

**Result 1**

~~~
exit code 0, 0.4s
42ddf3df [RIP-10] Add test cases for ConsumerConnection (#834)
83c788e6 [RIP-9] Modify English document for Example_Orderly.md (#902)
2e04ca76 [RIP-10]fix-bug: ScheduleMessageServiceTest (#869)
 M pom.xml
MomentStatsItem.java
MomentStatsItemSet.java
StatsItem.java
StatsItemSet.java
StatsSnapshot.java
/*

package org.apache.rocketmq.common.stats;

import java.util.Iterator;
import java.util.Map.Entry;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.logging.InternalLogger;

public class StatsItemSet {
    private final ConcurrentMap<String/* key */, StatsItem> statsItemTable =
        new ConcurrentHashMap<String, StatsItem>(128);

    private final String statsName;
    private final ScheduledExecutorService scheduledExecutorService;
    private final InternalLogger log;

    public StatsItemSet(String statsName, ScheduledExecutorService scheduledExecutorService, InternalLogger log) {
        this.statsName = statsName;
        this.scheduledExecutorService = scheduledExecutorService;
        this.log = log;
        this.init();
    }

    public void init() {

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    samplingInSeconds();
                } catch (Throwable ignored) {
                }
            }
        }, 0, 10, TimeUnit.SECONDS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    samplingInMinutes();
                } catch (Throwable ignored) {
                }
            }
        }, 0, 10, TimeUnit.MINUTES);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    samplingInHour();
                } catch (Throwable ignored) {
                }
            }
        }, 0, 1, TimeUnit.HOURS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtMinutes();
                } catch (Throwable ignored) {
                }
            }
        }, Math.abs(UtilAll.computNextMinutesTimeMillis() - System.currentTimeMillis()), 1000 * 60, TimeUnit.MILLISECONDS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtHour();
                } catch (Throwable ignored) {
                }
            }
        }, Math.abs(UtilAll.computNextHourTimeMillis() - System.currentTimeMillis()), 1000 * 60 * 60, TimeUnit.MILLISECONDS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtDay();
                } catch (Throwable ignored) {
                }
            }
        }, Math.abs(UtilAll.computNextMorningTimeMillis() - System.currentTimeMillis()), 1000 * 60 * 60 * 24, TimeUnit.MILLISECONDS);
    }

    private void samplingInSeconds() {
        Iterator<Entry<String, StatsItem>> it = this.statsItemTable.entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, StatsItem> next = it.next();
            next.getValue().samplingInSeconds();
        }
    }

    private void samplingInMinutes() {
        Iterator<Entry<String, StatsItem>> it = this.statsItemTable.entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, StatsItem> next = it.next();
            next.getValue().samplingInMinutes();
        }
    }

    private void samplingInHour() {
        Iterator<Entry<String, StatsItem>> it = this.statsItemTable.entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, StatsItem> next = it.next();
            next.getValue().samplingInHour();
        }
    }

    private void printAtMinutes() {
        Iterator<Entry<String, StatsItem>> it = this.statsItemTable.entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, StatsItem> next = it.next();
            next.getValue().printAtMinutes();
        }
    }

    private void printAtHour() {
        Iterator<Entry<String, StatsItem>> it = this.statsItemTable.entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, StatsItem> next = it.next();
            next.getValue().printAtHour();
        }
    }

    private void printAtDay() {
        Iterator<Entry<String, StatsItem>> it = this.statsItemTable.entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, StatsItem> next = it.next();
            next.getValue().printAtDay();
        }
    }

    public void addValue(final String statsKey, final int incValue, final int incTimes) {
        StatsItem statsItem = this.getAndCreateStatsItem(statsKey);
        statsItem.getValue().addAndGet(incValue);
        statsItem.getTimes().addAndGet(incTimes);
    }

    public StatsItem getAndCreateStatsItem(final String statsKey) {
        StatsItem statsItem = this.statsItemTable.get(statsKey);
        if (null == statsItem) {
            statsItem = new StatsItem(this.statsName, statsKey, this.scheduledExecutorService, this.log);
            StatsItem prev = this.statsItemTable.put(statsKey, statsItem);

            if (null == prev) {

                // statsItem.init();
            }
        }

        return statsItem;
    }

    public StatsSnapshot getStatsDataInMinute(final String statsKey) {
        StatsItem statsItem = this.statsItemTable.get(statsKey);
        if (null != statsItem) {
            return statsItem.getStatsDataInMinute(
...[3128 characters omitted]...
able.put(statsKey, statsItem);

            if (null == prev) {

                // statsItem.init();
            }
        }

        return statsItem;
    }
}
/*

package org.apache.rocketmq.common.stats;

import java.util.LinkedList;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.logging.InternalLogger;

public class StatsItem {

    private final AtomicLong value = new AtomicLong(0);

    private final AtomicLong times = new AtomicLong(0);

    private final LinkedList<CallSnapshot> csListMinute = new LinkedList<CallSnapshot>();

    private final LinkedList<CallSnapshot> csListHour = new LinkedList<CallSnapshot>();

    private final LinkedList<CallSnapshot> csListDay = new LinkedList<CallSnapshot>();

    private final String statsName;
    private final String statsKey;
    private final ScheduledExecutorService scheduledExecutorService;
    private final InternalLogger log;

    public StatsItem(String statsName, String statsKey, ScheduledExecutorService scheduledExecutorService,
        InternalLogger log) {
        this.statsName = statsName;
        this.statsKey = statsKey;
        this.scheduledExecutorService = scheduledExecutorService;
        this.log = log;
    }

    private static StatsSnapshot computeStatsData(final LinkedList<CallSnapshot> csList) {
        StatsSnapshot statsSnapshot = new StatsSnapshot();
        synchronized (csList) {
            double tps = 0;
            double avgpt = 0;
            long sum = 0;
            if (!csList.isEmpty()) {
                CallSnapshot first = csList.getFirst();
                CallSnapshot last = csList.getLast();
                sum = last.getValue() - first.getValue();
                tps = (sum * 1000.0d) / (last.getTimestamp() - first.getTimestamp());

                long timesDiff = last.getTimes() - first.getTimes();
                if (timesDiff > 0) {
                    avgpt = (sum * 1.0d) / timesDiff;
                }
            }

            statsSnapshot.setSum(sum);
            statsSnapshot.setTps(tps);
            statsSnapshot.setAvgpt(avgpt);
        }

        return statsSnapshot;
    }

    public StatsSnapshot getStatsDataInMinute() {
        return computeStatsData(this.csListMinute);
    }

    public StatsSnapshot getStatsDataInHour() {
        return computeStatsData(this.csListHour);
    }

    public StatsSnapshot getStatsDataInDay() {
        return computeStatsData(this.csListDay);
    }

    public void init() {

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    samplingInSeconds();
                } catch (Throwable ignored) {
                }
            }
        }, 0, 10, TimeUnit.SECONDS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    samplingInMinutes();
                } catch (Throwable ignored) {
                }
            }
        }, 0, 10, TimeUnit.MINUTES);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    samplingInHour();
                } catch (Throwable ignored) {
                }
            }
        }, 0, 1, TimeUnit.HOURS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtMinutes();
                } catch (Throwable ignored) {
                }
            }
        }, Math.abs(UtilAll.computNextMinutesTimeMillis() - System.currentTimeMillis()), 1000 * 60, TimeUnit.MILLISECONDS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtHour();
                } catch (Throwable ignored) {
                }
            }
        }, Math.abs(UtilAll.computNextHourTimeMillis() - System.currentTimeMillis()), 1000 * 60 * 60, TimeUnit.MILLISECONDS);

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtDay();
                } catch (Throwable ignored) {
                }
            }
        }, Math.abs(UtilAll.computNextMorningTimeMillis() - System.currentTimeMillis()) - 2000, 1000 * 60 * 60 * 24, TimeUnit.MILLISECONDS);
    }

    public void samplingInSeconds() {
        synchronized (this.csListMinute) {
            this.csListMinute.add(new CallSnapshot(System.currentTimeMillis(), this.times.get(), this.value
                .get()));
            if (this.csListMinute.size() > 7) {
                this.csListMinute.removeFirst();
            }
        }
    }

    public void samplingInMinutes() {
        synchronized (this.csListHour) {
            this.csListHour.add(new CallSnapshot(System.currentTimeMillis(), this.times.get(), this.value
                .get()));
            if (this.csListHour.size() > 7) {
                this.csListHour.removeFirst();
            }
        }
    }

    public void samplingInHour() {
        synchronized (this.csListDay) {
            this.csListDay.add(new CallSnapshot(System.currentTimeMillis(), this.times.get(), this.value
                .get()));
            if (this.csListDay.size() > 25) {
                this.csListDay.removeFirst();
            }
        }
    }

    public void printAtMinutes() {
        StatsSnapshot ss = computeStatsData(this.csListMinute);
        log.info(String.format("[%s] [%s] Stats In One Minute, SUM: %d TPS: %.2f AVGPT: %.2f",
            this.statsName,
            this.statsKey,
            ss.getSum(),
            ss.getTps(),
            ss.getAvgpt()));
    }

    public void printAtHour() {
        StatsSnapshot ss = computeStatsData(this.csListHour);
        log.info(String.format("[%s] [%s] Stats In One Hour, SUM: %d TPS: %.2f AVGPT: %.2f",
            this.statsName,
            this.statsKey,
            ss.getSum(),
            ss.getTps(),
            ss.getAvgpt()));
    }

    public void printAtDay() {
        StatsSnapshot ss = computeStatsData(this.csListDay);
        log.info(String.format("[%s] [%s] Stats In One Day, SUM: %d TPS: %.2f AVGPT: %.2f",
            this.statsName,
            this.statsKey,
            ss.getSum(),
            ss.getTps(),
            ss.getAvgpt()));
    }

    public AtomicLong getValue() {
        return value;
    }

    public String getStatsKey() {
        return statsKey;
    }

    public String getStatsName() {
        return statsName;
    }

    public AtomicLong getTimes() {
        return times;
    }
}

class CallSnapshot {
    private final long timestamp;
    private final long times;

    private final long value;

    public CallSnapshot(long timestamp, long times, long value) {
        super();
        this.timestamp = timestamp;
        this.times = times;
        this.value = value;
    }

    public long getTimestamp() {
        return timestamp;
    }

    public long getTimes() {
        return times;
    }

    public long getValue() {
        return value;
    }
}
/*

package org.apache.rocketmq.common.stats;

import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.logging.InternalLogger;

public class MomentStatsItem {

    private final AtomicLong value = new AtomicLong(0);

    private final String statsName;
    private final String statsKey;
    private final ScheduledExecutorService scheduledExecutorService;
    private final InternalLogger log;

    public MomentStatsItem(String statsName, String statsKey,
        ScheduledExecutorService scheduledExecutorService, InternalLogger log) {
        this.statsName = statsName;
        this.statsKey = statsKey;
        this.scheduledExecutorService = scheduledExecutorService;
        this.log = log;
    }

    public void init() {
        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtMinutes();

                    MomentStatsItem.this.value.set(0);
                } catch (Throwable e) {
                }
            }
        }, Math.abs(UtilAll.computNextMinutesTimeMillis() - System.currentTimeMillis()), 1000 * 60 * 5, TimeUnit.MILLISECONDS);
    }

    public void printAtMinutes() {
        log.info(String.format("[%s] [%s] Stats Every 5 Minutes, Value: %d",
            this.statsName,
            this.statsKey,
            this.value.get()));
    }

    public AtomicLong getValue() {
        return value;
    }

    public String getStatsKey() {
        return statsKey;
    }

    public String getStatsName() {
        return statsName;
    }
}
./tools/src/test/java/org/apache/rocketmq/tools/command/broker/BrokerConsumeStatsSubCommadTest.java
./common/src/test/java/org/apache/rocketmq/common/protocol/body/ConsumeStatsListTest.java
./common/src/test/java/org/apache/rocketmq/common/admin/TopicStatsTableTest.java
./common/target/test-classes/org/apache/rocketmq/common/protocol/body/ConsumeStatsListTest.class
./common/target/test-classes/org/apache/rocketmq/common/admin/TopicStatsTableTest.class
./store/src/test/java/org/apache/rocketmq/store/StoreStatsServiceTest.java
./store/target/test-classes/org/apache/rocketmq/store/StoreStatsServiceTest.class
./store/target/test-classes/org/apache/rocketmq/store/StoreStatsServiceTest$2.class
./store/target/test-classes/org/apache/rocketmq/store/StoreStatsServiceTest$1.class

~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "StatsItemSet|StatsItem\b" --include=*.java . | grep -v "^./common/src/main/java/org/apache/rocketmq/common/stats/" | grep -v import; grep -rnE "= *[A-Za-z.]*(Table|Map|map)\.put\(" --include=*.java . | head -60; cat store/src/test/java/org/apache/rocketmq/store/stats/BrokerStatsManagerTest.java 2>/dev/null
~~~

**Result 2**

~~~
exit code 1, 0.4s
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:24:    private BrokerStatsItem statsMinute;
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:26:    private BrokerStatsItem statsHour;
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:28:    private BrokerStatsItem statsDay;
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:30:    public BrokerStatsItem getStatsMinute() {
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:34:    public void setStatsMinute(BrokerStatsItem statsMinute) {
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:38:    public BrokerStatsItem getStatsHour() {
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:42:    public void setStatsHour(BrokerStatsItem statsHour) {
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:46:    public BrokerStatsItem getStatsDay() {
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsData.java:50:    public void setStatsDay(BrokerStatsItem statsDay) {
./common/src/main/java/org/apache/rocketmq/common/protocol/body/BrokerStatsItem.java:20:public class BrokerStatsItem {
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1064:        StatsItem statsItem = messageStore.getBrokerStatsManager().getStatsItem(requestHeader.getStatsName(), requestHeader.getStatsKey());
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1074:            BrokerStatsItem it = new BrokerStatsItem();
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1083:            BrokerStatsItem it = new BrokerStatsItem();
./broker/src/main/java/org/apache/rocketmq/broker/processor/AdminBrokerProcessor.java:1092:            BrokerStatsItem it = new BrokerStatsItem();
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:615:            final Iterator<Map.Entry<String, MomentStatsItem>> it = this.brokerStatsManager.getMomentStatsItemSetFallSize().getStatsItemTable().entrySet().iterator();
./broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java:617:                final Map.Entry<String, MomentStatsItem> next = it.next();
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:69:    private final HashMap<String, StatsItemSet> statsTable = new HashMap<String, StatsItemSet>();
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:71:    private final MomentStatsItemSet momentStatsItemSetFallSize = new MomentStatsItemSet(GROUP_GET_FALL_SIZE, scheduledExecutorService, log);
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:72:    private final MomentStatsItemSet momentStatsItemSetFallTime = new MomentStatsItemSet(GROUP_GET_FALL_TIME, scheduledExecutorService, log);
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:77:        this.statsTable.put(TOPIC_PUT_NUMS, new StatsItemSet(TOPIC_PUT_NUMS, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:78:        this.statsTable.put(TOPIC_PUT_SIZE, new StatsItemSet(TOPIC_PUT_SIZE, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:79:        this.statsTable.put(GROUP_GET_NUMS, new StatsItemSet(GROUP_GET_NUMS, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:80:        this.statsTable.put(GROUP_GET_SIZE, new StatsItemSet(GROUP_GET_SIZE, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:81:        this.statsTable.put(GROUP_GET_LATENCY, new StatsItemSet(GROUP_GET_LATENCY, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:82:        this.statsTable.put(SNDBCK_PUT_NUMS, new StatsItemSet(SNDBCK_PUT_NUMS, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:83:        this.statsTable.put(BROKER_PUT_NUMS, new StatsItemSet(BROKER_PUT_NUMS, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:84:        this.statsTable.put(BROKER_GET_NUMS, new StatsItemSet(BROKER_GET_NUMS, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:85:        this.statsTable.put(GROUP_GET_FROM_DISK_NUMS, new StatsItemSet(GROUP_GET_FROM_DISK_NUMS, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:86:        this.statsTable.put(GROUP_GET_FROM_DISK_SIZE, new StatsItemSet(GROUP_GET_FROM_DISK_SIZE, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:87:        this.statsTable.put(BROKER_GET_FROM_DISK_NUMS, new StatsItemSet(BROKER_GET_FROM_DISK_NUMS, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:88:        this.statsTable.put(BROKER_GET_FROM_DISK_SIZE, new StatsItemSet(BROKER_GET_FROM_DISK_SIZE, this.scheduledExecutorService, log));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:90:        this.statsTable.put(COMMERCIAL_SEND_TIMES, new StatsItemSet(COMMERCIAL_SEND_TIMES, this.commercialExecutor, COMMERCIAL_LOG));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:91:        this.statsTable.put(COMMERCIAL_RCV_TIMES, new StatsItemSet(COMMERCIAL_RCV_TIMES, this.commercialExecutor, COMMERCIAL_LOG));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:92:        this.statsTable.put(COMMERCIAL_SEND_SIZE, new StatsItemSet(COMMERCIAL_SEND_SIZE, this.commercialExecutor, COMMERCIAL_LOG));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:93:        this.statsTable.put(COMMERCIAL_RCV_SIZE, new StatsItemSet(COMMERCIAL_RCV_SIZE, this.commercialExecutor, COMMERCIAL_LOG));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:94:        this.statsTable.put(COMMERCIAL_RCV_EPOLLS, new StatsItemSet(COMMERCIAL_RCV_EPOLLS, this.commercialExecutor, COMMERCIAL_LOG));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:95:        this.statsTable.put(COMMERCIAL_SNDBCK_TIMES, new StatsItemSet(COMMERCIAL_SNDBCK_TIMES, this.commercialExecutor, COMMERCIAL_LOG));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:96:        this.statsTable.put(COMMERCIAL_PERM_FAILURES, new StatsItemSet(COMMERCIAL_PERM_FAILURES, this.commercialExecutor, COMMERCIAL_LOG));
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:99:    public MomentStatsItemSet getMomentStatsItemSetFallSize() {
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:100:        return momentStatsItemSetFallSize;
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:103:    public MomentStatsItemSet getMomentStatsItemSetFallTime() {
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:104:        return momentStatsItemSetFallTime;
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:115:    public StatsItem getStatsItem(final String statsName, final String statsKey) {
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:117:            return this.statsTable.get(statsName).getStatsItem(statsKey);
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:160:        this.statsTable.get(BROKER_PUT_NUMS).getAndCreateStatsItem(this.clusterName).getValue().incrementAndGet();
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:164:        this.statsTable.get(BROKER_PUT_NUMS).getAndCreateStatsItem(this.clusterName).getValue().addAndGet(incValue);
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:168:        this.statsTable.get(BROKER_GET_NUMS).getAndCreateStatsItem(this.clusterName).getValue().addAndGet(incValue);
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:184:        this.momentStatsItemSetFallTime.getAndCreateStatsItem(statsKey).getValue().set(fallBehind);
./store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java:190:        this.momentStatsItemSetFallSize.getAndCreateStatsItem(statsKey).getValue().set(fallBehind);
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:37:    private final StatsItemSet topicAndGroupConsumeOKTPS;
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:38:    private final StatsItemSet topicAndGroupConsumeRT;
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:39:    private final StatsItemSet topicAndGroupConsumeFailedTPS;
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:40:    private final StatsItemSet topicAndGroupPullTPS;
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:41:    private final StatsItemSet topicAndGroupPullRT;
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:45:            new StatsItemSet(TOPIC_AND_GROUP_CONSUME_OK_TPS, scheduledExecutorService, log);
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:48:            new StatsItemSet(TOPIC_AND_GROUP_CONSUME_RT, scheduledExecutorService, log);
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:51:            new StatsItemSet(TOPIC_AND_GROUP_CONSUME_FAILED_TPS, scheduledExecutorService, log);
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:53:        this.topicAndGroupPullTPS = new StatsItemSet(TOPIC_AND_GROUP_PULL_TPS, scheduledExecutorService, log);
./client/src/main/java/org/apache/rocketmq/client/stat/ConsumerStatsManager.java:55:        this.topicAndGroupPullRT = new StatsItemSet(TOPIC_AND_GROUP_PULL_RT, scheduledExecutorService, log);
./namesrv/src/main/java/org/apache/rocketmq/namesrv/routeinfo/RouteInfoManager.java:148:                BrokerLiveInfo prevBrokerLiveInfo = this.brokerLiveTable.put(brokerAddr,
./namesrv/src/main/java/org/apache/rocketmq/namesrv/kvconfig/KVConfigManager.java:72:                final String prev = kvTable.put(key, value);
./common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java:82:            MomentStatsItem prev = this.statsItemTable.put(statsKey, statsItem);
./common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java:165:            StatsItem prev = this.statsItemTable.put(statsKey, statsItem);
./broker/src/main/java/org/apache/rocketmq/broker/offset/ConsumerOffsetManager.java:135:            Long storeOffset = map.put(queueId, offset);
./broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java:100:        SubscriptionGroupConfig old = this.subscriptionGroupTable.put(config.getGroupName(), config);
./broker/src/main/java/org/apache/rocketmq/broker/topic/TopicConfigManager.java:317:        TopicConfig old = this.topicConfigTable.put(topicConfig.getTopicName(), topicConfig);
./broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerGroupInfo.java:125:            ClientChannelInfo prev = this.channelInfoTable.put(infoNew.getChannel(), infoNew);
./client/src/main/java/org/apache/rocketmq/client/impl/consumer/ProcessQueue.java:133:                    MessageExt old = msgTreeMap.put(msg.getQueueOffset(), msg);
./client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java:385:            TopicPublishInfo prev = this.topicPublishInfoTable.put(topic, info);

~~~

#### 3. bash

~~~
cd /testbed; sed -n 25,100p common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java; sed -n 105,260p store/src/main/java/org/apache/rocketmq/store/stats/BrokerStatsManager.java; cat store/src/test/java/org/apache/rocketmq/store/StoreStatsServiceTest.java; grep -n -A12 "getSinglePutMessageTopic.*(" store/src/main/java/org/apache/rocketmq/store/StoreStatsService.java; git log --oneline -- store/src/test/java/org/apache/rocketmq/store/StoreStatsServiceTest.java; git log --oneline -- common/src/main/java/org/apache/rocketmq/common/stats
~~~

**Result 3**

~~~
exit code 0, 0.4s
import java.util.concurrent.TimeUnit;
import org.apache.rocketmq.common.UtilAll;
import org.apache.rocketmq.logging.InternalLogger;

public class MomentStatsItemSet {
    private final ConcurrentMap<String/* key */, MomentStatsItem> statsItemTable =
        new ConcurrentHashMap<String, MomentStatsItem>(128);
    private final String statsName;
    private final ScheduledExecutorService scheduledExecutorService;
    private final InternalLogger log;

    public MomentStatsItemSet(String statsName, ScheduledExecutorService scheduledExecutorService, InternalLogger log) {
        this.statsName = statsName;
        this.scheduledExecutorService = scheduledExecutorService;
        this.log = log;
        this.init();
    }

    public ConcurrentMap<String, MomentStatsItem> getStatsItemTable() {
        return statsItemTable;
    }

    public String getStatsName() {
        return statsName;
    }

    public void init() {

        this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                try {
                    printAtMinutes();
                } catch (Throwable ignored) {
                }
            }
        }, Math.abs(UtilAll.computNextMinutesTimeMillis() - System.currentTimeMillis()), 1000 * 60 * 5, TimeUnit.MILLISECONDS);
    }

    private void printAtMinutes() {
        Iterator<Entry<String, MomentStatsItem>> it = this.statsItemTable.entrySet().iterator();
        while (it.hasNext()) {
            Entry<String, MomentStatsItem> next = it.next();
            next.getValue().printAtMinutes();
        }
    }

    public void setValue(final String statsKey, final int value) {
        MomentStatsItem statsItem = this.getAndCreateStatsItem(statsKey);
        statsItem.getValue().set(value);
    }

    public MomentStatsItem getAndCreateStatsItem(final String statsKey) {
        MomentStatsItem statsItem = this.statsItemTable.get(statsKey);
        if (null == statsItem) {
            statsItem =
                new MomentStatsItem(this.statsName, statsKey, this.scheduledExecutorService, this.log);
            MomentStatsItem prev = this.statsItemTable.put(statsKey, statsItem);

            if (null == prev) {

                // statsItem.init();
            }
        }

        return statsItem;
    }
}
    }

    public void start() {
    }

    public void shutdown() {
        this.scheduledExecutorService.shutdown();
        this.commercialExecutor.shutdown();
    }

    public StatsItem getStatsItem(final String statsName, final String statsKey) {
        try {
            return this.statsTable.get(statsName).getStatsItem(statsKey);
        } catch (Exception e) {
        }

        return null;
    }

    public void incTopicPutNums(final String topic) {
        this.statsTable.get(TOPIC_PUT_NUMS).addValue(topic, 1, 1);
    }

    public void incTopicPutNums(final String topic, int num, int times) {
        this.statsTable.get(TOPIC_PUT_NUMS).addValue(topic, num, times);
    }

    public void incTopicPutSize(final String topic, final int size) {
        this.statsTable.get(TOPIC_PUT_SIZE).addValue(topic, size, 1);
    }

    public void incGroupGetNums(final String group, final String topic, final int incValue) {
        final String statsKey = buildStatsKey(topic, group);
        this.statsTable.get(GROUP_GET_NUMS).addValue(statsKey, incValue, 1);
    }

    public String buildStatsKey(String topic, String group) {
        StringBuffer strBuilder = new StringBuffer();
        strBuilder.append(topic);
        strBuilder.append("@");
        strBuilder.append(group);
        return strBuilder.toString();
    }

    public void incGroupGetSize(final String group, final String topic, final int incValue) {
        final String statsKey = buildStatsKey(topic, group);
        this.statsTable.get(GROUP_GET_SIZE).addValue(statsKey, incValue, 1);
    }

    public void incGroupGetLatency(final String group, final String topic, final int queueId, final int incValue) {
        final String statsKey = String.format("%d@%s@%s", queueId, topic, group);
        this.statsTable.get(GROUP_GET_LATENCY).addValue(statsKey, incValue, 1);
    }

    public void incBrokerPutNums() {
        this.statsTable.get(BROKER_PUT_NUMS).getAndCreateStatsItem(this.clusterName).getValue().incrementAndGet();
    }

    public void incBrokerPutNums(final int incValue) {
        this.statsTable.get(BROKER_PUT_NUMS).getAndCreateStatsItem(this.clusterName).getValue().addAndGet(incValue);
    }

    public void incBrokerGetNums(final int incValue) {
        this.statsTable.get(BROKER_GET_NUMS).getAndCreateStatsItem(this.clusterName).getValue().addAndGet(incValue);
    }

    public void incSendBackNums(final String group, final String topic) {
        final String statsKey = buildStatsKey(topic, group);
        this.statsTable.get(SNDBCK_PUT_NUMS).addValue(statsKey, 1, 1);
    }

    public double tpsGroupGetNums(final String group, final String topic) {
        final String statsKey = buildStatsKey(topic, group);
        return this.statsTable.get(GROUP_GET_NUMS).getStatsDataInMinute(statsKey).getTps();
    }

    public void recordDiskFallBehindTime(final String group, final String topic, final int queueId,
        final long fallBehind) {
        final String statsKey = String.format("%d@%s@%s", queueId, topic, group);
        this.momentStatsItemSetFallTime.getAndCreateStatsItem(statsKey).getValue().set(fallBehind);
    }

    public void recordDiskFallBehindSize(final String group, final String topic, final int queueId,
        final long fallBehind) {
        final String statsKey = String.format("%d@%s@%s", queueId, topic, group);
        this.momentStatsItemSetFallSize.getAndCreateStatsItem(statsKey).getValue().set(fallBehind);
    }

    public void incCommercialValue(final String key, final String owner, final String group,
        final String topic, final String type, final int incValue) {
        final String statsKey = buildCommercialStatsKey(owner, topic, group, type);
        this.statsTable.get(key).addValue(statsKey, incValue, 1);
    }

    public String buildCommercialStatsKey(String owner, String topic, String group, String type) {
        StringBuffer strBuilder = new StringBuffer();
        strBuilder.append(owner);
        strBuilder.append("@");
        strBuilder.append(topic);
        strBuilder.append("@");
        strBuilder.append(group);
        strBuilder.append("@");
        strBuilder.append(type);
        return strBuilder.toString();
    }

    public enum StatsType {
        SEND_SUCCESS,
        SEND_FAILURE,
        SEND_BACK,
        SEND_TIMER,
        SEND_TRANSACTION,
        RCV_SUCCESS,
        RCV_EPOLLS,
        PERM_FAILURE
    }
}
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
package org.apache.rocketmq.store;

import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.AtomicReference;
import org.junit.Test;

public class StoreStatsServiceTest {

    @Test
    public void getSinglePutMessageTopicSizeTotal() throws Exception {
        final StoreStatsService storeStatsService = new StoreStatsService();
        int num = Runtime.getRuntime().availableProcessors() * 2;
        for (int j = 0; j < 100; j++) {
            final AtomicReference<AtomicLong> reference = new AtomicReference<>(null);
            final CountDownLatch latch = new CountDownLatch(num);
            final CyclicBarrier barrier = new CyclicBarrier(num);
            for (int i = 0; i < num; i++) {
                new Thread(new Runnable() {
                    @Override
                    public void run() {
                        try {
                            barrier.await();
                            AtomicLong atomicLong = storeStatsService.getSinglePutMessageTopicSizeTotal("test");
                            if (reference.compareAndSet(null, atomicLong)) {
                            } else if (reference.get() != atomicLong) {
                                throw new RuntimeException("Reference should be same!");
                            }
                        } catch (InterruptedException | BrokenBarrierException e) {
                            e.printStackTrace();
                        } finally {
                            latch.countDown();
                        }
                    }
                }).start();
            }
            latch.await();
        }
    }

    @Test
    public void getSinglePutMessageTopicTimesTotal() throws Exception {
        final StoreStatsService storeStatsService = new StoreStatsService();
        int num = Runtime.getRuntime().availableProcessors() * 2;
        for (int j = 0; j < 100; j++) {
            final AtomicReference<AtomicLong> reference = new AtomicReference<>(null);
            final CountDownLatch latch = new CountDownLatch(num);
            final CyclicBarrier barrier = new CyclicBarrier(num);
            for (int i = 0; i < num; i++) {
                new Thread(new Runnable() {
                    @Override
                    public void run() {
                        try {
                            barrier.await();
                            AtomicLong atomicLong = storeStatsService.getSinglePutMessageTopicTimesTotal("test");
                            if (reference.compareAndSet(null, atomicLong)) {
                            } else if (reference.get() != atomicLong) {
                                throw new RuntimeException("Reference should be same!");
                            }
                        } catch (InterruptedException | BrokenBarrierException e) {
                            e.printStackTrace();
                        } finally {
                            latch.countDown();
                        }
                    }
                }).start();
            }
            latch.await();
        }
    }

}545:    public AtomicLong getSinglePutMessageTopicSizeTotal(String topic) {
546-        AtomicLong rs = putMessageTopicSizeTotal.get(topic);
547-        if (null == rs) {
548-            rs = new AtomicLong(0);
549-            AtomicLong previous = putMessageTopicSizeTotal.putIfAbsent(topic, rs);
550-            if (previous != null) {
551-                rs = previous;
552-            }
553-        }
554-        return rs;
555-    }
556-
557:    public AtomicLong getSinglePutMessageTopicTimesTotal(String topic) {
558-        AtomicLong rs = putMessageTopicTimesTotal.get(topic);
559-        if (null == rs) {
560-            rs = new AtomicLong(0);
561-            AtomicLong previous = putMessageTopicTimesTotal.putIfAbsent(topic, rs);
562-            if (previous != null) {
563-                rs = previous;
564-            }
565-        }
566-        return rs;
567-    }
568-
569-    public Map<String, AtomicLong> getPutMessageTopicTimesTotal() {
97322eaf Fix Concurrent issue of StoreStatsService
46f91479 [ROCKETMQ-359] Replace slf4j api used in RocketMQ with InternalLogger (#221)
96cd2e4e [ROCKETMQ-208]incompatibility problem found in enviroment of JDK 1.7 when running client closes apache/incubator-rocketmq#10
167cce03 ROCKETMQ-18 Clean code closes apache/incubator-rocketmq#21
f9d90201 ROCKETMQ-18 Polish copyright and remove unnecessary code.
388ba7a5 ROCKETMQ-18 Reformat all codes.
de6f9416 ROCKETMQ-18 Rename package name from com.alibaba to org.apache

~~~

#### 4. bash

~~~
cd /testbed; grep -rnE "[Tt]able\.putIfAbsent|[Mm]ap\.putIfAbsent|[Tt]imes?[A-Za-z]*\.putIfAbsent" --include=*.java -A4 */src/main | head -80; ls common/src/test/java/org/apache/rocketmq/common; git diff pom.xml
~~~

**Result 4**

~~~
exit code 0, 0.3s
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java:313:            MessageQueue oldQueue = opQueueMap.putIfAbsent(mq, opQueue);
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java-314-            if (oldQueue != null) {
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java-315-                opQueue = oldQueue;
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java-316-            }
broker/src/main/java/org/apache/rocketmq/broker/transaction/queue/TransactionalMessageBridge.java-317-        }
--
broker/src/main/java/org/apache/rocketmq/broker/longpolling/PullRequestHoldService.java:49:            ManyPullRequest prev = this.pullRequestTable.putIfAbsent(key, mpr);
broker/src/main/java/org/apache/rocketmq/broker/longpolling/PullRequestHoldService.java-50-            if (prev != null) {
broker/src/main/java/org/apache/rocketmq/broker/longpolling/PullRequestHoldService.java-51-                mpr = prev;
broker/src/main/java/org/apache/rocketmq/broker/longpolling/PullRequestHoldService.java-52-            }
broker/src/main/java/org/apache/rocketmq/broker/longpolling/PullRequestHoldService.java-53-        }
--
broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java:126:                SubscriptionGroupConfig preConfig = this.subscriptionGroupTable.putIfAbsent(group, subscriptionGroupConfig);
broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java-127-                if (null == preConfig) {
broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java-128-                    log.info("auto create a subscription group, {}", subscriptionGroupConfig.toString());
broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java-129-                }
broker/src/main/java/org/apache/rocketmq/broker/subscription/SubscriptionGroupManager.java-130-                this.dataVersion.nextVersion();
--
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerGroupInfo.java:155:                SubscriptionData prev = this.subscriptionTable.putIfAbsent(sub.getTopic(), sub);
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerGroupInfo.java-156-                if (null == prev) {
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerGroupInfo.java-157-                    updated = true;
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerGroupInfo.java-158-                    log.info("subscription changed, add new topic, group: {} {}",
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerGroupInfo.java-159-                        this.groupName,
--
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerManager.java:105:            ConsumerGroupInfo prev = this.consumerTable.putIfAbsent(group, tmp);
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerManager.java-106-            consumerGroupInfo = prev != null ? prev : tmp;
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerManager.java-107-        }
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerManager.java-108-
broker/src/main/java/org/apache/rocketmq/broker/client/ConsumerManager.java-109-        boolean r1 =
--
client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java:381:                    ProcessQueue pre = this.processQueueTable.putIfAbsent(mq, pq);
client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java-382-                    if (pre != null) {
client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java-383-                        log.info("doRebalance, {}, mq already exists, {}", consumerGroup, mq);
client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java-384-                    } else {
client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java-385-                        log.info("doRebalance, {}, add a new mq, {}", consumerGroup, mq);
--
client/src/main/java/org/apache/rocketmq/client/impl/consumer/MessageQueueLock.java:34:            Object prevLock = this.mqLockTable.putIfAbsent(mq, objLock);
client/src/main/java/org/apache/rocketmq/client/impl/consumer/MessageQueueLock.java-35-            if (prevLock != null) {
client/src/main/java/org/apache/rocketmq/client/impl/consumer/MessageQueueLock.java-36-                objLock = prevLock;
client/src/main/java/org/apache/rocketmq/client/impl/consumer/MessageQueueLock.java-37-            }
client/src/main/java/org/apache/rocketmq/client/impl/consumer/MessageQueueLock.java-38-        }
--
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java:854:        MQConsumerInner prev = this.consumerTable.putIfAbsent(group, consumer);
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-855-        if (prev != null) {
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-856-            log.warn("the consumer group[" + group + "] exist already.");
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-857-            return false;
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-858-        }
--
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java:918:        MQProducerInner prev = this.producerTable.putIfAbsent(group, producer);
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-919-        if (prev != null) {
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-920-            log.warn("the producer group[{}] exist already.", group);
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-921-            return false;
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-922-        }
--
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java:937:        MQAdminExtInner prev = this.adminExtTable.putIfAbsent(group, admin);
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-938-        if (prev != null) {
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-939-            log.warn("the admin group[{}] exist already.", group);
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-940-            return false;
client/src/main/java/org/apache/rocketmq/client/impl/factory/MQClientInstance.java-941-        }
--
client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java:663:            this.topicPublishInfoTable.putIfAbsent(topic, new TopicPublishInfo());
client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java-664-            this.mQClientFactory.updateTopicRouteInfoFromNameServer(topic);
client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java-665-            topicPublishInfo = this.topicPublishInfoTable.get(topic);
client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java-666-        }
client/src/main/java/org/apache/rocketmq/client/impl/producer/DefaultMQProducerImpl.java-667-
--
client/src/main/java/org/apache/rocketmq/client/impl/MQClientManager.java:54:            MQClientInstance prev = this.factoryTable.putIfAbsent(clientId, instance);
client/src/main/java/org/apache/rocketmq/client/impl/MQClientManager.java-55-            if (prev != null) {
client/src/main/java/org/apache/rocketmq/client/impl/MQClientManager.java-56-                instance = prev;
client/src/main/java/org/apache/rocketmq/client/impl/MQClientManager.java-57-                log.warn("Returned Previous MQClientInstance for clientId:[{}]", clientId);
client/src/main/java/org/apache/rocketmq/client/impl/MQClientManager.java-58-            } else {
--
client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java:63:                offsetOld = this.offsetTable.putIfAbsent(mq, new AtomicLong(offset));
client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java-64-            }
client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java-65-
client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java-66-            if (null != offsetOld) {
client/src/main/java/org/apache/rocketmq/client/consumer/store/RemoteBrokerOffsetStore.java-67-                if (increaseOnly) {
--
client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java:82:                offsetOld = this.offsetTable.putIfAbsent(mq, new AtomicLong(offset));
client/src/main/java/org/apache/rocketmq/client/consumer/store/LocalFileOffsetStore.java-83-            }
BrokerConfigTest.java
DataVersionTest.java
MQVersionTest.java
MessageBatchTest.java
MessageEncodeDecodeTest.java
MixAllTest.java
RegisterBrokerBodyTest.java
RemotingUtilTest.java
UtilAllTest.java
admin
filter
message
protocol
diff --git a/pom.xml b/pom.xml
index ec8949cf..b19228b1 100644
--- a/pom.xml
+++ b/pom.xml
@@ -322,7 +322,7 @@
                     <forkCount>1</forkCount>
                     <reuseForks>true</reuseForks>
                     <excludes>
-                        <exclude>**/IT*.java</exclude>
+<exclude>**/IT*.java</exclude><exclude>%regex[.*MixCommitlogTest.*]</exclude>
                     </excludes>
                 </configuration>
             </plugin>

~~~

**Assistant**

~~~
Both `StatsItemSet` and its sibling `MomentStatsItemSet` have the same get-then-put race. I'll write the tests before changing the source.
~~~

#### 5. create

~~~
{
 "path": "/testbed/common/src/test/java/org/apache/rocketmq/common/stats/StatsItemSetTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.common.stats;\n\nimport java.util.ArrayList;\nimport java.util.List;\nimport java.util.concurrent.Callable;\nimport java.util.concurrent.CyclicBarrier;\nimport java.util.concurrent.ExecutorService;\nimport java.util.concurrent.Executors;\nimport java.util.concurrent.Future;\nimport java.util.concurrent.ScheduledExecutorService;\nimport org.junit.After;\nimport org.junit.Before;\nimport org.junit.Test;\n\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class StatsItemSetTest {\n    private static final int THREADS = 16;\n    private static final int ROUNDS = 1000;\n\n    private ScheduledExecutorService scheduler;\n    private ExecutorService executor;\n\n    @Before\n    public void init() {\n        scheduler = Executors.newSingleThreadScheduledExecutor();\n        executor = Executors.newFixedThreadPool(THREADS);\n    }\n\n    @After\n    public void destroy() {\n        executor.shutdownNow();\n        scheduler.shutdownNow();\n    }\n\n    @Test\n    public void addValue_multiThread_noUpdateLost() throws Exception {\n        final StatsItemSet statsItemSet = new StatsItemSet(\"statsName\", scheduler, null);\n        for (int i = 0; i < ROUNDS; i++) {\n            final String key = \"topicTest\" + i;\n            runConcurrently(new Callable<Void>() {\n                @Override\n                public Void call() {\n                    statsItemSet.addValue(key, 2, 1);\n                    return null;\n                }\n            });\n            assertThat(statsItemSet.getStatsItem(key).getValue().get()).isEqualTo(2L * THREADS);\n            assertThat(statsItemSet.getStatsItem(key).getTimes().get()).isEqualTo(THREADS);\n        }\n    }\n\n    @Test\n    public void getAndCreateStatsItem_multiThread_sameInstance() throws Exception {\n        final StatsItemSet statsItemSet = new StatsItemSet(\"statsName\", scheduler, null);\n        for (int i = 0; i < ROUNDS; i++) {\n            final String key = \"topicTest\" + i;\n            List<StatsItem> items = runConcurrently(new Callable<StatsItem>() {\n                @Override\n                public StatsItem call() {\n                    return statsItemSet.getAndCreateStatsItem(key);\n                }\n            });\n            for (StatsItem item : items) {\n                assertThat(item).isSameAs(statsItemSet.getStatsItem(key));\n            }\n        }\n    }\n\n    @Test\n    public void getAndCreateMomentStatsItem_multiThread_sameInstance() throws Exception {\n        final MomentStatsItemSet statsItemSet = new MomentStatsItemSet(\"statsName\", scheduler, null);\n        for (int i = 0; i < ROUNDS; i++) {\n            final String key = \"topicTest\" + i;\n            List<MomentStatsItem> items = runConcurrently(new Callable<MomentStatsItem>() {\n                @Override\n                public MomentStatsItem call() {\n                    return statsItemSet.getAndCreateStatsItem(key);\n                }\n            });\n            for (MomentStatsItem item : items) {\n                assertThat(item).isSameAs(statsItemSet.getStatsItemTable().get(key));\n            }\n        }\n    }\n\n    @Test\n    public void getAndCreateStatsItem_newAndExistingKey() {\n        StatsItemSet statsItemSet = new StatsItemSet(\"statsName\", scheduler, null);\n        assertThat(statsItemSet.getStatsItem(\"a\")).isNull();\n\n        StatsItem item = statsItemSet.getAndCreateStatsItem(\"a\");\n        assertThat(item.getStatsName()).isEqualTo(\"statsName\");\n        assertThat(item.getStatsKey()).isEqualTo(\"a\");\n        assertThat(item.getValue().get()).isEqualTo(0L);\n        assertThat(statsItemSet.getAndCreateStatsItem(\"a\")).isSameAs(item);\n        assertThat(statsItemSet.getAndCreateStatsItem(\"b\")).isNotSameAs(item);\n    }\n\n    @Test\n    public void setMomentValue_newAndExistingKey() {\n        MomentStatsItemSet statsItemSet = new MomentStatsItemSet(\"statsName\", scheduler, null);\n        statsItemSet.setValue(\"a\", 10);\n        MomentStatsItem item = statsItemSet.getAndCreateStatsItem(\"a\");\n        assertThat(item.getValue().get()).isEqualTo(10L);\n\n        statsItemSet.setValue(\"a\", 5);\n        assertThat(statsItemSet.getAndCreateStatsItem(\"a\")).isSameAs(item);\n        assertThat(item.getValue().get()).isEqualTo(5L);\n    }\n\n    private <T> List<T> runConcurrently(final Callable<T> task) throws Exception {\n        final CyclicBarrier barrier = new CyclicBarrier(THREADS);\n        List<Future<T>> futures = new ArrayList<Future<T>>();\n        for (int i = 0; i < THREADS; i++) {\n            futures.add(executor.submit(new Callable<T>() {\n                @Override\n                public T call() throws Exception {\n                    barrier.await();\n                    return task.call();\n                }\n            }));\n        }\n        List<T> results = new ArrayList<T>();\n        for (Future<T> future : futures) {\n            results.add(future.get());\n        }\n        return results;\n    }\n}\n"
}
~~~

**Result 5**

~~~
Created /testbed/common/src/test/java/org/apache/rocketmq/common/stats/StatsItemSetTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/store/src/test/java/org/apache/rocketmq/store/stats/BrokerStatsManagerTest.java",
 "content": "/*\n * Licensed to the Apache Software Foundation (ASF) under one or more\n * contributor license agreements.  See the NOTICE file distributed with\n * this work for additional information regarding copyright ownership.\n * The ASF licenses this file to You under the Apache License, Version 2.0\n * (the \"License\"); you may not use this file except in compliance with\n * the License.  You may obtain a copy of the License at\n *\n *     http://www.apache.org/licenses/LICENSE-2.0\n *\n * Unless required by applicable law or agreed to in writing, software\n * distributed under the License is distributed on an \"AS IS\" BASIS,\n * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.\n * See the License for the specific language governing permissions and\n * limitations under the License.\n */\npackage org.apache.rocketmq.store.stats;\n\nimport java.util.concurrent.ArrayBlockingQueue;\nimport java.util.concurrent.ThreadPoolExecutor;\nimport java.util.concurrent.TimeUnit;\nimport org.apache.rocketmq.common.ThreadFactoryImpl;\nimport org.junit.After;\nimport org.junit.Before;\nimport org.junit.Test;\n\nimport static org.apache.rocketmq.store.stats.BrokerStatsManager.TOPIC_PUT_NUMS;\nimport static org.assertj.core.api.Assertions.assertThat;\n\npublic class BrokerStatsManagerTest {\n\n    private BrokerStatsManager brokerStatsManager;\n    private ThreadPoolExecutor executor;\n\n    @Before\n    public void init() {\n        brokerStatsManager = new BrokerStatsManager(\"DefaultCluster\");\n        // The queue holds every task, so that none is rejected\n        executor = new ThreadPoolExecutor(100, 200, 10, TimeUnit.SECONDS,\n            new ArrayBlockingQueue<Runnable>(10000), new ThreadFactoryImpl(\"testMultiThread\"));\n    }\n\n    @After\n    public void destroy() {\n        executor.shutdownNow();\n        brokerStatsManager.shutdown();\n    }\n\n    @Test\n    public void testIncTopicPutNums_multiThread() throws InterruptedException {\n        for (int i = 0; i < 10000; i++) {\n            executor.submit(new Runnable() {\n                @Override\n                public void run() {\n                    brokerStatsManager.incTopicPutNums(\"topicTest\", 2, 1);\n                }\n            });\n        }\n        executor.shutdown();\n        assertThat(executor.awaitTermination(30, TimeUnit.SECONDS)).isTrue();\n        assertThat(brokerStatsManager.getStatsItem(TOPIC_PUT_NUMS, \"topicTest\").getValue().get()).isEqualTo(20000L);\n        assertThat(brokerStatsManager.getStatsItem(TOPIC_PUT_NUMS, \"topicTest\").getTimes().get()).isEqualTo(10000L);\n    }\n}\n"
}
~~~

**Result 6**

~~~
Created /testbed/store/src/test/java/org/apache/rocketmq/store/stats/BrokerStatsManagerTest.java. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl common,store -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='StatsItemSetTest,BrokerStatsManagerTest' test 2>&1 | tail -70",
 "timeout_s": 900
}
~~~

**Result 7**

~~~
exit code 0, 34.0s

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 5, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 1.924 sec <<< FAILURE! - in org.apache.rocketmq.common.stats.StatsItemSetTest
addValue_multiThread_noUpdateLost(org.apache.rocketmq.common.stats.StatsItemSetTest)  Time elapsed: 0.307 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<[3]2L> but was:<[]2L>
	at org.apache.rocketmq.common.stats.StatsItemSetTest.addValue_multiThread_noUpdateLost(StatsItemSetTest.java:64)


Results :

Failed tests:
  StatsItemSetTest.addValue_multiThread_noUpdateLost:64 expected:<[3]2L> but was:<[]2L>

Tests run: 5, Failures: 1, Errors: 0, Skipped: 1

[ERROR] There are test failures.

Please refer to /testbed/common/target/surefire-reports for the individual test results.

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running org.apache.rocketmq.store.stats.BrokerStatsManagerTest
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 2.151 sec <<< FAILURE! - in org.apache.rocketmq.store.stats.BrokerStatsManagerTest
testIncTopicPutNums_multiThread(org.apache.rocketmq.store.stats.BrokerStatsManagerTest)  Time elapsed: 1.763 sec  <<< FAILURE!
org.junit.ComparisonFailure: expected:<[20000]L> but was:<[19994]L>
	at org.apache.rocketmq.store.stats.BrokerStatsManagerTest.testIncTopicPutNums_multiThread(BrokerStatsManagerTest.java:61)


Results :

Failed tests:
  BrokerStatsManagerTest.testIncTopicPutNums_multiThread:61 expected:<[20000]L> but was:<[19994]L>

Tests run: 1, Failures: 1, Errors: 0, Skipped: 0

[ERROR] There are test failures.

Please refer to /testbed/store/target/surefire-reports for the individual test results.

~~~

**Assistant**

~~~
The tests reproduce the issue, with 19994 instead of 20000. Surefire skips the rest after a failure, so I'll run the `sameInstance` cases separately before the fix.
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; for t in getAndCreateMomentStatsItem_multiThread_sameInstance getAndCreateStatsItem_multiThread_sameInstance '*newAndExistingKey'; do mvn -o -q -pl common -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest=\"StatsItemSetTest#$t\" test 2>&1 | grep -E \"Tests run|sameInstance\" | head -4; done",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 40.8s
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.71 sec <<< FAILURE! - in org.apache.rocketmq.common.stats.StatsItemSetTest
getAndCreateMomentStatsItem_multiThread_sameInstance(org.apache.rocketmq.common.stats.StatsItemSetTest)  Time elapsed: 0.5 sec  <<< FAILURE!
	at org.apache.rocketmq.common.stats.StatsItemSetTest.getAndCreateMomentStatsItem_multiThread_sameInstance(StatsItemSetTest.java:98)
  StatsItemSetTest.getAndCreateMomentStatsItem_multiThread_sameInstance:98
Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.684 sec <<< FAILURE! - in org.apache.rocketmq.common.stats.StatsItemSetTest
getAndCreateStatsItem_multiThread_sameInstance(org.apache.rocketmq.common.stats.StatsItemSetTest)  Time elapsed: 0.462 sec  <<< FAILURE!
	at org.apache.rocketmq.common.stats.StatsItemSetTest.getAndCreateStatsItem_multiThread_sameInstance(StatsItemSetTest.java:81)
  StatsItemSetTest.getAndCreateStatsItem_multiThread_sameInstance:81
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.411 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

~~~

**Assistant**

~~~
Both sets fail because of the race, and the behaviour that should stay the same passes. Now the fix, using the `putIfAbsent` idiom from `StoreStatsService`.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java",
 "old": "            StatsItem prev = this.statsItemTable.put(statsKey, statsItem);\n\n            if (null == prev) {\n\n                // statsItem.init();\n            }",
 "new": "            StatsItem prev = this.statsItemTable.putIfAbsent(statsKey, statsItem);\n\n            if (null != prev) {\n                statsItem = prev;\n            }"
}
~~~

**Result 9**

~~~
Edited /testbed/common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java",
 "old": "            MomentStatsItem prev = this.statsItemTable.put(statsKey, statsItem);\n\n            if (null == prev) {\n\n                // statsItem.init();\n            }",
 "new": "            MomentStatsItem prev = this.statsItemTable.putIfAbsent(statsKey, statsItem);\n\n            if (null != prev) {\n                statsItem = prev;\n            }"
}
~~~

**Result 10**

~~~
Edited /testbed/common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl common,store -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest='org.apache.rocketmq.common.**.*Test,StatsItemSetTest,BrokerStatsManagerTest,StoreStatsServiceTest,DefaultMessageStoreTest' test 2>&1 | grep -E \"Tests run|FAIL|ERROR\" | tail -50; git status --short; git diff common",
 "timeout_s": 1200
}
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; mvn -o -q -pl common -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true test 2>&1 | grep -E \"Tests run:|FAIL|ERROR\" | tail -15",
 "timeout_s": 1200
}
~~~

**Result 11**

~~~
exit code 0, 44.1s
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.118 sec - in org.apache.rocketmq.common.message.MessageTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.135 sec - in org.apache.rocketmq.common.message.MessageDecoderTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.072 sec - in org.apache.rocketmq.common.MQVersionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.635 sec - in org.apache.rocketmq.common.RegisterBrokerBodyTest
Tests run: 2, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 0.046 sec <<< FAILURE! - in org.apache.rocketmq.common.MixAllTest
testFile2String_WithChinese(org.apache.rocketmq.common.MixAllTest)  Time elapsed: 0.046 sec  <<< FAILURE!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.RemotingUtilTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageBatchTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.BrokerConfigTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.ClusterInfoTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.CheckClientRequestBodyTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.ConsumeStatsListTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.ConsumerConnectionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.protocol.body.KVTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.ConsumeStatusTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.UtilAllTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.DataVersionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.filter.FilterAPITest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageEncodeDecodeTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.admin.TopicStatsTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 29, Failures: 1, Errors: 0, Skipped: 16
[ERROR] There are test failures.
12:05:46.788 [main] ERROR RocketmqStore - [BUG]read total count not equals msg total size. totalSize=135, readTotalCount=123, bodyLen=32, topicLen=0, propertiesLength=0
12:05:48.283 [main] ERROR RocketmqStore - [BUG]read total count not equals msg total size. totalSize=135, readTotalCount=123, bodyLen=32, topicLen=0, propertiesLength=0
Tests run: 17, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 26.708 sec - in org.apache.rocketmq.store.DefaultMessageStoreTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.777 sec - in org.apache.rocketmq.store.StoreStatsServiceTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.487 sec - in org.apache.rocketmq.store.stats.BrokerStatsManagerTest
Tests run: 20, Failures: 0, Errors: 0, Skipped: 0
 M common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java
 M common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java
 M pom.xml
?? common/src/test/java/org/apache/rocketmq/common/stats/
?? store/src/test/java/org/apache/rocketmq/store/stats/
diff --git a/common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java b/common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java
index d3b55966..88b46101 100644
--- a/common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java
+++ b/common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java
@@ -79,11 +79,10 @@ public class MomentStatsItemSet {
         if (null == statsItem) {
             statsItem =
                 new MomentStatsItem(this.statsName, statsKey, this.scheduledExecutorService, this.log);
-            MomentStatsItem prev = this.statsItemTable.put(statsKey, statsItem);
+            MomentStatsItem prev = this.statsItemTable.putIfAbsent(statsKey, statsItem);

-            if (null == prev) {
-
-                // statsItem.init();
+            if (null != prev) {
+                statsItem = prev;
             }
         }

diff --git a/common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java b/common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java
index 9a0caaa1..c44d387a 100644
--- a/common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java
+++ b/common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java
@@ -162,11 +162,10 @@ public class StatsItemSet {
         StatsItem statsItem = this.statsItemTable.get(statsKey);
         if (null == statsItem) {
             statsItem = new StatsItem(this.statsName, statsKey, this.scheduledExecutorService, this.log);
-            StatsItem prev = this.statsItemTable.put(statsKey, statsItem);
+            StatsItem prev = this.statsItemTable.putIfAbsent(statsKey, statsItem);

-            if (null == prev) {
-
-                // statsItem.init();
+            if (null != prev) {
+                statsItem = prev;
             }
         }


~~~

**Result 12**

~~~
exit code 0, 27.0s
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.BrokerConfigTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.protocol.ClusterInfoTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.CheckClientRequestBodyTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.ConsumeStatsListTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.ConsumerConnectionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.KVTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.ConsumeStatusTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.UtilAllTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.DataVersionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.filter.FilterAPITest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageEncodeDecodeTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.admin.TopicStatsTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 29, Failures: 1, Errors: 0, Skipped: 16
[ERROR] There are test failures.

~~~

**Assistant**

~~~
The `MixAllTest` Chinese-text failure looks like a container locale problem, and it caused the later tests to be skipped. I'll rerun with UTF-8 to check that and get those tests to run.
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; export LC_ALL=C.UTF-8 JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF-8; mvn -o -q -pl common -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true test 2>&1 | grep -E \"Tests run:|FAIL|ERROR\" | tail -32; for i in 1 2 3; do mvn -o -q -pl common,store -am -DfailIfNoTests=false -Dtest='StatsItemSetTest,BrokerStatsManagerTest' test 2>&1 | grep \"Tests run:.*in\"; done",
 "timeout_s": 1200
}
~~~

**Result 13**

~~~
exit code 0, 101.6s
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.988 sec - in org.apache.rocketmq.remoting.RemotingServerTest
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.164 sec - in org.apache.rocketmq.remoting.TlsTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.03 sec - in org.apache.rocketmq.remoting.netty.NettyRemotingClientTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.171 sec - in org.apache.rocketmq.remoting.netty.FileRegionEncoderTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.344 sec - in org.apache.rocketmq.remoting.netty.NettyRemotingAbstractTest
Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.048 sec - in org.apache.rocketmq.remoting.protocol.RemotingCommandTest
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 sec - in org.apache.rocketmq.remoting.protocol.RemotingSerializableTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.01 sec - in org.apache.rocketmq.remoting.protocol.RocketMQSerializableTest
Tests run: 39, Failures: 0, Errors: 0, Skipped: 0
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.346 sec - in org.apache.rocketmq.common.message.MessageTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.687 sec - in org.apache.rocketmq.common.message.MessageDecoderTest
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.129 sec - in org.apache.rocketmq.common.MQVersionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.266 sec - in org.apache.rocketmq.common.RegisterBrokerBodyTest
Tests run: 5, Failures: 1, Errors: 0, Skipped: 1, Time elapsed: 0.129 sec <<< FAILURE! - in org.apache.rocketmq.common.MixAllTest
testGetLocalhostByNetworkInterface(org.apache.rocketmq.common.MixAllTest)  Time elapsed: 0.074 sec  <<< FAILURE!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.002 sec - in org.apache.rocketmq.common.RemotingUtilTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageBatchTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.BrokerConfigTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.ClusterInfoTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.016 sec - in org.apache.rocketmq.common.protocol.body.CheckClientRequestBodyTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.protocol.body.ConsumeStatsListTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.003 sec - in org.apache.rocketmq.common.protocol.body.ConsumerConnectionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.protocol.body.KVTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.protocol.ConsumeStatusTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.UtilAllTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.DataVersionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.filter.FilterAPITest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageEncodeDecodeTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.admin.TopicStatsTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 32, Failures: 1, Errors: 0, Skipped: 16
[ERROR] There are test failures.
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.959 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.338 sec - in org.apache.rocketmq.store.stats.BrokerStatsManagerTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.939 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.277 sec - in org.apache.rocketmq.store.stats.BrokerStatsManagerTest
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.305 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.462 sec - in org.apache.rocketmq.store.stats.BrokerStatsManagerTest

~~~

**Assistant**

~~~
The UTF-8 run confirms the locale cause. What still fails is a network-interface lookup in the same class, and this container has no network. I'll run everything else in `common` without that class.
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; T=$(find common/src/test client/src/test -name '*Test.java' | grep -v MixAllTest | xargs -n1 basename | sed 's/.java//' | paste -sd,); mvn -o -q -pl common,client -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest=\"$T\" test 2>&1 | grep -E \"^Tests run:|FAILURE|\\[ERROR\" | grep -vE \"Failures: 0, Errors: 0, Skipped: 0, Time\"; git status --short",
 "timeout_s": 1200
}
~~~

**Result 14**

~~~
exit code 0, 55.4s
Tests run: 3, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.11 sec <<< FAILURE! - in org.apache.rocketmq.common.protocol.ClusterInfoTest
testRetrieveAllAddrByCluster(org.apache.rocketmq.common.protocol.ClusterInfoTest)  Time elapsed: 0.039 sec  <<< FAILURE!
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.002 sec - in org.apache.rocketmq.common.protocol.body.CheckClientRequestBodyTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.ConsumeStatsListTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.ConsumerConnectionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.protocol.body.KVTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.001 sec - in org.apache.rocketmq.common.protocol.ConsumeStatusTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.UtilAllTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.DataVersionTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.filter.FilterAPITest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0 sec - in org.apache.rocketmq.common.MessageEncodeDecodeTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.009 sec - in org.apache.rocketmq.common.admin.TopicStatsTableTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.003 sec - in org.apache.rocketmq.common.stats.StatsItemSetTest
Tests run: 34, Failures: 1, Errors: 0, Skipped: 11
[ERROR] There are test failures.
Tests run: 67, Failures: 0, Errors: 0, Skipped: 0
 M common/src/main/java/org/apache/rocketmq/common/stats/MomentStatsItemSet.java
 M common/src/main/java/org/apache/rocketmq/common/stats/StatsItemSet.java
 M pom.xml
?? common/src/test/java/org/apache/rocketmq/common/stats/
?? store/src/test/java/org/apache/rocketmq/store/stats/

~~~

**Assistant**

~~~
Another failure in an unrelated class, so I'll check its cause and run the remaining tests.
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; head -20 common/target/surefire-reports/*ClusterInfoTest.txt; grep -n -A14 \"testRetrieveAllAddrByCluster\" common/src/test/java/org/apache/rocketmq/common/protocol/ClusterInfoTest.java; grep -c \"common.stats\" common/src/main/java/org/apache/rocketmq/common/protocol/body/ClusterInfo.java\nT=$(find common/src/test -name '*Test.java' | grep -vE 'MixAllTest|ClusterInfoTest' | xargs -n1 basename | sed 's/.java//' | paste -sd,); mvn -o -q -pl common -am -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest=\"$T\" test 2>&1 | grep -E \"^Tests run:|FAILURE|\\[ERROR\" | grep -vE \"Failures: 0, Errors: 0, Skipped: 0, Time\"",
 "timeout_s": 1200
}
~~~

**Result 15**

~~~
exit code 0, 21.8s
-------------------------------------------------------------------------------
Test set: org.apache.rocketmq.common.protocol.ClusterInfoTest
-------------------------------------------------------------------------------
Tests run: 3, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.11 sec <<< FAILURE! - in org.apache.rocketmq.common.protocol.ClusterInfoTest
testRetrieveAllAddrByCluster(org.apache.rocketmq.common.protocol.ClusterInfoTest)  Time elapsed: 0.039 sec  <<< FAILURE!
java.lang.AssertionError: array lengths differed, expected.length=1 actual.length=0
	at org.apache.rocketmq.common.protocol.ClusterInfoTest.testRetrieveAllAddrByCluster(ClusterInfoTest.java:68)

63:    public void testRetrieveAllAddrByCluster() throws Exception {
64-        ClusterInfo clusterInfo = buildClusterInfo();
65-        byte[] data = clusterInfo.encode();
66-        ClusterInfo json = RemotingSerializable.decode(data, ClusterInfo.class);
67-
68-        assertArrayEquals(new String[]{MixAll.getLocalhostByNetworkInterface()}, json.retrieveAllAddrByCluster("DEFAULT_CLUSTER"));
69-    }
70-
71-
72-    private ClusterInfo buildClusterInfo() throws Exception {
73-        ClusterInfo clusterInfo = new ClusterInfo();
74-        HashMap<String, BrokerData> brokerAddrTable = new HashMap<String, BrokerData>();
75-        HashMap<String, Set<String>> clusterAddrTable = new HashMap<String, Set<String>>();
76-
77-        //build brokerData
0
Tests run: 51, Failures: 0, Errors: 0, Skipped: 0

~~~

**Assistant**

~~~
The race is fixed: concurrent first updates to a stats key no longer lose counts, and the issue's scenario now gives 20000 (it gave 19994 here before the fix).

**Cause:** when several threads asked for a new key at once, each created its own item and `put` overwrote the previous one. Threads holding an overwritten item then added to a counter nobody reads.

**Fix:** `StatsItemSet.getAndCreateStatsItem` now uses `putIfAbsent` and returns the existing item if another thread got there first. `StoreStatsService` already does it this way. `MomentStatsItemSet.getAndCreateStatsItem` had the same bug, so I fixed it too. No signatures changed, and I removed the commented-out `init()` blocks.

**Tests added** (left out of the patch, as you noted):
- **`StatsItemSetTest`** covers concurrent creation and updates in both classes, plus the single-threaded behaviour that should stay the same. The three concurrent tests failed before the fix.
- **`BrokerStatsManagerTest`** is the issue's example. I enlarged its queue so no task is rejected, and it waits for the tasks to finish instead of sleeping.

**Results:** the new tests pass, including three repeat runs. The `client` tests pass, as do the two existing `store` test classes I ran (`DefaultMessageStoreTest` and `StoreStatsServiceTest`); I didn't run the full `store` or `broker` suites.

In `common`, everything passes except two classes that don't use the stats code:
- **`MixAllTest`:** the Chinese-text test fails under the container's default locale and passes with UTF-8. `testGetLocalhostByNetworkInterface` also fails, most likely because the container has no network.
- **`ClusterInfoTest`:** `testRetrieveAllAddrByCluster` fails, and it relies on the same local address lookup.

I didn't run these two classes without my change. After a failure the build skips the remaining tests in that module, so I ran the others separately.

`pom.xml` was already modified when I started, and I left it alone.
~~~

Session completed.
