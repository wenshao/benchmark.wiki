有人说性能优化是魔鬼，有时候性能优化会带来复杂度，但并不是所有的优化都会使得程序变得更复杂的。要想代码跑得更快，需要了解更多的细节，了解的细节越多，你写出的代码就越可能跑得越快。有些性能优化是从问题的视角变化而实现，但最终还是要通过各种细节来实现的。

## 性能的时间单位
1 s = 1,000 ms = 1,000,000 us = 1,000,000,000 ns

## 1. 基本API性能

## 2 并发API性能
### 2.1 compareAndSet的性能
JDK类库中ReentranLock/AtomicXXX的底层都会用到CompareAndSet，CompareAndSet大约一次17ns。

### 2.2 ReentrantLock的性能
ReentrantLock有两种模式，fair和unfair，两种模式在非竞争下，性能基本相同。越激烈的竞争，性能相差也就越大，可能是数倍到数十倍。unfair模式下，使用tryLock(long, TimeUnit)方法回导致饥饿，在Druid中出现过。非竞争状态下，lock的开销大约30～40ns，主要的开销在于两次compareAndSet上。

## 2 安全API性能