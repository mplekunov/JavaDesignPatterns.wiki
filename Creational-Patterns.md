## Pattern 1: Factory Pattern

Factory pattern is used to create an object without exposing the creation logic to the client and refer to newly created object using a common interface.

### Implementation
Let's say we have a Shape interface that is going to be implemented by concrete classes Square/Circle/Rectangle (concrete class is a class which has an implementation for all of its methods). We also will have a "factory class" which is going to be called ShapeFactory.

Now, the idea is that we can pass the name of the object we want to create as a string ("Circle"/"Square"/"Rectangle") to one of the ShapeFactory methods (let's call it getShape() method) which will return a Shape object.

### My observations
I think factory can be very useful because they provide additional layer of flexibility and maintainability to the code... Let's say, sometime in the future, we will want to use "Circle" instead of, for example, "Square" (let's assume we are having some program which uses Square object). Without factory class we would need to heavily utilize that helpful "Ctrl + F" shortcut... and I'm not even talking about all pain in the ass of finding out which classes actually use the "Circle" class... With factory class, however, the only thing we would need to do would be changing the string we use as an argument to the method call which is much more painless. Now, when it comes to flexibility, we can add as many addition shapes as we want to... we can have 32 additional shapes in our "factory class" and the only thing other developer will be worrying about is remembering names of the shapes and that's it. They also would not need to worry about looking at the actual implementation because it's all going to be hidden under a layer of abstraction provided by the Shape interface and additionally to that, the creation of all of those objects will also be stored in one place "factory class"

## Pattern 2: Abstract Factory Pattern

Abstract Factory patterns are basically a factory of factories which are also called "super-factories". In Abstract Factory pattern an interface is responsible for creating a factory of related objects without explicitly specifying their classes.

### Implementation
Essentially it's the same pattern as Factory pattern, the main difference is that we are putting small Factory patterns into one big Abstract Factory which we can use to call needed small factory. In our case, let's say we want to add Rounded shapes and we want to use another Factory pattern for rounded shapes. Now, in order to "ease" the usage of our API we can create an Abstract class (a class that cannot be instantiated -- similar to interface -- but can have private methods/fields and can have one or zero abstract methods - method without implementation) and make our ShapeFactory and RoundedShapeFactory implement it. Then, we can create a FactoryProducer class which will be responsible for providing user with "required" factory, depending on whether they need rounded shape or not. UML Diagram:

![](https://i.imgur.com/2waaEuZ.png)

### My observations
So, from my current understanding, the idea is quite simple. We basically create an additional layer of abstraction to A: hide an implementation of both Factories from the user, and B: ease the maintainability of the code by applying the same idea we used in our "simple" Factory pattern towards Abstract Factory pattern.  

## Pattern 3: Singleton Pattern

Singleton pattern involves a single class which is responsible to create an object while making sure that only single objects gets created. This class provides a way to access its only object which can be accessed directly without need to instantiate the object of the class.

### Implementation
Let's create a SingleObject class which will have its constructor as private and have a static instance of itself. A SingleObject class will provide a public static method which will return its own stored instance. UML Diagram:

![](https://i.imgur.com/5fO7jCj.png)

### My observations
Once again, implementation is quite straightforward. We basically create a class and restrict its ability to be instantiated... and it's instantiated at the moment of object creation, so, as soon as we create an object of Singleton we "automatically" create an instance of that object. The creation of an object is thread safe, but if we have a big class, there could be an impact on application performance. In order to create a thread safe object without having a performance impact a "Double Checked Locking" pattern can be used.

## Pattern 4: Builder Pattern

Builder pattern builds a complex object using simple objects and using a step by step approach. The builder is independent of other objects.

### Implementation
