# Concurrency

### DeadLock
* Deadlock describes a situation where two or more threads are blocked forever, waiting for each other. For example, two threads T1 and T2 need a File and a Printer. T1 acquires the lock for the file and is about to acquire the lock for the Printer but before it could acquire the lock, T2 acquires the lock for the Printer and tries to acquire the lock for the file (which is already held by T1). So now, both the threads keep waiting for ever for each other to release their locks and neither will be able to proceed. 


### Starvation
* Starvation describes a situation where a thread is unable to gain regular access to shared resources and is unable to make progress. This happens when shared resources are made unavailable for long periods by "greedy" threads. For example, suppose an object provides a synchronized method that often takes a long time to return. If one thread invokes this method frequently, other threads that also need frequent synchronized access to the same object will often be blocked. 

* For example, multiple threads need access to a File. Now, one thread acquires the lock for the file and doesn't release is for a long time. It then releases the lock for a brief moment and reacquires the lock. While another thread is kept waiting for the lock for a very long time. In some cases, it is possible that another thread may never get a chance to acquire the lock for the same file due to bad scheduling in the OS. Thus, the thread that is frequently not able to get the lock is starved.

### LiveLock
* A thread often acts in response to the action of another thread. If the other thread's action is also a response to the action of another thread, then livelock may result. As with deadlock, livelocked threads are unable to make further progress. However, the threads are not blocked — they are simply too busy responding to each other to resume work. For example, after acquiring the File lock, T1 tries to acquire the Printer lock. Finding the Printer lock to be already taken, it releases the lock for the File and notifies T2. At the same time, T2 tries to acquire the File lock and seeing that it is already taken it releases Printer lock and notifies T1. This process can go on and on, both the threads releasing and acquiring the locks in tandem but none of them getting both the locks at the same time. So neither of the threads is blocked but neither of the threads is able to do any real work. All they are doing is notifying each other.
* When threads become so busy in responding to each other that they are unable to perform any real work.

## ReadWriteLock

![](https://github.com/get4gopim/OCA-1ZO-808/blob/main/wiki_readWriteLock.jpeg)

* From a ReadWriteLock, you can get one read lock (by calling lock.readLock() ) and one write lock (by calling lock.writeLock() ). Even if you call these methods multiple times, the same lock is returned. 
* A read lock can be locked by multiple threads simultaneously (by calling lock.readLock().lock() ), if the write lock is free. If the write lock is not free, a read lock cannot be locked. 
* The write lock can be locked (by calling lock.writeLock().lock() ) only by only one thread and only when no thread already has a read lock or the write lock. 
* In other words, if one thread is reading, other threads can read, but no thread can write. If one thread is writing, no other thread can read or write.  
* Methods that do not modify the collection (i.e. the threads that just "read" a collection) should acquire a read lock and threads that modify a collection should acquire a write lock.  The benefit of this approach is that multiple reader threads can run without blocking if the write lock is free. This increases performance for read only operations. The following is the complete code that you should try to run: 

### Concurrency & Executors

* `new CyclicBarrier(2, match);` means 2 threads must call await() so that Cyclic Barrier is tripped and barrier action is executed, this means run() method of thread referred by match is invoked and this will print expected output on to the console. 

* `Executors.newSingleThreadExecutor();` creates an Executor that uses a single worker thread. 
When `es.shutdown();` is not invoked, the program won't be terminated.

* The submit() can accept both Runnable and Callable tasks but execute() can only accept the Runnable task. 
* The submit() method is declared in the ExecutorService interface while the execute() method is declared in the Executor interface.

### AtomicInteger

* AtomicInteger overrides toString() method hence when ai is passed to println method, its value is printed.


`ai.addAndGet(1)` first adds 1 (10+1) and returns 11. 'ai' also prints 11. 

`ai.getAndAdd(1)` first returns 10 and then adds 1. 

`ai.getAndIncrement()` first returns 10 and then adds 1. 

`ai.incrementAndGet()` increments the value by 1 (10+1) and returns 11. 

`ai.incrementAndGet(1)` causes compilation failure. 

`ai.get()` returns the current value of ai. 

### ForkJoinPool
* RecursiveTask is used to define tasks which returns a value 
* where as RecursiveAction is used to define tasks that don't return a value.
* As RecursiveAction and RecursiveTask extend from ForkJoinTask, hence their instances can also be passed to the invoke method.
* After invoking fork() on 1st subtask, it is necessary to invoke join() on 1st subtask and compute() on 2nd subtask.
* The order of execution of calling join() and compute() on divided subtasks is important in a fork/join framework. 
* First invoke compute() on 2nd subtask and then join() on 1st subtask.