The Northwind demo is fairly infamous and represents a fictional company, Northwind.  They have customers, shippers, suppliers, employees, products and all the things that make for a good demonstration of a relational model and Microsoft SQL Server.  The Ultrastructure version of the Northwind demo starts off with the same analytical model that the entity-relationship model uses and translates this into Ultrastructure models of the same concept.

## Graph Modeling
Modeling domains with graphs has a long tradition.  Ultrastructure allows one to make arbitrary, directed graphs like all graph databases.  One large problem when using graph databases to model your domain is simply where to start.  It turns out to be surprisingly difficult to actually model using pure graphs, simply because you can literally model anything.  The problem we often face in these domains is not that we want to be able to do *anything*, rather we want to solve a *particular* problem; namely the modeling of the domain in question.  And we want to solve this problem without boiling an ocean of generalities to distill a handful of specifics.

So how does one do domain modeling in Ultrastructure?

## Ultrastructure Entity Modeling
Ultrastructure theory defines a set of core Existential ruleforms.  These existential rules simply define the existence of something.  For example, anything that performs a service is defined to be an Agency in Ultrastructure.  Agencies can be people, they can be corporations, they can be computers and they can also be bank accounts.  In the Northwind application, we start our modeling using three of the Ultrastructure existential ruleforms: Agency, Product and Location.

## Agency Modeling
Central to Northwind are entities that Ultrastructure models with Agency.  As mentioned, Agency is the existential ruleform that defines active entities that can perform services.  We simply look at all the nouns used when describing the Northwind scenario, and discover the nouns that describe something that performs a service.  In Northwind, these are Customer, Shipper, Supplier, Employee...  etc.

## Aspect Oriented Modeling
Modeling entities with graphs feels an awful lot like Object Oriented modeling.  We create "classes" of "things" and group instances according to these classifications.  Aspect oriented modeling is a similar concept, in that we can create "classes" of "things" that represent *aspects* of the "thing".  An aspect is a *view* of something from one of (potentially) many perspectives.  For example, the concept of a manager is common in the business world (duh).  In Ultrastructure, we represent both the Employee and Manager traits of something as aspects that can be applied and removed.  Aspects coexist with each other, and an Agency appears different when viewed through different aspects.

## The Facet Model
Ultrastructure realizes Aspects in the form of facets.  The core of a facet is simply a directed classification of one entity wrt another entity: A - "is a" -> B.  We can use the [Workspace DSL](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Workspace-DSL) to define facets:

        IsA.Employee { LastName FirstName Title TitleOfCourtesy BirthDate HireDate }
            constraints {
                one EmployeeOf: IsA.Company 
                one ReportsTo: IsA.Manager
                n HasTerritory: IsA.Territory
                n Sold: IsA.Order
            }
This facet defines what a Northwind Employee is in much the same way that an Employee table defines what a Northwind employee is in a relational table.  The facet is much like a Class in Object Oriented modeling - it provides the metadata about what we're modeling.

The Northwind employee has some attributes - LastName FirstName, etc - and a set of constraints that describe what relationships the Employee has with other entities in the Northwind scenario - a form of schema.  In the above, we see that there is a relationship between the Employee and the Company they are employed by.  Employees report to a single manager.  Employees may have multiple territories and sell many orders.

## From Facets to Phantasms
Note that the Employee facet is pure data.  In Ultrastructure, this is represented by various ruleforms, but from the modeler's perspective, it's all just data.  The [workspace DSL](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Workspace-DSL) gives us a convenient, concise domain specific language for defining Ultrastructure facets.  Ultrastructure provides a simple translation of facets into the Java language, making it easy to manipulate and make use of the domain objects from Java code.  This integration into the Java language takes the form of the Phantasm framework.  Phantasm supports both manual coding of facets as well as generation of Phantasms from existing facets (either from workspace DSL or data).

For example, the Employee facet would generate an Java interface of the form: 

    public interface Employee extends ScopedPhantasm<Agency> {
        String getLastName();
        void setLastName(String lastName);

        String getFirstName();
        void setFirstName(String firstName);

        String getTitle();
        void setTitle(String title);

        String getTitleOfCourtesy();
        void setTitleOfCourtesy(String TitleOfCourtesy);

        Timestamp getBirthdate();
        void setBirthdate(Timestamp birthdate);

        Timestamp getHireDate();
        void setHireDate(Timestamp hireDate);

        Company getCompany();
        void setCompany(Company company);

        Manager getManager();
        void setManager(Manager manager);

        void addTerritory(Territory territory);
        Territory getTerritories();
        void setTerritories(Territory territories);
        void addTerritories(List<Territory> territories);
        void removeTerritory(Territory territory);
        void removeTerritories(List<Territory> territories);

        Order getOrders();
        void setOrders(Order orders);
        void addOrder(Order order);
        void removeOrder(Order order);
        void addOrders(List<Order> orders);
        void removeOrders(List<Order> orders);
    }
[Phantasm](https://github.com/ChiralBehaviors/Ultrastructure/wiki/Phantasm) is a modeling framework that produces annotated Java interfaces to provide wrappers around the underlying database row objects.  It's far lighter weight than a ORM, and naturally models Ultrastructure in an OO fashion  The phantasm.java framework generates these implementations, freeing the Java developer from implementing the constraints declared by the facet definition and maintaining these as the system evolves.

## Northwind Agencies
In addition to the Employee, Northwind defines a Customer, Shipper and Supplier.  The Ultrastructure mashup defines some additional facets such as Manager.  The ability to classify customers as internal or external customers, as well as by their sales tax status allows us to provide a more comprehensive process model for Northwind.  When we start [modeling the Northwind business processes in Ultrastructure](https://github.com/ChiralBehaviors/Northwind/wiki/Order-Fulfillment-Workflow) these will become essential when pricing the orders and running the business.

        IsA.Customer
            constraints {
                one CustomerType: IsA.AbstractCustomerType
                one SalesTaxStatus: IsA.AgencyTaxStatus
            }
        IsA.Company
            constraints {
                one Contact: IsA.Employee
                one SalesTaxStatus: IsA.AgencyTaxStatus
                n HasEmployee: IsA.Employee
            }
        IsA.Supplier
            constraints {
                n InRegion: IsA.Region
            }
        IsA.Shipper
            constraints { 
                n InRegion: IsA.Region
            }
        IsA.Manager
            constraints { 
                n HasReport: IsA.Employee 
            }
        IsA.AgencyTaxStatus
        IsA.AbstractCustomerType

## Products and Locations
Filling out the rest of the Northwind model, we use the Ultrastructure existential ruleforms for Product and Location.  We use Product to model things and Product Networks to model groups of things.  Following our Northwind scenario we have the following Product facets:


        IsA.PricedProduct { UnitPrice }
            constraints {
                n IsCategorizedAs: IsA.Category
                one SalesTaxStatus: IsA.ProductTaxStatus
            }
        IsA.ItemDetail { UnitPrice Quantity DiscountPercentage TaxRate }
            constraints {
                one OrderedProductOf: IsA.PricedProduct
                one ItemDetailOf: IsA.Order
            }
        IsA.Order { RequiredDate OrderDate ShipDate }
            constraints {
                n HasItemDetail: IsA.ItemDetail
                one SoldBy: IsA.Employee
            }
        IsA.Category { Picture }
        IsA.ProductTaxStatus
        IsA.StockedProduct
            constraints {
                one StockedAt: IsA.StockLocation { Quantity }
            }
Here we define the facet that describes the products that Northwind sells, that is the Priced Product.  It defines one attribute, the Price.  The priced product can be classified by Categories as well as by sales tax status (Exempt or Non Exempt).  An Item Detail has the actual unit price, quantity, discount percentage and tax rate on the ordered product.  Item Details are children of an Order.  The Order is a grouping of item details and keeps track of when the customer needs this order, when we shipped it and when the order was created.

We extend the normal Northwind scenario with the notion of a Stocked Product.  This facet of a Product defines a relationship between a product and it's stock location.  Note how we can store the Quantity that is stocked at the location on the network edge *itself*.  Inventory procedures that record shipping simply manipulate the quantity attribute value on the relationship of the product to a location where the product is stocked.

## Locations
Locations are interesting in Ultrastructure because it provides an example of the direct benefits to modeling complex systems that Ultrastructure provides.  When modeling physical addresses, the Northwind relational model places the address coordinates with the entity.  In Ultrastructure addresses - locations - are existential ruleforms in their own right.  What this means is that we represent the network of locations and leverage this to provide uniform modeling of (potentially) complicated geographic, political and economic classifications.  The location facets we use for the Northwind scenario are:
 
        IsA.Region
        IsA.Area
        IsA.Country
        IsA.StateOrProvince
        IsA.City
        IsA.Street
        IsA.StreetAddress
        IsA.Territory
        IsA.StockLocation

These facets are also hierarchically arranged, Region contains Area contains Country contains StateOrProvince, etc.  At the bottom of our physical location hierarchy, we have the StreetAddress.  The StreetAddress represents an addressable location on a physical street.

## Normalized Addresses

One fallout of organizing locations hierarchically is that we no longer have to refer to the entire hierarchy when we need to refer to the location's address.  In the traditional Northwind ER modeling, you'll notice the same columns, representing a physical address, repeated in many of the tables.  In the Ultrastructure mashup, this is simply a cross domain relationship to the StreetAddress.  This has a number of interesting effects on the data model.
