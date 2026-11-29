# 6 Prioritisation and change

## 6.1 Prioritisation

While prioritizing my requirements I used MoSCoW method because it allows me to understand where the system Must need this requirement which is essential to the system or should need this requirement where it’s important but not essential or it could have it but it’s not the main priority.

The Must requirements were prioritized based on the necessity of the system for example I choose, FR02, FR03, NFR01 because they solve genuine problems established by the scenario which are the main functionality of the system and conflicting or troublesome functions that the scenario was having.

The Should and Could requirements be prioritized based on the overall user experience and how it could help the system function but its not a necessity for the system. The requirements I chose are FR06, NFR05 and FR12 which allows the user experience to be more meaningful and allows the user to have more control over their process.

| Req ID | Priority | Reason / trade-off |
|---|---|---|
| FR02 – Make a booking | Must | The reason this requirement was created is because the system could not fulfill its main purpose without this because it needs a method to create record of users to get access to a facility and this requirement allows that to happen. |
| FR03 – Prevent conflicting bookings | Must | The scenario has established that conflicting bookings are a problem this requirement prevents them from happening if the requirement was not made the system could have double booking degrading user experience and poor management of the facility. |
| NFR01 – Security | Must | This requirement was created because the scenario had problems with private information of the user and this requirement solves this problem by protecting private booking information it allows the system to be more trustworthy. |
| FR06 – Modify bookings | Should | This requirement gives the user a flexibility to the users by allowing to modify the booking it allows the user to change booking information, the system could still function without direct modification but that means that if users book at a wrong time they couldn’t change it and it could mean no shows and that would lead to poor facility management. |
| NFR05 - Performance | Should | This requirement improves the user experience by processing the facility booking faster because if it took too long it could lead to users abandoning the booking process. This is not a essential requirement the system still could work without needing a performance requirement, but it improves user experience, but functionality and security of the system takes priority over performance because having a slow trustworthy system is better than a fast and easy to get personal information system. |
| FR12 – Booking confirmation messages | Could | This requirement helps the user remember and keep track of the booking they created but its not a necessity because the system can still record booking without needing to send confirmation messages, the trade off is that resources could instead be focused on preventing other problems like conflicting bookings and protecting user information although FR12 is a proposed feature and it needs stakeholder confirmation. |


## 6.2 Lecturer change request

**Date:** 28/11/2026

**Requested change:** Introducing a preparation period between consecutive bookings.

**Affected requirement IDs:** FR01, FR02, FR03, FR06, FR09, FR11

**Reference to:** A03

### What changed and why

Introducing the preparation time between bookings some of the existing requirements need to be reviewed because:

For example, the requirements that would be impacted the most is FR01, FR02, FR03, FR06, FR09, FR11. These requirements are focused on the booking time and by allowing another variable to introduce a period before the actual booking it would conflict with the current provided system, if its either checking 
availability (FR01) which needs to be updated for the preparation period or creating a booking (FR02) which needs to take account the period before the actual time or any type of modification to the booking (FR06), (FR09) or also facility specific rules (FR11) that might have different periods or different rules, 
but all of this can create an conflict which FR03 tries to solve which is overlapping booking for example if you have a booking that ends at 13:00 and a booking that starts at 13:00 its all good because they end and start at the same time but if you add a preparation period of for example 15 minutes then actually 
the start of the second booking is 12:45 which is conflicting with the first booking.

A03, this one would need to be revised because A03 would become invalid because the period of the preparation time it introduces a time gap which A03 doesn’t want, we also don’t know if the preparation period is for every facility or different for everyone and we need to talk with the facility manager to confirm the 
duration.

This would impact a few models, for example UC-D01, UC01, AD01 and CD01. For UC-D01 the preparation time is a business rule than a new use case so there will not need a new goal.

For UC01 there needs some changing because Steps 3,4 and 7 are relevant to time so they would need to accommodate to the new rule so it would need to be changed.

For the AD01 It is possible to use the initial check for availability which could take account for the preparation time, and the booking still valid decision could consider the preparation period as well.

For the CD01 a new attribute would need to be created and more specifically inside the FacilityRule class, currently the diagram does not contain any attributes that can hold the preparation time, and it would need to be created.

S02 and S03 would need to update because it does not include the preparation time so they would need to see the preparation time the booking time and when it would start counting the preparation time

I think the prioritization would stay the same although it would affect the behavior of the requirements for example FR03 which prevents conflict booking with preparation time that would add another variable, but the prioritization is a Must so that won’t need to change.
