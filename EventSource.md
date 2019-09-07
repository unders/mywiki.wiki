### Event Store
Event store = Database + Message Broker
```
Entity id    Entity type    Event id   Event Type        Event data
      101          Order          99   OrderCreated      Serialized Aggregate Order Data
      101          Order         100   OrderApproved     Serialized Aggregate Order Data
```
* Save Aggregate Events
* Get aggregate Events by entity id
* Subscribe to events (Event Type)

### Snapshot
Periodically snapshot to avoid loading all events


### Current state
```
currentState  = foldl(applyEvent, initial state, events)
```


### Request Handling
* Order service
```
pastEvents = eventStore.findEvents(entityId)
o := order.New()
o.applyEvents(pastEvents)
newEvents = processCmd(order.SomeCommand)
o.applyEvents(newEvents)
eventStore.saveEvents(newEvents)  - optimistic locking
```

### Subscription
Event Store publishing Events consumed by other services
```
eventStore.subscribe(eventTypes)
```

### Talks

#### [Event Sourcing You are doing it wrong by David Schmitz](https://www.youtube.com/watch?v=GzrZworHpIk)
##### Summary
* ES + DDD == 💜
* Needs more upfront design
* Not enough books
* Avoid frameworks

##### Papers
* Versioning in an Event Sourced system - Gregory Young
* The dark side of Event sourcing: Managing data conversion - Michiel Overeen
* Effective Aggregate Design Part 1: Modeling a Single Aggregate - Vaughn Vernon
* Exploring CQRS and Event Sourcing (Microsoft) - patterns and practices. 


### More info
* [eventstore docs](https://eventstore.org/docs/)
* [Martin Fowler - EventSourcing](https://martinfowler.com/eaaDev/EventSourcing.html)

### GregYoung 8 CQRS Class
* [GregYoung 8 CQRS Class - Video](https://www.youtube.com/watch?v=whCk1Q87_ZI)