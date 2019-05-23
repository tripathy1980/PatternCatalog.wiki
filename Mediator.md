# Mediator Compartment

The mediator pattern encapsulates the cooperative behavior of multiple objects in the mediator. It is separated from the individual behavior and is not distributed to the objects. This pattern can avoid many-to-many interactions.
                           
## Documentation

![Figure 1: Composite Class Model](https://github.com/tripathy1980/PatternCatalog/blob/master/Images/MediatorClassDrg.png)
Figure 1:  Mediator Class Model

Figure 1 shows the class diagram of the mediator compartment. It contains three classes, 
MediatorPattern, GenericColleague & GenericMediator. GenericColleague can take over the role of Colleague and possesses the method of operation which represents the individual behavior of the Colleagues. GenericMediator is standing for all class who can play the mediator roles.

In Figure 2 role model, the mediator and Colleague roles can be seen.The former type of role includes mediator and the concrete mediator roles. These are summarized in the role group ConcreteMediators. The mediator role provides an interface for the concrete mediator roles and a standard implementation for the methods for notification, informing the mediator about state changes of the colleagues like invokeColleagues, addColleague and removeColleague.

The method invokeColleagues contains the cooperative behavior of the Colleagues. This
is separated from their individual behavior and is encapsulated in the mediator roles. This method is overridden in the concrete mediator roles, so that each concrete mediator own
can perform cooperative behavior.The mediator can manage his references to the Colleagues at runtime by the methods addColleague and removeColleague.  These references are detected by the relation Mediator-Colleague.

The role Colleague has the method notificate, which has the notification function notification of Calling the mediator roles. In addition, an object that plays the role of Colleague knows his
Mediator. This reference can be managed by the setMediator method.

Atleast one class of the pattern plays the mediator role during instantiation. There is a role equivalence between this and the role group ConcreteMediators which is also played at least once. The Colleague role doesn’t have to be taken over at all times. When the Colleagues are  added to the mediator at runtime, then this role will be played. This is followed by the occurrence constraints of the role model.

There is a role equvalence between the role mediator and the role groups of concrete mediator roles. The mentioned role therefore has an abstract character. This means that a class can never play the role of Mediator alone, without a role from the role group ConcreteMediators. This is enforced by the Role Group Constraint in role group.

![Figure 1: Composite Class Model](https://github.com/tripathy1980/PatternCatalog/blob/master/Images/MediatorRoleDrg.png)
Figure 2:  Mediator Role Model

There is a relation between the roles Mediator and Colleague. This expresses that
a mediator in the design pattern calls methods on the roles of the Colleagues and vice versa.
This can be done by invokeColleagues and notificate. The mediator references the objects that the colleagues play and communicate with each other via the mediator.. A mediator does not have to have such references at all times. An object, which fulfills the role of Colleague, always belongs to a mediator.


## Evaluation

1. The design pattern encapsulates how objects interact with each other. The mediator is represented as a node for the communication of objects. 

2. The interaction partners are explicitly referenced in the mediator and can be changed. 

3. Interacting objects are known as the mediator, not the interaction partner who is working together via the mediator. 

4. The mediator collects the cooperative behavior and making it easy to change a class which can be varied. 

5. The design pattern should be applied when several objects are well-defined, but they interact with each other in a complex way.

6. This pattern should be applied when many objects coincide with each other to interact.

7. The design pattern can be applied when dealing with multiple classes who share without inheriting from a common class. 

8. The following classes participate in the design: Mediator, ConcreteMediator, Colleague and the concrete Colleague.

9. The class Mediator is abstract.

10. The ConcreteMediator class inherits from Mediator.

11. The class ConcreteMediator acts with the concrete Colleague classes.

12. The class Colleague is abstract.

13. The class Colleague has a reference to the mediator.
14. The concrete Colleague classes inherit from Colleague.

15. The Mediator class deniers the interface to communicate with Colleague Objects.

16. The ConcreteMediator class stores its Colleague classes.

17. The class ConcreteMediator implements the cooperative behavior of Colleague objects. 

18. The Colleague objects call methods of the mediator to interact with other collleague objects. 

19. The design pattern replaces a many-to-many interaction that colleagues use to each other, through a one-to-many interaction, between the mediator and the Colleague objects.

20. The design pattern separates the cooperative  action from the individual's Objects. This allows the focus to be placed on the cooperative behavior.

21. By centralizing cooperative behavior, the mediator can achieve a high level of Possess complexity.

22. With only one mediator, the abstract class Mediator is not needed.

23. The communication of a Colleague object with the mediator can be done via the following.
a) The Colleague objects send a message to the Mediator. This responds accordingly to this change.
b) The mediator has a special method for notifying the mediator used by the Colleague objects. The sender transfers himself as an input parameters.

24. The design pattern includes the following roles: mediator and colleague. 

25. The mediator role can have to reference multiple colleague roles. 

26. The role of Colleague refines his mediator. 

27. The composition constraints of the Role Relationship Matrix [Rie09, p. 39] apply.


The invokeColleagues method captures characteristics 1 and 4. Feature 2. is represented by the functions removeColleague, addColleague and setMediator. Features 3 and 19 are documented because there is no relationship between the Colleague roles in the design pattern.

Features 9, 10, and 15 are documented by the interaction of roles, a role group, and role equivalence between them. Thus, the role mediator receives an abstract character. This resolves the specification of the interface and the inheritance structure at the role level. The features 11th, 13th and 16th are represented by the Mediator-Colleague relation. The invokeColleagues and notificate methods capture features 17 and 18 in the model. As the class GenericColleague stands for abstract and concrete Colleague classes, the characteristics 12th and 14th are fulfilled.

Features 7, 20 and 23 are also included in the presentation by the CROM. The features 7 and 20 are achieved by separating the methods invokeColleagues and operation. The methods notificate and notification help to depict feature 23. 

**Of the features that only Riehle mentions, all can be graphically represented.**

|       |Features    |1|2|3|4|5|6|7|8|9|10|11|12|13|14|15|16|17|18|19|20|21|22|23a|23b|24|25|26|27|
|-------|------------|-|-|-|-|-|-|-|-|-|--|--|--|--|--|--|--|--|--|--|--|--|--|---|---|--|--|--|--|
|GoF    |Texual      |X|X|X|X|X|X|X|X|||X||X||||X|X|X|X|X|X|X|X||||
|       |Code|       ||||||||X|X|X|X|X|X|X||||||X||X|X||||
|       |Graphically ||||||||X|X|X|X|X|X|X||||||||||||||
|Riehle |Texual      |X|||||||||||||||||||||||||||
|       |Graphically |X|X|X|X|||||||||||||||X||||||X|X|X|X
|CROM   |Graphically |||||||X|X|X|X|X|X|X|X|X|X|X|X||X|||X|||||

Figure 3  Mediator features in 3 representations

# Example
The Mediator Example is implemented in scala. The following are the equivalence of the role model diagram.

Mediator -> Mediator :: 

ConcreteMediator1 -> AtcMediator :: addColleague() -> registerFlight()

Colleague -> Colleague :: 

Flight & Runway play the role of Colleague. Then are communicated via the AtcMediator


