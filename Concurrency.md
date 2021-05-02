# Concurrency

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