## Garbage Collection in Java
* Garbage collection in Java is the process by which Java programs perform _automatic memory management.
* Java programs compile to **bytecode** that can be run on a Java Virtual Machine, or JVM for short.
* When Java programs run on the JVM, objects are created on the **heap**, which is a portion of memory dedicated to the program. 
> Eventually, some objects will no longer be needed. 
> > The `garbage collector` finds these `unused objects` and `deletes` them to `free up memory`.
## How Does Garbage Collection in Java works?
* Java garbage collection is an automatic process. 
* Automatic garbage collection is the process of **_looking at heap memory_**, 
**identifying** which **objects** are **in use** and which are **not**, and **deleting** the **unused objects**. 
* An in-use object, or a **referenced** object, means that some part of your program still **maintains a pointer to that object**. 
* An unused or unreferenced object is **no longer referenced** by any part of your program. 
So the memory used by an unreferenced object can be **reclaimed**. 
* The programmer does not need to mark objects to be deleted explicitly. The garbage collection implementation lives in the JVM. 
## Types of Activities in Java Garbage Collection
Two types of garbage collection activity usually happen in Java. These are:
1. `Minor or incremental Garbage Collection`:   
> It is said to have occurred when unreachable objects in the _young generation heap_ memory are removed.
2. `Major or Full Garbage Collection`:
* It is said to have occurred when the _objects_ that _survived_ the **minor garbage collection** are **copied** into the _old generation_ or **permanent** generation heap memory are removed. 
*  When compared to the young generation, garbage collection happens less frequently in the old generation.
## Important Concepts Related to Garbage Collection in Java
1. **Unreachable objects**: 
* An object is said to be unreachable if it **doesn’t** contain any **reference** to it. 
* Also, note that objects which are part of the island of isolation are also unreachable. 

```java
Integer i = new Integer(4);`
`// the new Integer object is reachable  via the reference in 'i' `
`i = null;`
`// the Integer object is no longer reachable. 
```
![image](https://user-images.githubusercontent.com/11797322/173991847-b6ad500b-d6fa-4ae6-90be-b3d61579cc31.png)
2. **Eligibility for garbage collection:** 
* An object is said to be eligible for GC(garbage collection) if it is unreachable. After i = null, integer object 4 in the heap area is suitable for garbage collection in the above image.
### Ways to make an object eligible for Garbage Collector
Even though the programmer is not responsible for destroying useless objects but it is highly recommended to make an object unreachable(thus eligible for GC) if it is no longer required. 
_There are generally four ways to make an object eligible for garbage collection._
1. **Nullifying** the reference variable
2. Re-assigning the reference variable
3. An object created inside the method
4. Island of Isolation
