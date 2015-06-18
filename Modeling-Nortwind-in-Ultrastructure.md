The Northwind demo is fairly infamous and represents a fictional company, Northwind.  They have customers, shippers, suppliers, employees, products and all the things that make for a good demonstration of a relational model and it's capability.  The Ultrastructure version of the Northwind demo starts off with the same analytical model that the entity-relationship model uses and translates this into Ultrastructure models of the same concept.

## Graph Modeling
Modeling domains with graphs has a long tradition.  Ultrastructure allows one to make arbitrary, directed graphs like all graph databases.  One large problem when using graph databases to model your domain is simply where to start.  It turns out to be surprisingly difficult to actually model using pure graphs, simply because you can literally model anything.  The problem we often face in these domains is not that we want to be able to do *anything*, rather we want to solve a *particular* problem; namely the modeling of the domain in question.

So how does one do domain modeling in Ultrastructure?

## Ultrastructure Entity Modeling
Ultrastructure theory defines a set of core Existential ruleforms.  These existential rules simply define the existence of something.  For example, anything that performs a service is defined to be an Agency in Ultrastructure.  Agencies can be people, they can be corporations, they can be computers and they can also be bank accounts.  In the Northwind application, we start our modeling using three of the Ultrastructure existential ruleforms: Agency, Product and Location.

## Agency Modeling
Central to Northwind are entities that Ultrastructure models with Agency.  As mentioned, Agency is the existential ruleform that defines active entities that can perform services.  We simply look at all the nouns used when describing the Northwind scenario, and discover the nouns that describe something that performs a service.  In Northwind, these are Customer, Shipper, Supplier, Employee...  etc.

## Aspect Oriented Modeling
Modeling entities with graphs feels an awful lot like Object Oriented modeling.  We create "classes" of "things" and group instances according to these classifications.  Aspect oriented modeling is a similar concept, in that we can create "classes" of "things" that represent *aspects* of the "thing".

In OO modeling, an object can have relationships to other object in the form of instance variables.  In graph oriented models, these are represented by relationships