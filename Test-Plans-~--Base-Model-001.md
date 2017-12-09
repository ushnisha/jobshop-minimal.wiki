Since we plan a large number of test plans for regression testing, the Wiki will be used to describe multiple "Base Models" that define a JobShop and then modify the "Base Model" with minor changes and detail how the output plan will also change based on these changes to the "Base Model".

This page is dedicated to "Base Model 001" which is described below:

## Base Model 001 Schematic Diagram:

>           __________________                         ______________
>          |                  |                       |              |
>          |      OP 10       |---------------------->|    OP 20     |----------------> PART001
>          |__________________|                       |______________|     (SHIP)
>            |             |                                 |
>           / \ RES001    / \                               / \
>          /   \         /   \                             /   \
>          \   /         \   / RES002                      \   / RES003
>           \ /           \ /                               \ /
>            |             |                                 |
>           __________________                         ______________
>          |                  |                       |              |     (SHIP)
>          |      OP 10       |---------------------->|    OP 20     |----------------> PART002
>          |__________________|                       |______________|


* We have two SKU's, PART001 and PART002 which are made through a two step routing.  

* The two steps (Tasks) are OP-10 and OP-20.  

* The OP-10 step for both parts load Workcenter RES001 as the primary Workcenter; but they can also use RES002 if the primary workcenter is not available.

* The OP-20 step for both parts load Workcenter RES002.  There are no alternate Workcenters available for this step.

## Base Scenario Data: 

* The planning horizon stretches from 2018-01-01 to 2018-02-01

* All the Workcenters share the same efficiency calendar; which has 3 shits a day and all shifts are working/available with efficiency set to 100%.

* The setup time for OP-10 and OP-20 for both parts are 90 minutes each; and the per unit cycle time for OP-10 and OP-20 for both parts are 5 minutes each.  The final shipment/delivery tasks are 7 days long for both parts.

* Demand is set to 270 units for both parts.  This is for ease of calculation and debugging the planning results.  For 270 units, we have both OP-10 and OP-20 take a standard time of 90 + 270*5 = 1440 minutes = 1 day for both parts.

* As a result, barring holidays and efficiency related delays, it will take us a total lead time of 9 days (7 days shipping + 1 day OP-20 + 1 day OP-10) to manufacture and satisfy either demand.

Now, we are ready to look at specific test cases.

### Test 0001

* This test has the two demands, one for each part, both due on 2018-01-14, and both for 270 units (base scenario data without any changes).  

* The demand for PART001 has a priority of 1, while the demand for PART002 has a priority of 2.  That is, the demand for PART001 has a higher priority and is planned first.  We will see the effect of this in future test plans.

* The CONSTRAINED_RESOURCE planning parameter is set to FALSE.  This means that while resource holidays, non-working shifts, and efficiency is taken into considerations, it is possible for the solver to schedule two taskplans at the exact same time (or overlap) on the same Workcenter.  This is an infeasible plan, but is useful in many scenarios where we want to see the "JUST IN TIME" plan ignoring all resource constraints (or assuming infinite capacity).

The expected result is as follows:

(1) Both demands are satisfied on time

(2) We schedule OP-10 and OP-20 for both parts at the same time on the same resources (resulting in resource overloads).

(3) Please take some time to go over the following output lines that are printed out.  Study the format carefully and understand the different pieces of information that are available to you.  

* Demand related data has the priority, due quantity and due date, as well as the planned quantity and planned date.

* TaskPlans have the start/end dates of the TaskPlan; the quantity planned, the demand ID for which the TaskPlan is created; the Plan model under which it is planned; and finally, the Workcenter that it loads (if any).

* Note that while PART001-OP10 and PART002-OP10 load RES001, and PART001-OP20 and PART002-OP20 load RES003, the SHIP operations do not load any Workcenter (depicted as loading "null").

* The Workcenter Plans view of the TaskPlans splits out the different TaskPlans by the Workcenters that they load.  As a result we (1) Don't see the SHIP Tasks in this view; and (2) We can observe that RES002 is not loaded.

* The output format may be a little strange/difficult to read and get used to, but once you familiarize yourself with it, following through the different test variations and understanding how the planning algorithm accounts for different constraints becomes very easy to follow/understand.

> #### Demands:  
> PART001-DMD001; Priority: 1; Due: 270 on 2018-01-14T00:00; Planned: 270 on 2018-01-14T00:00  
> PART002-DMD002; Priority: 2; Due: 270 on 2018-01-14T00:00; Planned: 270 on 2018-01-14T00:00  
>   
> #### TaskPlans:  
> PART001-OP10 [ 2018-01-05T00:00 - 2018-01-06T00:00] Qty: 270; DemandID: DMD001; Plan: Basic Plan; Loads: RES001  
> PART001-OP20 [ 2018-01-06T00:00 - 2018-01-07T00:00] Qty: 270; DemandID: DMD001; Plan: Basic Plan; Loads: RES003  
> PART001-SHIP [ 2018-01-07T00:00 - 2018-01-14T00:00] Qty: 270; DemandID: DMD001; Plan: Basic Plan; Loads: null  
> PART002-OP10 [ 2018-01-05T00:00 - 2018-01-06T00:00] Qty: 270; DemandID: DMD002; Plan: Basic Plan; Loads: RES001  
> PART002-OP20 [ 2018-01-06T00:00 - 2018-01-07T00:00] Qty: 270; DemandID: DMD002; Plan: Basic Plan; Loads: RES003  
> PART002-SHIP [ 2018-01-07T00:00 - 2018-01-14T00:00] Qty: 270; DemandID: DMD002; Plan: Basic Plan; Loads: null  
>
> #### WorkcenterPlans:  
>
> RES001  
>  - PART001-OP10 [ 2018-01-05T00:00 - 2018-01-06T00:00] Qty: 270; DemandID: DMD001; Plan: Basic Plan; Loads: RES001  
>  - PART002-OP10 [ 2018-01-05T00:00 - 2018-01-06T00:00] Qty: 270; DemandID: DMD002; Plan: Basic Plan; Loads: RES001  
>
> RES002  
>
> RES003  
>  - PART001-OP20 [ 2018-01-06T00:00 - 2018-01-07T00:00] Qty: 270; DemandID: DMD001; Plan: Basic Plan; Loads: RES003  
>  - PART002-OP20 [ 2018-01-06T00:00 - 2018-01-07T00:00] Qty: 270; DemandID: DMD002; Plan: Basic Plan; Loads: RES003  


## INCOMPLETE -- additional information needs to be added