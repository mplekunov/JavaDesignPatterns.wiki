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
Let's say we have a business case of fast-food restaurant where a typical meal could be a burger and a cold drink. Burger could be either a Veg Burger or Chicken Burger and will be packed by a wrapper. Cold drink could be either a coke or pepsi and will be packed in a bottle. We are going to create an Item interface representing food items such as burgers and cold drinks and concrete classes implementing the Item interface and Packaging interface representing packaging of food items and concrete classes implementing the Packaging interface as burger would be packed in wrapper and cold drink would be packed as bottle. We would then create a Meal class having ArrayList of Item and MealBuilder to build different types of Meal objects by combining Item. UML Diagram:

![](https://i.imgur.com/kfWKOhW.png)

### My observations
Well, this one is not as simple as others, or at least an example is rather more sophisticating looking. Anyway, I think the idea is much simpler than it looks like. So, basically speaking, let's say we have several Meal variations. If those Meals are like meals in restaurant Menu, that would mean we will use the same meals variation many times. As such, instantiation of Meal object directly won't make much sense and will only complicate maintainability of the code. Because of that we have to add an additional layer of abstraction, in the form of MealBuilder class that would basically have "recipe" for the specific meal already prepared (which will also mean that anytime we will want to change the recipe we will be able to do that in one place, hence the maintainability). Now, when it comes to other parts... Using Item interface, instead of specific items like VegBurger/Coke/etc. also helps us with maintainability and scalability of the program (anytime we will need to add a "new" item we can just create a class of that item and implement it using already defined interface). Same thing goes for Packaging interface. As for the usage of abstract classes in Burger and ColdDrink, my guess is that it helps with flexibility of the class... Since Abstract Classes allow us having not only public abstract methods but also non-public/non-abstract methods, it gives us an ability to make a "flexible" non-instantiable class that can be used as both blueprint for the main classes and as a base class (for sub classes). 

## Pattern 5: Prototype Pattern

Prototype pattern refers to creating a duplicate object while keeping performance in mind. It involves implementing a prototype interface which tells to create a clone of the current object. It's often used when creation of object directly is costly. For example, an object is to be created after a costly database operation. We can cache the object, returns its clone on next request and update the database as and when needed thus reducing database calls.

### Implementation
Let's create an abstract class Shape and concrete classes extending the Shape class. A class ShapeCache is defined as a next step which stores shape objects in Hashtable and returns their clone when requested. UML Diagram:

![](https://i.imgur.com/oDrRYgA.png)

### My observations
This one is a bit tricky because I still can't wrap my head around it... I think the problem is in the Shape object from getShape method... So, basically, since java doesn't have "return by reference", every thing it "returns" is returned by value. So when we "find" an object inside of the cached shapeMap we can't return that object specifically, rather we are returning a copy of that object... now, depending on the object, the creation of the copy of that object might be quite performance heavy operation... and because of that, rather than returning an object (which would require a creation of a new object) we can return a "clone" of that object. One important thing to notice is that our Shape abstract class should implement Cloneable interface... The thing is, in java there are such interfaces as marker interface (empty interface without methods and fields) and those interfaces help "Object" class to figure out if class can use some methods or not (because every class is a sub class of an Object). In our case, we need clone method which is implemented in Object but in order to get an access to it in our class we have to "implement" Cloneable interface so it would basically tell an Object class that we have a permission to use clone method.

## Pattern 6: 


