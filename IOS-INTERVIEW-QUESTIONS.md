* What is the difference Non-Escaping and Escaping Closures?
* What is ARC? A: ARC is a compile-time feature that is Apple’s version of automated memory management. It stands for Automatic Reference Counting. This means that it only frees up memory for objects when there are zero strong references/ to them.
* 


* What is Cocoa and Cocoa Touch?
A: OSX/iOS
* What is the difference between atomic and nonatomic properties? Which is the default for synthesized properties?
* Which are the ways of achieving concurrency in iOS?
A: Threads/Dispatch queues/Operation queues
* Explain the different types of iOS Application States
A: Not running/Active/Inactive/Background/Suspended
* Which is the framework that is used to construct the application’s user interface for iOS?
A: UIKit
* Which is the application thread from where UIKit classes should be used?
A: application’s main thread
* What is Swift and what is Objective-C?
* What is SpriteKit and what is SceneKit?
* What is the autorelease pool?
* Differentiate between ‘assign’ and ‘retain’ keyword.
* What are layer objects?
* Outline the class hierarchy for a UIButton until NSObject.
A: UIButton > UIControl > UIView > UIResponder > NSObject
* Explain method swizzling. When you would use it?
* What happens when you invoke a method on a nil pointer?
* Give two separate and independent reasons why retainCount should never be used in shipping code.
* Explain your process for tracing and fixing a memory leak. 
* What are the differences between copy and retain?
* What is the difference between frames and bounds?
* What is made up of NSError object?
* Why don’t we use strong for enum property in Objective-C?
* Strong/Weak?
* What is @synthesize in Objective-C?
* What is @dynamic in Objective-C?
* Why do we use synchronized?
* What is the difference strong, weaks, read only and copy?
* What is Dynamic Dispatch?
* What’s Code Coverage?
* What’s Completion Handler? What is @escaping
* What is Responder Chain?
* What is Operator Overloading? +=,*=,-=,/= etc
* What is Decorator Design Pattern? A: Wrapper for a class function with additional behaviors
* KVC/KVO
* EXPLAIN MVVM
* EXPLAIN MVC
* What is lazy, deffer
* How to pass data between view controllers?
A: Segue, in prepareForSegue method (Forward)/Delegate (Backward)/Setting variable directly (Forward)
* Grand Central Dispatch (GCD)
GCD is a library that provides a low-level and object-based API to run tasks concurrently while managing threads behind the scenes. Terminology;
Dispatch Queues, A dispatch queue is responsible for executing a task in the first-in, first-out order.
Serial Dispatch Queue A serial dispatch queue runs tasks one at a time.
Concurrent Dispatch Queue A concurrent dispatch queue runs as many tasks as it can without waiting for the started tasks to finish.
Main Dispatch Queue A globally available serial queue that executes tasks on the application’s main thread.
* Swift’s pattern matching techniques
* Explain Guard statement
* 