1. Launch the aws console, select the region your cluster is created in
2. In the search bar, search for Capacity Reservations and click the EC2 feature
3. If there are no existing capacity reservations in your zone, check the radio button 'Create On-Demand Capacity Reservation' and then Get Started
4. Select desired instance type. (Note the machine pool using the capacity reservation must use the same instance type)
5. Make sure you specify an end date in the 'Capacity Reservation ends' field
6. In the Instance eligibility field, make sure TARGETED is checked
7. click Create and take note of the capacity reservation id to use later