## Pattern 6: Adapter Pattern

Adapter pattern involves a single class which is responsible to join functionalities of independent or incompatible interfaces. For example, a USB-C to HDMI hub can be considered as an adapter between a USB-C interface and HDMI interface. 

### Implementation
Let's say we have a MediaPlayer interface and concrete class AudioPlayer implementing the MediaPlayer interface. AudioPlayer can play mp3 format audio files by default. Let's assume we also have another interface AdvancedMediaPlayer and concrete classes implementing the AdvancedMediaPlayer interface. These classes can play vlc and mp4 format files. We want to make AudioPlayer to play other formats as well. To attain this, we have created an adapter class MediaAdapter which implements the MediaPlayer interface and uses AdvancedMediaPlayer objects to play the required format. AudioPlayer uses the adapter class MediaAdapter passing it the desired audio type without knowing the actual class which can play the desired format.

![](https://i.imgur.com/cjnTVc7.png) 

### My observations
So, the main idea is focused on development of "digital" variant of adapter... The adapter pattern looks like a physical adapter, works like a physical adapter, feels like a physical adapter and even smells like a physical adapter... There is nothing else to it, we are just creating a design pattern while keeping in mind the properties of physical adapter. Small note, it's worth looking at the implementation. AudioPlayer only knows about existence of an interface "Media Adapter" and the "type" of file it can play. It has no idea about actual implementation of MediaAdapter and it doesn't know about existence of concrete classes that implements AdvancedAudioPlayer interface.

## Pattern 7: Bridge Pattern

Bridge Patter involves an interface which acts as a bridge which makes the functionality of concrete classes independent from interface implementer classes. Both types of classes can be altered structurally without affecting each other.

### Implementation
Let's say we have a DrawAPI interface which is acting as a bridge implementer and concrete classes RedCircle, GreenCircle implementing the DrawAPI interface, Shape is an abstract class and will use object of DrawAPI.

![](https://i.imgur.com/HI9L1vf.png)

### My observations
We have our abstract class which abstracts implementation of shapes from interface that user will use. That way we can create different kind of shapes, like circle, square, oval etc. Now, if we want to add some functionality to our existing concrete classes which extends Shape, we have basically two ways. The first one would be editing the concrete class, which is a bad practice because we not always have an access to the source code of that class (when it comes as a compiled library as an example). The second one would be creating an interface which will be acting as a "bridge" extending the functionality of those concrete classes available through different interface. So, the idea is simple because we basically abstract an "abstraction" from implementation. 

## Pattern 8: Filter Pattern

Filter Pattern or Criteria Pattern enables developers to filter a set of objects using different criteria and chaining them in a decoupled way through logical operations. 

### Implementation
Let's say we want to create a Person object, Criteria interface and concrete classes implementing this interface to filter list of Person objects. Then we will be able to filet list of Person objects based on various criteria and their combinations using Criteria objects.

![](https://i.imgur.com/soZCRuX.png)

### My observations
I think this pattern is one of the most useful ones because we can have logic regarding each criteria implemented inside of each individual concrete class, so it adds an abstraction. If we will ever need to modify that logic, we can do so in their respective class, if we will ever need to add some new filter, we can also do that by creating new concrete class which will be implementing same Criteria interface. 

## Pattern 9: Composite Pattern

Composite Pattern is used when we need to treat a group of objects in a similar way as single object. It composes objects in term of a tree structure to represent part as well as whole hierarchy. It creates a class that contains group of its own objects. This class provides ways to modify its group of same objects.

### Implementation
Let's say we have a class Employee which acts as composite pattern actor class. Then we can use Employee class to add department level hierarchy and print all employees.

![](https://i.imgur.com/jd7ksfn.png)

### My observations
I think it's one of the most useful patterns as it helps to avoid creation of useless "classification" classes that you would need to create otherwise in order to implement the same feature. In case of an employee, we would need to create different classes like CEO, Clerk and etc. if it wasn't for this pattern. This would mean that we would just end up having too many useless classes to maintain. 

## Pattern 10: Decorator Pattern

Decorator patterns allows a user to add new functionality to an existing object without altering its structure. It creates a decorator class which wraps the original class and provides additional functionality keeping class methods signature intact.

### Implementation
Let's create a Shape interface and concrete classes implementing the Shape interface. We will then create an abstract decorator class ShapeDecorator implementing the Shape interface and having Shape object as its instance variable.

![](https://i.imgur.com/IOu7mSm.png) 

### My observation 
This pattern looks like modified Adapter Pattern, though in this case we don't use one single interface to create a connection between two different interface, rather we encapsulate already existing features into the new interface and use new interface when it's needed.

## Pattern 11: Facade Pattern

Facade Pattern helps to hide complexities of the system and provides an interface to the client using which the client can access the system. This pattern involves a single class which provides simplified methods required by client and delegates calls to methods of existing system classes.

### Implementation
We are going to create a Shape interface and concrete classes implementing the Shape interface. A facade classShapeMaker is defined as a next step. ShapeMaker class uses he concrete classes to delegate user calls to these classes.

![](https://i.imgur.com/MGumO4g.png)

### My observation
It looks painfully similar to the Factory Pattern. The difference is that in the Factory Pattern we return an object because... well... it's a Creational Pattern. Here, however, we doesn't return anything and just do what needs to be done under the hood without giving away implementation or the location of an engine (I guess that's where the name Facade comes from)

## Pattern 12: Flyweight Pattern

Flyweight Pattern is used to reduce the number of objects created and to decrease memory footprint and increase performance. It tries to reuse already existing similar kind objects by storing them and creates new objects when no matching object is found.

### Implementation
We are going to create a Shape interface and create class Circle implementing the Shape interface. A factory class ShapeFactory is defined as a next step. ShapeFactory has a HashMap of Circle having key as color of the Circle object. Whenever a request comes to create a circle of particular color to ShapeFactory, it checks the circle object in its HashMap, if object of Circle found, that object is returned, otherwise a new object is created, stored in hashmap for future use, and returned to client.

![](https://i.imgur.com/4RG8kEL.png)

### My observations
The bigger the class the more performance impact it will cause during the process of object creation. As such, we can basically cache all objects that we do create and then, when we create some new object the properties of which already exist in another object we can easily use the cached objects instead. Looking for that object in the HashMap will have less performance impact compared to instantiation of the object.


## Pattern 13: Proxy Pattern

Proxy Pattern is all about having a class that represents functionality of another class. We create object having original object to interface its functionality to outer world.

### Implementation
We are going to create an Image interface and concrete classes implementing the Image interface. ProxyImage is a proxy class to reduce memory footprint of RealImage object loading. 

![](https://i.imgur.com/lw6oWD2.png)




