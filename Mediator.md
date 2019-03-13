# Mediator Compartment

The mediator pattern encapsulates the cooperative behavior of multiple objects in the mediator. It is separated from the individual behavior and is not distributed to the objects. This pattern can avoid many-to-many interactions.
                           
## Documentation
??????
Figure 1:  MediatorPattern Class Model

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

??????
Figure 2:  Mediator Role Model

There is a relation between the roles Mediator and Colleague. This expresses that
a mediator in the design pattern calls methods on the roles of the Colleagues and vice versa.
This can be done by invokeColleagues and notificate. The mediator references the objects that the colleagues play and communicate with each other via the mediator.. A mediator does not have to have such references at all times. An object, which fulfills the role of Colleague, always belongs to a mediator.


Evaluation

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
