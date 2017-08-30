This is one of a series PRs that refactor the code base to follow `Composition Root` pattern.
This PR use [Composition Root](http://blog.ploeh.dk/2011/07/28/CompositionRoot/) pattern to remove specific dependency of `BoardToolbarViewController` on `ApplicationContext`.
What's the problem?
1. Ideally, all business classes should not depend on `ApplicationContext`. `Compositon Root` pattern can make us reach that goal.  
2. In our application, many business classes depend on `ApplicationContext`. For example `BoardToolbarViewController` depend on `ApplicationContext`.  
3. What's the drawbacks that business classes depend on `ApplicationContext`? `ApplicationContext` contains more than 30 public properties.  If a class depends on `ApplicationContext`, it will depend on the classes of all of the 30 public properties.  That means it will depend on more than 30 classes indirectly. 
4. In our project, we create an instance of `ApplicationContext` at application launch and pass it to `AppWindowRootViewController`.  `AppWindowRootViewController` pass the `ApplicationContext` instance to all of the view controllers it create, and so on. `AppWindowRootViewController` only use a few of the 30 public properties of `ApplicationContext`, but we have to pass `ApplicationContext` to it. Because the view controllers `AppWindowRootViewController` create will depend on some other properties in `ApplicationContext`. That's why we pass `ApplicationContext` to all of the view controllers. 

What's the solution?
[Composition Root](http://blog.ploeh.dk/2011/07/28/CompositionRoot/) pattern is an elegant solution to `Dependency Injection`. You can follow the link: http://blog.ploeh.dk/2011/07/28/CompositionRoot/.  The following is my understanding how to follow the `Composition Root` pattern:
1. Classes are classified as business classes and factory classes.
2. Factory classes are not expected to be reusable, but business classes are expected to be reusable.
3. Every business class (BoardToolbarViewController) should have a correponding factory class (BoardToolbarViewControllerFactory). 
4. Both business classes and factory classes conform to some procotol
5. Business classes should only depend on protocols, including both business protocols and factory protocols
6. Factory classes can depend on both specific business and factory classess. And it will depend on specific business and factory classess at the most time. Because they need create instances of business classes and factory classes 
7. A Factory class can create instance of all other business classes and factory classes
8. Business classes should not create factory class instances or business instance directly. It can create other business instance only by the injected factory class instance. 
9. We inject dependency into business classes through initializer. And the initializer parameters of each business class should only includes the direct dependencies. It should not include `ApplicationContext`. 
10. It's not necessary to inject dependecies into factory classes. And at most time, we don't. Factory class usually use specifc business and factory classes.
11. No business class should depend on `ApplicationContext`. Factory classes can depend on `ApplicationContext`
12. At application launched, we will create `AppWindowRootViewController` instance and inject into it factories which it needs to create other view controllers. This is the root of object composition.

References to `Composition Root` pattern: 
http://blog.ploeh.dk/2011/07/28/CompositionRoot/
Books:
Dependency Injection in .NET .pdf
Adaptive Code via C# Agile coding with design patterns and SOLID principles
