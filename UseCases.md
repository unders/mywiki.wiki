### Ivar Jacobsen
* [Agile UseCases](https://github.com/unders/mywiki/wiki/Agile-UseCases)
* [Friends of Use Cases](https://www.linkedin.com/pulse/friends-use-cases-ivar-jacobson-jwvoe/)
* [Use Cases are Essential](https://queue.acm.org/detail.cfm?id=3631182)
* [Use-Case Foundation](https://ss-usa.s3.amazonaws.com/c/308454236/media/245965ce1f5b9890898305669066035/Use%20Case%20Foundation.pdf)

## Links
* [2019/02/engineering-guide-to-user-stories](https://sobolevn.me/2019/02/engineering-guide-to-user-stories)

#### Examples

##### Create Order
````

Data:
    <Customer-id>,             <Customer-contact-info>,
    <Shipment-destination>,    <Shipment-mechanism>,
    <Payment-information>,

Primary Course:
    1. Order Clerk issues "Create Order" command with above data
    2. System validates all data
    3. System creates order and determines order-id
    4. System deliver order-id to clerk

Exception Coure: Validation Error
    1. System delivers error message to clerk
````


Plugins to the Use Cases
````
  [ UI ]    ->      [ Use Cases ]

                        ^
                        |
                       / \ 
                 [DB]       [Frameworks]
    
````

### Personas
* Developer
* Driver
* API User
* Stake Holder
![peter](https://www.romanpichler.com/wp-content/uploads/2012/05/SamplePersonaPete-1.png)

### user stories
```
As <persona> ,
I want <what?>
so that <why?>
```

![user story example](https://docs.ca.com/sites/default/files/multimedia/user_story_callouts.png)

### NONFUNCTIONAL REQUIREMENTS
I like to capture nonfunctional requirements as constraint stories. Here is an example:
![Constraint story](https://www.romanpichler.com/wp-content/uploads/2013/03/ConstraintStory.jpg)

### Acceptance Criteria




### Links
* [10-tips-writing-good-user-stories](https://www.romanpichler.com/blog/10-tips-writing-good-user-stories/)
* [agile-nonfunctional-requirements](https://www.romanpichler.com/blog/agile-nonfunctional-requirements/)
* [persona-template-for-agile-product-management](https://www.romanpichler.com/blog/persona-template-for-agile-product-management/)