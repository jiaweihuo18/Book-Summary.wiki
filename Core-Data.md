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
You can store frequently used fetch requests right in the data model. Not only does this make them easier to access, but you also get the benefit of using a GUI-based tool to set up the fetch request parameters. Add Entity -> Add Fetch Request -> click on the newly created fetch request on the left-hand sidebar to change its name -> if you wanted to refine your fetch request with an additional predicate, you could also add conditions from the fetch request editor
To retrieve the managed object model, you have to go through the managed context’s persistent store coordinator. A drawback of stored fetch requests is that there is no way to specify a sort order for the results. Therefore, the list of venues you saw may have been in a different order than in the book.
```swift
guard let model = coreDataStack.managedContext.persistentStoreCoordinator?.managedObjectModel,
  let fetchRequest = model.fetchRequestTemplate(forName: "FetchRequest") as? NSFetchRequest<Venue> else {
return
}
```

## Fetching different result types
You can use it to fetch individual values, compute statistics on your data such as the average, minimum, maximum, and more. The default value, _.managedObjectResultType_. Here are all the possible values for a fetch request’s resultType:
• _.managedObjectResultType_: Returns managed objects (default value).
• _.countResultType_: Returns the count of the objects matching the fetch request.
• _.dictionaryResultType_: This is a catch-all return type for returning the results of different calculations.
• _.managedObjectIDResultType_: Returns unique identifiers instead of full-fledged managed objects.

Returning a count
```swift
lazy var cheapVenuePredicate: NSPredicate = {
  return NSPredicate(format: "%K == %@", #keyPath(Venue.priceInfo.priceCategory), "$")
}()
```
_NSPredicate_ supports string-based key paths. This is why you can drill down from the _Venue_ entity into the _PriceInfo_ entity using _priceInfo.priceCategory_, and use the _#keyPath_ keyword to get safe, compile-time checked values for the key path.
```swift
let fetchRequest = NSFetchRequest<NSNumber>(entityName: "Venue")
    fetchRequest.resultType = .countResultType
    fetchRequest.predicate = cheapVenuePredicate
do {
      let countResult =
        try coreDataStack.managedContext.fetch(fetchRequest)
      let count = countResult.first!.intValue
      firstPriceCategoryLabel.text =
        "\(count) bubble tea places"
    } catch let error as NSError {
      print("Count not fetch \(error), \(error.userInfo)")
    }
}
```
Notice that for this to work correctly, the fetch request's type parameter has to be _NSNumber_, not _Venue_. When you set a fetch result’s result type to _.countResultType_, the return value becomes a Swift array containing a single _NSNumber_. Fetching counts instead of objects is mainly a performance optimization. Would you prefer Core Data gave you the number 8,300,000 (an integer) or an array of 8,300,000 records?

Alternate way to fetch a count
```swift
do {
    let countResult = try coreDataStack.managedContext.fetch(fetchRequest)
    let count = countResult.first!.intValue
    secondPriceCategoryLabel.text = "\(count) bubble tea places"
  } catch let error as NSError {
    print("Count not fetch \(error), \(error.userInfo)")
  }
}
```

## Performing calculations with fetch requests
For a comprehensive list, check out Apple’s documentation for _NSExpression_.
```swift
// 1 specify the type to be dictionary result type
  let fetchRequest = NSFetchRequest<NSDictionary>(entityName: "Venue")
  fetchRequest.resultType = .dictionaryResultType
// 2 create a expression description and give it a name
  let sumExpressionDesc = NSExpressionDescription()
  sumExpressionDesc.name = "sumDeals"
// 3 create an expression for key path and add expression to expression description then specify the result type
  let specialCountExp = NSExpression(forKeyPath: #keyPath(Venue.specialCount))
  sumExpressionDesc.expression = NSExpression(forFunction: "sum:", arguments: [specialCountExp])
  sumExpressionDesc.expressionResultType = .integer32AttributeType
// 4 add expression description to the fetch request
  fetchRequest.propertiesToFetch = [sumExpressionDesc]
// 5
  do {
    let results =
      try coreDataStack.managedContext.fetch(fetchRequest)
    let resultDict = results.first!
    let numDeals = resultDict["sumDeals"]!
    numDealsLabel.text = "\(numDeals) total deals"
  } catch let error as NSError {
    print("Count not fetch \(error), \(error.userInfo)")
  }
}
```
_NSFetchRequest_ supports fetching batches. You can use the properties _fetchBatchSize_, _fetchLimit_ and _fetchOffset_ to control the batching behavior. Core Data also tries to minimize its memory consumption for you by using a technique called **faulting**. A fault is a placeholder object representing a managed object that hasn’t yet been fully brought into memory. You can string two simple predicates into one compound predicate by using the class _NSCompoundPredicate_.

## Sorting fetched results
Another powerful feature of _NSFetchRequest_ is its ability to sort fetched results for you. It does this by using yet another handy _Foundation_ class, _NSSortDescriptor_.
```swift
lazy var nameSortDescriptor: NSSortDescriptor = {
  let compareSelector = #selector(NSString.localizedStandardCompare(_:))
  return NSSortDescriptor(key: #keyPath(Venue.name),
}()
ascending: true,
selector: compareSelector)
lazy var distanceSortDescriptor: NSSortDescriptor = {
  return NSSortDescriptor(
    key: #keyPath(Venue.location.distance),
    ascending: true)
}()
lazy var priceSortDescriptor: NSSortDescriptor = {
  return NSSortDescriptor(
    key: #keyPath(Venue.priceInfo.priceCategory),
    ascending: true)
}()
```
To initialize an instance of _NSSortDescriptor_ you need three things: a key path to specify the attribute which you want to sort, a specification of whether the sort is ascending or descending and an optional selector to perform the comparison operation. If you’ve worked with _NSSortDescriptor_ before, then you probably know there’s a block-based API that takes a comparator instead of a selector. Unfortunately, Core Data doesn’t support this method of defining a sort descriptor. The same thing goes for the block-based method of defining an _NSPredicate_. Core Data doesn’t support this either. The reason is filtering and sorting happens in the SQLite database, so the predicate/sort descriptor has to match nicely to something that can be written as a SQLite statement. Any time you’re sorting user-facing strings, Apple recommends that you pass in _NSString.localizedStandardCompare(_:)_ to sort according to the language rules of the current locale. This means sort will “just work” and do the right thing for languages with special characters. 

## Asynchronous fetching
```swift
override func viewDidLoad() {
  super.viewDidLoad()
// 1 asynchronous fetch request does not replace the regular fetch request. Think of it as a wrapper.
  let venueFetchRequest: NSFetchRequest<Venue> = Venue.fetchRequest()
  fetchRequest = venueFetchRequest
// 2 to create an NSAsynchronousFetchRequest you need two things: a plain old NSFetchRequest and a completion handler. Your fetched venues are contained in NSAsynchronousFetchResult’s finalResult property.
  asyncFetchRequest =
    NSAsynchronousFetchRequest<Venue>(fetchRequest: venueFetchRequest) {
      [unowned self] (result: NSAsynchronousFetchResult) in
      guard let venues = result.finalResult else {
return
}
      self.venues = venues
      self.tableView.reloadData()
  }
// 3 specifying the completion handler is not enough! You still have to execute the asynchronous fetch request. As an added bonus to this API, you can cancel the fetch request with NSAsynchronousFetchResult’s cancel() method.
  do {
    guard let asyncFetchRequest = asyncFetchRequest else {
return
    }
    try coreDataStack.managedContext.execute(asyncFetchRequest)
    // Returns immediately, cancel here if you want
  } catch let error as NSError {
    print("Could not fetch \(error), \(error.userInfo)")
  }
}
```

## Batch updates: no fetching require
Sometimes the only reason you fetch objects from Core Data is to change a single attribute. Then, after you make your changes, you have to commit the Core Data objects back to the persistent store and call it a day. No amount of tweaking your fetch request would save your user from having to stare at a spinner for a long, long time. There has been new way to update Core Data objects without having to fetch anything into memory: _batch updates_. The new technique bypasses the _NSManagedObjectContext_ and goes straight to the persistent store. 

Create an instance of _NSBatchUpdateRequest_ with the entity you want to update -> set up your batch update request by setting _propertiesToUpdate_ to a dictionary that contains the key path of the attribute you want to update, _favorite_, and its new value, _true_ -> set _affectedStores_ to your persistent store coordinator’s _persistentStores_ array -> set the result type to return a count -> execute your batch update request
```swift
let batchUpdate = NSBatchUpdateRequest(entityName: "Venue")
batchUpdate.propertiesToUpdate = [#keyPath(Venue.favorite) : true]
batchUpdate.affectedStores = coreDataStack.managedContext.persistentStoreCoordinator?.persistentStores
batchUpdate.resultType = .updatedObjectsCountResultType
do {
  let batchResult =
    try coreDataStack.managedContext.execute(batchUpdate) as! NSBatchUpdateResult
  print("Records updated \(batchResult.result!)")
} catch let error as NSError {
  print("Could not update \(error), \(error.userInfo)")
}
```
You shouldn’t have to to load objects into memory just to delete them, particularly if you’re handling a large number of them. As of iOS 9, you've had _NSBatchDeleteRequest_ for this purpose.


Since you’re sidestepping your _NSManagedObjectContext_, you won’t get any validation if you use a batch update request or a batch delete request. Your changes also won’t be reflected in your managed context. Make sure you’re sanitizing and validating your data properly before using a persistent store request!

## FetchedResultsController
There is a potential for a close connection between UITableView and Core Data they penned a class to formalize this bond: _NSFetchedResultsController_. As the name suggests, _NSFetchedResultsController_ is a controller, but it's not a view controller. It has no user interface. Its purpose is to make developers’ lives easier by abstracting away much of the code needed to synchronize a table view with a data source backed by Core Data. Set up an _NSFetchedResultsController_ correctly, and your table will “magically” mimic its data source without you have to write more than a few lines of code. 

Like _NSFetchRequest_, _NSFetchedResultsController_ requires a generic type parameter.
The initializer method for a fetched results controller takes four parameters:
* the fetch request
* an instance of _NSManagedObjectContext_ to execute the fetch
* sectionNameKeyPath
* cacheName
```swift
lazy var fetchedResultsController:
  NSFetchedResultsController<Team> = {
  // 1 The fetched results controller handles the coordination between Core Data and your table view, but it still needs you to provide an _NSFetchRequest_. 
  let fetchRequest: NSFetchRequest<Team> = Team.fetchRequest()
 // A regular fetch request doesn’t require a sort descriptor. Its minimum requirement is you set an entity description, and it will fetch all objects of that entity type. _NSFetchedResultsController_, however, requires at least one sort descriptor. Otherwise, how would it know the right order for your table view?
  let sort = NSSortDescriptor(key: #keyPath(Team.teamName), ascending: true)
  fetchRequest.sortDescriptors = [sort]
// 2
  let fetchedResultsController = NSFetchedResultsController(
    fetchRequest: fetchRequest,
    managedObjectContext: coreDataStack.managedContext,
    sectionNameKeyPath: nil,
    cacheName: nil)
  return fetchedResultsController
}()
```
Do fetching. _NSFetchedResultsController_ is both a wrapper around a fetch request and a container for its fetched results. You can get them either with the _fetchedObjects_ property or the _object(at:)_ method.
```swift
do {
  try fetchedResultsController.performFetch()
} catch let error as NSError {
  print("Fetching error: \(error), \(error.userInfo)")
}
```
Binding with table view 
```swift
func numberOfSections(in tableView: UITableView) -> Int {
  guard let sections = fetchedResultsController.sections else { return 0 }
  return sections.count
}

func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
     guard let sectionInfo =
       fetchedResultsController.sections?[section] else {
         return 0 
     }
     return sectionInfo.numberOfObjects
}

func configure(cell: UITableViewCell,
               for indexPath: IndexPath) {
  guard let cell = cell as? TeamCell else {
return
}
  let team = fetchedResultsController.object(at: indexPath)
  cell.teamLabel.text = team.teamName
  cell.scoreLabel.text = "Wins: \(team.wins)"
  if let imageName = team.imageName {
    cell.flagImageView.image = UIImage(named: imageName)
} else {
    cell.flagImageView.image = nil
  }
}
```
Grouping results into sections.
```swift
sectionNameKeyPath: #keyPath(Team.qualifyingZone)
```
If you want to separate fetched results using a section keyPath, the first sort descriptor’s attribute must match the key path’s attribute.
```swift
let zoneSort = NSSortDescriptor(key: #keyPath(Team.qualifyingZone), ascending: true)
let scoreSort = NSSortDescriptor(key: #keyPath(Team.wins), ascending: false)
let nameSort = NSSortDescriptor(key: #keyPath(Team.teamName), ascending: true)
fetchRequest.sortDescriptors = [zoneSort, scoreSort, nameSort]
```
## Cache
Grouping teams into sections is not a cheap operation. There’s no way to avoid iterating over every team. At a bare minimum, you should only pay the cost once: figure out the section grouping a single time, and reuse your result every time after that.

Adding a value to the cacheName parameter. You specify a cache name to turn on _NSFetchedResultsController_’s on-disk section cache. That’s all you need to do! Keep in mind that this section cache is completely separate from Core Data’s persistent store, where you persist the teams.
```swift
fetchedResultsController = NSFetchedResultsController(
  fetchRequest: fetchRequest,
  managedObjectContext: coreDataStack.managedContext,
  sectionNameKeyPath: #keyPath(Team.qualifyingZone),
  cacheName: "worldCup"
)
```
_NSFetchedResultsController_’s section cache is very sensitive to changes in its fetch request. As you can imagine, any changes — such as a different entity description or different sort descriptors — would give you a completely different set of fetched objects, invalidating the cache completely. If you make changes like this, you must delete the existing cache using _deleteCache(withName:)_ or use a different cache name.

## Monitoring changes
_NSFetchedResultsController_ can listen for changes in its result set and notify its delegate, _NSFetchedResultsControllerDelegate_. A fetched results controller can only monitor changes made via the managed object context specified in its initializer. If you create a separate _NSManagedObjectContext_ somewhere else in your app and start making changes there, your delegate method won’t run until those changes have been saved and merged with the fetched results controller’s context.
```swift
func controllerDidChangeContent(_ controller:
  NSFetchedResultsController<NSFetchRequestResult>) {
    tableView.reloadData()
}
```
Table view refreshing only what needs to change. The fetched results controller delegate can tell you if a specific index path needs to be moved, inserted or deleted due to a change in the fetched results controller’s result set.
```swift
// This delegate method notifies you that changes are about to occur
func controllerWillChangeContent(_ controller:
  NSFetchedResultsController<NSFetchRequestResult>) {
    tableView.beginUpdates()
}

// it tells you exactly which objects changed, what type of change occurred (insertion, deletion, update or reordering) and what the affected index paths are
func controller(_ controller:
  NSFetchedResultsController<NSFetchRequestResult>,
  didChange anObject: Any,
  at indexPath: IndexPath?,
  for type: NSFetchedResultsChangeType,
  newIndexPath: IndexPath?) {
  switch type {
  case .insert:
    tableView.insertRows(at: [newIndexPath!], with: .automatic)
  case .delete:
    tableView.deleteRows(at: [indexPath!], with: .automatic)
  case .update:
    let cell = tableView.cellForRow(at: indexPath!) as! TeamCell
    configure(cell: cell, for: indexPath!)
  case .move:
    tableView.deleteRows(at: [indexPath!], with: .automatic)
    tableView.insertRows(at: [newIndexPath!], with: .automatic)
  }
}

func controllerDidChangeContent(_ controller:
  NSFetchedResultsController<NSFetchRequestResult>) {
    tableView.endUpdates()
}

// notifies you of changes to sections rather than to individual objects
func controller(_ controller:
  NSFetchedResultsController<NSFetchRequestResult>,
  didChange sectionInfo: NSFetchedResultsSectionInfo,
  atSectionIndex sectionIndex: Int,
  for type: NSFetchedResultsChangeType) {
  let indexSet = IndexSet(integer: sectionIndex)
  switch type {
  case .insert:
    tableView.insertSections(indexSet, with: .automatic)
  case .delete:
    tableView.deleteSections(indexSet, with: .automatic)
  default: break
  }
}
```
Even the slightest change in the underlying data will fire those change notifications, so avoid performing any expensive operations that you’re not comfortable performing over and over.

## Versioning and migration
When you initialize a Core Data stack, one of the steps involved is adding a store to the persistent store coordinator. When you encounter this step, Core Data does a few things prior to adding the store to the coordinator. First, Core Data analyzes the store’s model version. Next, it compares this version to the coordinator’s configured data model. If the store’s model version and the coordinator’s model version don’t match, Core Data will perform a migration, when enabled. If migrations aren’t enabled, and the store is incompatible with the model, Core Data will simply not attach the store to the coordinator and specify an error with an appropriate reason code.

Migrations happen in three steps:
* First, Core Data copies over all the objects from one data store to the next
* Next, Core Data connects and relates all the objects according to the relationship mapping
* Finally, enforce any data validations in the destination model. Core Data disables
destination model validations during the data copy.

With nearly all types of Core Data migrations, nothing happens to the original store unless the migration completes without error. Only when a migration is successful, will Core Data remove the original data store.

### Types of migrations
Lightweight migrations：Lightweight migration is Apple’s term for the migration with the least amount of work involved on your part. This happens automatically when you use _NSPersistentContainer_, or you have to set some flags when building your own Core Data stack. There are some limitations on how much you can change the data model, but because of the small amount of work required to enable this option, it’s the ideal setting.

Manual migrations：Manual migrations involve a little more work on your part. You’ll need to specify how to map the old set of data onto the new set, but you get the benefit of a more explicit mapping model file to configure. Setting up a mapping model in Xcode is much like setting up a data model, with similar GUI tools and some automation.

Custom manual migrations：
You’ll still use a mapping model, but complement that with custom code to specify custom transformation logic on data. Custom entity transformation logic involves creating an _NSEntityMigrationPolicy_ subclass and performing custom transformations there.

Fully manual migrations： Fully manual migrations are for those times when even specifying custom transformation logic isn’t enough to fully migrate data from one model version to another. Custom version detection logic and custom handling of the migration process are necessary. In this chapter, you’ll set up a fully manual migration to update data across non-sequential versions, such as jumping from version 1 to 4.

Select the data model -> editor menu -> add model version (You can give this file any name you want. The sequential v2, v3, v4, et cetera naming helps you easily tell the versions apart) -> in the inspector on the right, tell Xcode to use the new version as current model. Core Data will try to first connect the persistent store with the ticked model version when setting up the stack. If a store file was found, and it isn’t compatible with this model file, a migration will be triggered. The older version is there to support migration.

### Mapping models
new file -> select source model -> select target model -> map attribute -> map relationship

## Unit testing 
Unit testing Core Data apps isn’t as straightforward as it could be, because most of the tests will depend on a valid Core Data stack. You might not want a mess of test data from the unit tests to interfere with your own manual testing done in the simulator or on a device, so you’ll learn how to keep the test data separate. The solution is a modified Core Data stack that uses an **in-memory store** instead of an SQLite-backed store. This will be fast and provide a clean slate every time. When you use CoreDataStack for a test, you want it to access the in-memory store instead of the SQLite database.

By default, classes in Swift have the “internal” access level. That means you can only access them from within their own modules. Since the app and the tests are in separate targets and separate modules, you normally wouldn’t be able to access the classes from the app in your tests.

There are three ways around this issue:
You can mark classes and methods in your app as _public_ to make them visible from
the tests (or _open_ to allow subclassing).
You can add classes to the test target in the File Inspector so they will be compiled
in, and accessible from, the tests.
You can add the Swift keyword _@testable_ in front of any import in your unit test to gain access to everything imported in the class.

Test core data stack
```swift
class TestCoreDataStack: CoreDataStack {
  convenience init() {
    self.init(modelName: "CampgroundManager")
  }
  override init(modelName: String) {
    super.init(modelName: modelName)
    let persistentStoreDescription =
      NSPersistentStoreDescription()
    persistentStoreDescription.type = NSInMemoryStoreType
    let container = NSPersistentContainer(name: modelName)
    container.persistentStoreDescriptions =
      [persistentStoreDescription]
    container.loadPersistentStores {
      (storeDescription, error) in
      if let error = error as NSError? {
        fatalError(
          "Unresolved error \(error), \(error.userInfo)")
  } 
}
    self.storeContainer = container
  }
}
```

## Asynchronous tests
Test that the root context is saved when you add a new camper.
```swift
func testRootContextIsSavedAfterAddingCamper() {
  //1
  let derivedContext = coreDataStack.newDerivedContext()
  camperService = CamperService(
    managedObjectContext: derivedContext,
    coreDataStack: coreDataStack)
//2
  expectation(
    forNotification: .NSManagedObjectContextDidSave,
    object: coreDataStack.mainContext) {
      notification in
      return true
  }
//3
  derivedContext.perform {
    let camper = self.camperService.addCamper("Bacon Lover",
      phoneNumber: "910-543-9000")
    XCTAssertNotNil(camper)
}
//4
  waitForExpectations(timeout: 2.0) { error in
    XCTAssertNil(error, "Save did not occur")
  }
}
```

## Measuring and boosting performance
This is no less true of apps that use Core Data. Luckily, most implementations of Core Data are fast and light already, due to Core Data's built-in optimizations, such as faulting.
However, the flexibility that makes Core Data a great tool means you can use it in ways that negatively impact performance. From poor choices in setting up the data model to inefficient fetching and searching, there are many opportunities for Core Data to slow down your app.
As with most things, performance is a balance between memory and speed. Your app's Core Data model objects can exist in two places: in random access memory (RAM) or on disk. Accessing data in RAM is much faster than accessing data on disk, but devices have much less RAM than disk space. With fewer model objects in RAM, your app's operations will be slower due to frequent slow disk access. As you load more model objects into RAM, your app will probably feel more responsive, but you can't starve out other apps or the OS will terminate your app!

### Measure, change, verify
Instead of guessing where your performance bottlenecks are, you can save yourself time and effort by first measuring your app's performance in targeted ways.

To launch the Memory Report, first verify that the app is running and then perform the following steps:
* Click on the Debug navigator in the left navigator pane.
* To get more information, expand the **running process** — in this case, EmployeeDirectory — by tapping on the arrow.
* Now, click on the Memory row and look at the top half of the memory gauge

```swift
```
```swift
```