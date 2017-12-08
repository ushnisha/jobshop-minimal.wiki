This project uses the following objects to represent a JobShop scheduling problem:

## SKU:

A "stock keeping unit" (SKU) represents the part demanded by a customer and is manufactured in the jobshop.  It includes the following properties:

* Unique SKU ID
* Description (optional textual description of the SKU)

## Demand:

A demand for the SKU by a customer.  It includes the following properties:

* A unique demand ID
* SKU which is being demanded
* Name of the customer
* Due date of the deamnd
* Quantity of the SKU being demanded
* Priority of the demand (used in determining the order in which we plan demands)

## Task:

One of several actions that needs to be performed to meet the demand for a SKU.  It includes the following properties:

* A unique task number
* Unique SKU ID for which this task is being performed
* Setup time (irrespective of the number of units of the SKU processed by this task)
* Per unit cycle time (depends on the number of units of the SKU processed by this task)
* Minimum lot-size
* Maximum lot-size
* Is_Delivery_Task - a flag that indicates if this task is used to "deliver" (or fulfill) the demand for the SKU.  

Note 1: From a data specification standpoint, it may be sufficient that the combination of the SKUID and the task number be unique although at this time, we require just the task number to be unique.

Note 2: If the "is_delivery_task" flag is enabled, then this task is a proxy for the shipment of the SKU from the factory to the customer.  As a result, it typically uses the "setup time" as a proxy for the shipment time and the "per unit cycle time" is set to 0.


## INCOMPLETE -- more material to come
