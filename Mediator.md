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
