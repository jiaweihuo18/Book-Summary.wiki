Checking the **Use Core Data** box will cause Xcode to generate boilerplate code for what’s known as an NSPersistentContainer in **AppDelegate.swift**.

The _NSPersistentContainer_ consists of a set of objects that facilitate saving and retrieving information from Core Data.

You’ll come across the word managed quite a bit in this book. If you see “managed” in the name of a class, such as in NSManagedObjectContext, chances are you are dealing with a Core Data class. “Managed” refers to Core Data’s management of the life cycle of Core Data objects.

An **entity** is a class definition in Core Data. The classic example is an Employee or a Company. In a relational database, an entity corresponds to a table.

An **attribute** is a piece of information attached to a particular entity. For example, an Employee entity could have attributes for the employee’s name, position and salary. In a database, an attribute corresponds to a particular field in a table.

A **relationship** is a link between multiple entities. In Core Data, relationships between two entities are called **to-one relationships**, while those between one and many entities are called **to-many relationships**. For example, a Manager can have a to-many relationship with a set of employees, whereas an individual Employee will usually have a to-one relationship with his manager.

_NSManagedObject_ represents a single object stored in Core Data; you must use it to create, edit, save and delete from your Core Data persistent store. As you’ll see shortly, _NSManagedObject_ is a shape-shifter. It can take the form of any entity in your Data Model, appropriating whatever attributes and relationships you defined.

Note how you grab the name attribute from the _NSManagedObject_.
```swift
cell.textLabel?.text = person.value(forKeyPath: "name") as? String
```
As it turns out, _NSManagedObject_ doesn’t know about the name attribute you defined in your Data Model, so there’s no way of accessing it directly with a property. The only way Core Data provides to read the value is **key-value coding**, commonly referred to as KVC. KVC is a mechanism in Foundation for accessing an object’s properties indirectly using strings. In this case, KVC makes _NSMangedObject_ behave more or less like a dictionary at runtime. Key-value coding is available to all classes inheriting from _NSObject_.

Before you can save or retrieve anything from your Core Data store, you first need to get your hands on an _NSManagedObjectContext_. You can consider a managed object context as an in-memory “scratchpad” for working with managed objects.
Think of saving a new managed object to Core Data as a two-step process: first, you insert a new managed object into a managed object context; then, after you’re happy with your shiny new managed object, you “commit” the changes in your managed object context to save it to disk.
You create a new managed object and insert it into the managed object context.
```swift
let entity = NSEntityDescription.entity(forEntityName: "Person", in: managedContext)!
let person = NSManagedObject(entity: entity, insertInto: managedContext)
```

With an _NSManagedObject_ in hand, you set the name attribute using key-value coding.
```swift
person.setValue(name, forKeyPath: "name")
```

_NSFetchRequest_ is the class responsible for fetching from Core Data. Fetch requests have several qualifiers used to refine the set of results returned. Also note _NSFetchRequest_ is a generic type. This use of generics specifies a fetch request’s expected return type, in this case _NSManagedObject_.
```swift
let fetchRequest = NSFetchRequest<NSManagedObject>(entityName: "Person")
do {
    people = try managedContext.fetch(fetchRequest)
  } catch let error as NSError {
    print("Could not fetch. \(error), \(error.userInfo)")
  }
}
```

Subclassing NSManagedObject to make your own classes for each entity. This creates a direct one-to-one mapping between entities in the data model editor and classes in your code. It means in some parts of your code, you can work with objects and properties without worrying too much about the Core Data side of things. 

## Types
• String maps to String?
• Integer 16 maps to Int16
• Integer 32 maps to Int32
• Integer 64 maps to Int64
• Float maps to Float
• Double maps to Double
• Boolean maps to Bool
• Decimal maps to NSDecimalNumber?
• Date maps to NSDate?
• URI maps to URL?
• UUID maps to UUID?
• Binary data maps to NSData?
• Transformable maps to NSObject?
Similar to @dynamic in Objective-C, the @NSManaged attribute informs the Swift compiler the backing store and implementation of a property will be provided at runtime instead of compile time. The normal pattern is for a property to be backed by an instance variable in memory. A property on a managed object is different: It’s backed by the managed object context, so the source of the data is not known at compile time.
Range for 16-bit integer: -32768 to 32767
Range for 32-bit integer: –2147483648 to 2147483647
Range for 64-bit integer: –9223372036854775808 to 9223372036854775807


Core Data provides the option of storing arbitrary blobs of binary data directly in your data model. These could be anything from images, to PDF files, to anything that can be serialized into zeroes and ones.
Storing a large amount of binary data in the same SQLite database as your other attributes will likely impact your app’s performance. That means a giant binary blob would be loaded into memory each time you access an entity, even if you only need to access its name!
Luckily, Core Data anticipates this problem. With the photoData attribute selected, open the **Attributes Inspector** and check the **Allows External Storage** option. When you enable **Allows External Storage**, Core Data heuristically decides on a per- value basis if it should save the data directly in the database or store a URI that points to a separate file.
You can save any data type to Core Data (even ones you define) using the Transformable type as long as your type conforms to the NSCoding protocol.

Set the **Codegen** dropdown to **Manual/None**. Make sure you change this code generation setting before your first compilation after you add the Bowtie entity to the model. If you set the code generation setting after your first compilation, you’ll have two versions of the managed object subclass: one in derived data and a second one in your source code. If this happens, you’ll run into problems when you try to compile again.

In object-oriented parlance, an object is a set of **values** and a set of **operations** defined on those values. t. In this case, Xcode separates the two into two separate files. The values (i.e. the properties that correspond to the Bowtie attributes in your data model) are in **Bowtie+CoreDataProperties.swift** whereas the operations are in the currently empty **Bowtie+CoreDataClass.swift**. If your Bowtie entity changes, you can go to **Editor\Create NSManagedObject Subclass...** one more time to re-generate **BowTie+CoreDataProperties.swift**. The second time you do this, you won’t re-generate **Bowtie+CoreDataClass.swift** so you don’t have to worry about overwriting any methods you add in there. In fact, this is the primary reason why Core Data generates two files instead of one, as it used to do in previous versions of iOS.

## Data validation in Core Data
Attribute validation is one of the few exceptions. If you add it to your app after shipping, you don’t have to version your data model.
Validation kicks in immediately after you call _save()_ on your managed object context.
The _userInfo_ dictionary that comes with the error contains all kinds of useful information about why Core Data aborted your save operation. 
```swift
catch let error as NSError {
    print("Could not save \(error), \(error.userInfo)")
  }
```
What you do with this error, however, is entirely up to you. Could track back the error type by error code.
```swift
catch let error as NSError {
    if error.domain == NSCocoaErrorDomain &&
      (error.code == NSValidationNumberTooLargeError ||
        error.code == NSValidationNumberTooSmallError) {
      rate(currentBowtie)
      } else {
      print("Could not save \(error), \(error.userInfo)")
    }
} }
```

## Core Data stack
The stack is made up of four Core Data classes: 
• _NSManagedObjectModel_
• _NSPersistentStore_
• _NSPersistentStoreCoordinator_
• _NSManagedObjectContext_

The _NSManagedObjectModel_ represents each object type in your app’s data model, the properties they can have, and the relationships between them. Other parts of the Core Data stack use the model to create objects, store properties and save data.The visual editor creates and edits an **xcdatamodel** file. There’s a special compiler, _momc_, that compiles the model file into a set of files in a **momd** folder.

_NSPersistentStore_ reads and writes data to whichever storage method you’ve decided to use. Core Data provides four types of _NSPersistentStore_ out of the box: three atomic and one non-atomic.An **atomic** persistent store needs to be completely deserialized and loaded into memory before you can make any read or write operations. In contrast, a **non-atomic** persistent store can load chunks of itself onto memory as needed.

_NSPersistentStoreCoordinator_ is the bridge between the managed object model and the persistent store. It’s responsible for using the model and the persistent stores to do most of the hard work in Core Data. It understands the _NSManagedObjectModel_ and knows how to send information to, and fetch information from, the _NSPersistentStore_. If you have multiple persistent stores, the persistent store coordinator presents a unified interface to the managed context. As far as the managed context is concerned, it always interacts with a single, aggregate persistent store.

A context is an in-memory scratchpad for working with your managed objects. You do all of the work with your Core Data objects within a managed object context. Any changes you make won’t affect the underlying data on disk until you call save() on the context.

The name of this class is NSPersistentContainer and as its name implies, it’s a container that holds everything together. Instead of wasting your time writing boilerplate code to wire up all four stack components together, you can simply initialize an NSPersistentContainer, load its persistent stores, and you’re good to go.

## Core Data store types
1. NSQLiteStoreType is backed by an SQLite database. It’s the only non-atomic store type Core Data supports out of the box, giving it a lightweight and efficient memory footprint. This makes it the best choice for most iOS projects. Xcode’s Core Data template uses this store type by default.
2. NSXMLStoreType is backed by an XML file, making it the most human-readable of all the store types. This store type is atomic, so it can have a large memory footprint. NSXMLStoreType is only available on OS X.
3. NSBinaryStoreType is backed by a binary data file. Like NSXMLStoreType, it’s also an atomic store, so the entire binary file must be loaded onto memory before you can do anything with it. You’ll rarely find this type of persistent store in real-world applications.
4. NSInMemoryStoreType is the in-memory persistent store type. In a way, this store type is not really persistent. Terminate the app or turn off your phone, and the data stored in an in-memory store type disappears into thin air. Although this may seem to defeat the purpose of Core Data, in-memory persistent stores can be helpful for unit testing and some types of caching.


## The managed object context
* The context manages the lifecycle of the objects it creates or fetches. This lifecycle management includes powerful features such as faulting, inverse relationship handling and validation.
* A managed object cannot exist without an associated context. In fact, a managed object and its context are so tightly coupled that every managed object keeps a reference to its context, which can be accessed like so:
```swift
let managedContext = employee.managedObjectContext
```
* Contexts are very territorial; once a managed object has associated with a particular context, it will remain associated with the same context for the duration of its lifecycle.
* An application can use more than one context — most non-trivial Core Data applications fall into this category. Since a context is an in-memory scratch pad for what’s on disk, you can actually load the same Core Data object onto two different contexts simultaneously.
* A context is not thread-safe. The same goes for a managed object — you can only interact with contexts and managed objects on the same thread in which they were created.

Set up a lazily instantiated _NSPersistentContainer_, passing the modelName you stored during initialization. The only other thing you need to do is call _loadPersistentStores(completionHandler:)_ on the persistent container (despite the appearance of the completion handler, this method doesn’t run asynchronously by default).
```swift
import CoreData
class CoreDataStack {
  private let modelName: String
  lazy var managedContext: NSManagedObjectContext = {
  return self.storeContainer.viewContext
}()
  init(modelName: String) {
    self.modelName = modelName
  }
  private lazy var storeContainer: NSPersistentContainer = {
    let container = NSPersistentContainer(name: self.modelName)
    container.loadPersistentStores {
      (storeDescription, error) in
      if let error = error as NSError? {
        print("Unresolved error \(error), \(error.userInfo)")
      }
    }
    return container
  }()

func saveContext () {
  guard managedContext.hasChanges else { return }
  do {
    try managedContext.save()
  } catch let error as NSError {
    print("Unresolved error \(error), \(error.userInfo)")
  }
}
}
```

## Modeling your data
Add a new relationship and name it walks. Set the destination to Walk. You can think of the destination as the receiving end of a relationship -> with the walks relationship selected, open the Data Model Inspector -> Click on the Type dropdown, select To Many and check Ordered. This means one dog can have many walks and the order of the walks matters, since you’ll be displaying the walks sorted by date -> Select the Walk entity and create an inverse relationship back to Dog. Set the destination as dog and the inverse as walks

The to-many relationship from Dog to Walk is represented with a double arrow. Walk points back to Dog with a single arrow, indicating a to-one relationship.

Core Data represents to-many relationships using sets, not arrays. Because you made the walks relationship ordered, you’ve got an _NSOrderedSet_. _NSSet_ seems like an odd choice, doesn’t it? Unlike arrays, sets don’t allow accessing their members by index. In fact, there’s no ordering at all! Core Data uses **NSSet** because a set forces uniqueness in its members. The same object can’t feature more than once in a to-many relationship. If you need to access individual objects by index, you can check the **Ordered** checkbox in the visual editor, as you’ve done here. Core Data will then represent the relationship as an _NSOrderedSet_.

## Fetching
five different ways to get hold of a fetch request
```swift
// 1
let fetchRequest1 = NSFetchRequest<Venue>()
let entity =
  NSEntityDescription.entity(forEntityName: "Venue",
                             in: managedContext)!
fetchRequest1.entity = entity
// 2
let fetchRequest2 = NSFetchRequest<Venue>(entityName: "Venue")
// 3
let fetchRequest3: NSFetchRequest<Venue> = Venue.fetchRequest()
// 4
let fetchRequest4 =
  managedObjectModel.fetchRequestTemplate(forName: "venueFR")
// 5
let fetchRequest5 =
  managedObjectModel.fetchRequestFromTemplate(
    withName: "venueFR",
    substitutionVariables: ["NAME" : "Vivi Bubble Tea"])
```
* You initialize an instance of _NSFetchRequest_ as generic type: _NSFetchRequest<Venue>_. At a minimum, you must specify an _NSEntityDescription_ for the fetch request. In this case, the entity is _Venue_. You initialize an instance of _NSEntityDescription_ and use it to set the fetch request’s entity property.
* Here you use _NSFetchRequest_’s convenience initializer. It initializes a new fetch request and sets its entity property in one step. You simply need to provide a string for the entity name rather than a full-fledged _NSEntityDescription_.
* Just as the second example was a contraction of the first, the third is a contraction of the second. When you generate an _NSManagedObject_ subclass, this step also generates a class method that returns an _NSFetchRequest_ already set up to fetch corresponding entity types. This is where _Venue.fetchRequest()_ comes from. This code lives in **Venue+CoreDataProperties.swift**.
* In the fourth example, you retrieve your fetch request from your _NSManagedObjectModel_. You can configure and store commonly used fetch requests in Xcode’s data model editor.
* The last case is similar to the fourth. Retrieve a fetch request from your managed object model, but this time, you pass in some extra variables. These “substitution” variables are used in a predicate to refine your fetched results.
In case you didn't know, NSFetchRequest is a generic type. If you inspect NSFetchRequest's initializer, you'll notice it takes in type as a parameter _<ResultType : NSFetchRequestResult>_. ResultType specifies the type of objects you expect as a result of the fetch request. For example, if you're expecting an array of Venue objects, the result of the fetch request is now going to be [Venue] instead of [Any]. This is helpful because you don't have to cast down to [Venue] anymore.
```swift
```
```swift
```
```swift
```
```swift
```
```swift
```
```swift
```
```swift
```
```swift
```
```swift
```
```swift
```
```swift
```
