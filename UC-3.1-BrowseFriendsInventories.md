Use Case Number	3.1 \n
Use Case Name	BrowseFriendsInventories  
Participating Actors	User  
Goal	Show all (public) items of all friends  
Trigger	User clicks browse  
Precondition	  
Postcondition	User has options to return from item of propose trade  
Basic Flow	1.	User clicks Browse  
2.	System runs CacheFriendsInventories UC  
3.	System shows all inventories   
4.	User selects an item  
5.	System displays item  
Exceptions	2.1 no friends or no items  
2.1.1 system display informational message where results would be  
2.2 No connection  
2.2.1 Load from Cache  
2.2.2 System Alerts User Inventories may be out of date  
Qualities	User can propose trade for item or go back  
User has options to refine search/browse  
Constraint	  
Includes	CacheFriendsInventories, Search Query, SearchBrowseCategory  
Extends	  
Related Artifacts	US03.01.01,   
Notes	    
Open Issues	  
	
