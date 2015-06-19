This demo is a mashup between the venerable Northwind demo and the pricing workflow demonstration by Jeffry Long in the [1995 ACM Ultrastructure article](https://www.evernote.com/l/AAH7Afl1fhFHgapnAw2a7xIXSgbHmq4uiwc).  The Northwind scenario supplies meat on the bones of the order processing/pricing workflow.  By combining the two examples, we create a surprisingly feature rich system that demonstrates how quickly and easily one can develop applications on the Ultrastructure platform.

## The Mashup Scenario
We start with the traditional [Northwind entity relationships](https://northwinddatabase.codeplex.com/) and [derive an Ultrastructure model](https://github.com/ChiralBehaviors/Northwind/wiki/Modeling-Northwind-in-Ultrastructure) for the scenario.  This results in the following Ultrastructure facets:

###Agencies
* Customer
* Supplier
* Shipper
* Employee