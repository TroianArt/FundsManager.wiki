C# provides variety of concurrency option implementation such as Thread class, Thread Pool, Task class.
Concurrency Patterns usage:
### Task-based asynchronous pattern (TAP)

In .NET, The task-based asynchronous pattern is the recommended asynchronous design pattern for new development. It is based on the Task and Task<TResult> types in the System.Threading.Tasks namespace, which are used to represent asynchronous operations.
TAP uses a single method to represent the initiation and completion of an asynchronous operation.
TAP pattern, unlike APM and EAP, defines only one async method, which can return Task, Task or ValueTask. Also, we can create them without async, but then we need to take care of the Task lifecycle manually. These methods are usually named with the suffix Async. Apart from that, these methods can either do a small amount of work synchronously or call other async methods by using await. Effectively this means that you can chain these methods.













Code Example:

![codeSample](https://user-images.githubusercontent.com/57434007/212466193-ba046caf-ebd0-4755-b159-438f0b36285c.png)


Diagram:
![diagram](https://user-images.githubusercontent.com/57434007/212466215-9881b115-cdcf-47a9-aff5-d8f4e14cc7a7.png)

