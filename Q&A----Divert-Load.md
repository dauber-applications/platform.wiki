What is a diverted load?
---
A diverted load is a load that has picked up from the pickup location of one job but should be unloaded at the drop-off location of another Job.

When can a load be diverted?
---
- Job HaulType must be "Import"
- Load must have been marked as picked up
- Load cannot yet be marked as dropped off



Who can divert a load?
---
- A load is diverted from the Dauber Portal by a User that has any of the user roles ("FleetAdmin","FleetDispatcher","OrderManager") and belongs in the origin fleet of the job or has the job assigned to their fleet.

What job can a load be diverted to?
---
- A load can be diverted to an Import job that is currently "Active" or "Paused" that has the same unit type as the current job ("Loads", "Tons", or "CubicYards").  
- A load can only be diverted to a job with the same material
- Only jobs that are accessible to the user are presented as available jobs for diverted load.

How is a driver notified that their load is diverted?
---
- A message will appear for the driver in iOS or Android Dauber app that indicates their load has been diverted and will update the drop off location to reflect the new job.  
- However, since drivers may not notice the update until they have reached the original destination, best process should be that drivers will be called by the person or team diverting the load.  
- Drivers should not be assumed to know their new destination until they have communicated that their Dauber app now reflects the new location.

How is a diverted load counted towards job total quantity?
---
- A diverted load does not count towards the progress of completing the job it is diverted away from.  
- The newly created load from the diverted load does count towards the completion quantity of the job it has been diverted to.



How is time calculated and displayed for a diverted load?  
----
The time spent on the two loads are divided between the two loads based on the date and time that the admin triggers Diverting the load.


How does a diverted load show in the Ticket search?
---
- A diverted load shows as "Diverted" on the ticket search results page.  
- The load that was created from the diverted load that is complete will show as "Completed".

How does a diverted load show in the Ticket PDF report?
---
A diverted load is excluded from the Ticket PDF report.  However, the load created from the diverted load will show on the job it was diverted to.  The pickup location of that load will reflect the actual pickup location from the original diverted load.

How does a diverted load show in the Ticket CSV report?
---
- A diverted load will not show a complete date or quantity on the csv report.
- The load created from the diverted load will show the delivered quantity.


How is a diverted load quantity reflected for the Site Import/Export Report for Site Operators?
---
The quantities are reflected for material exported from the original pickup location and imported to the new drop off location.  
