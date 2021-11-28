## Pattern 1: Factory Pattern

Factory pattern is used to create an object without exposing the creation logic to the client and refer to newly created object using a common interface.

Implementation of the Factory Pattern is going to be show under "factory" package.

### Implementation:
Let's say we have a Shape interface that is going to be implemented by concrete classes Square/Circle/Rectangle (concrete class is a class which has an implementation for all of its methods). We also will have a "factory class" which is going to be called ShapeFactory.

Now, the idea is that we can pass the name of the object we want to create as a string ("Circle"/"Square"/"Rectangle") to one of the ShapeFactory methods (let's call it getShape() method) which will return a Shape object.

### My observation:
I think factory can be very useful because they provide additional layer of flexibility and maintainability to the code... Let's say, sometime in the future, we will want to use "Circle" instead of, for example, "Square" (let's assume we are having some program which uses Square object). Without factory class we would need to heavily utilize that helpful "Ctrl + F" shortcut... and I'm not even talking about all pain in the ass of finding out which classes actually use the "Circle" class... With factory class, however, the only thing we would need to do would be changing the string we use as an argument to the method call which is much more painless. Now, when it comes to flexibility, we can add as many addition shapes as we want to... we can have 32 additional shapes in our "factory class" and the only thing other developer will be worrying about is remembering names of the shapes and that's it. They also would not need to worry about looking at the actual implementation because it's all going to be hidden under a layer of abstraction provided by the Shape interface and additionally to that, the creation of all of those objects will also be stored in one place "factory class"