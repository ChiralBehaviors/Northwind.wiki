Northwind Order Fulfillment Workflow.
===
![Northwind Order Fulfillment Workflow](https://github.com/ChiralBehaviors/Northwind/blob/master/doc/images/order%20fullfillment%20workflow.png)

The Order Fulfillment Workflow is represented by ten [protocols](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Protocol-Ruleform).  The order fulfillment workflow provides a simple solution to a surprisingly complex of figuring out how to price, bill and ship products to customers.  Each protocol represents a particular job.  The top level job in the workflow is the _Deliver_ job.  The process of delivering an order to a customer is broken down into subjobs: _Pick+ and Ship.  The _Pick_ process cannot proceed without some form of credit check.  When that is complete, the pick process completes and the shipping process starts.  The shipping process is more complex than the pick, because we have to figure out the pricing and bill the customer for the goods shipped.

In the [diagram above] (https://github.com/ChiralBehaviors/Northwind/blob/master/doc/images/order%20fullfillment%20workflow.png), the arrows represent state transitions from one job to another job.  For example, the Pick job depends upon to subjobs, Check Credit and Check Letter of Credit.  These jobs are exclusive in that we do either Check Credit or Check Letter of Credit.
