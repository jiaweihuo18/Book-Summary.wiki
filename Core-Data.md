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

```swift
```
```swift
```
```swift
```
```swift
```
