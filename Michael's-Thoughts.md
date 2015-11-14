So I don't forget

We should have User contain a list of the ID's of friends which (ID's are part of the address of the User in elastic search) to prevent an infinite loop

We can then save a list of User objects corresponding to those fiends separately

We should do the same for Cache (which I am choosing to be a list of Inventory s but User works as well)