# 8 Traceability and Final Checking

## 8.1 Traceability sample

| Need / goal | Requirement | Model / prototype | Validation / evidence |
|---|---|---|---|
| Facility Users need to check facility availability to find an available date and time | FR01 | UC01, AD01, S02 | The user would check the availability information by trying to make a booking and checking if that date and time is available and if not, they need to change the date and time but if its available they can proceed with the process |
| Facility Users need to create a booking providing necessary information to be able to make a booking without the need on staff assistance | FR02 | UC01, AD01, S02, S03, S04, S05, S06, CD01 | The user would create a valid booking using a facility, date, and time and to check it just need to compare the information from the booking to the system information if it matches the booking was successfully created without any problems and recorded. |
| System needs to prevent double booking and conflicting bookings | FR03 | UC01, AD01, S02, S04, S06 | The user would attempt to create a booking that overlaps with an existing booking and then check if the system rejects it, provides feedback, and prevents that new booking from being created. |
| Authorised users need to view facility information to have more knowledge over the facility they are booking | FR07 | UC-D01, CD01, S01 | The user would compare the facility information that was displayed by the system against known facility details which includes location, size, and maximum capacity. |
| Authorised users need to comply with facility specific rules to be able to create a booking | FR11 | UC01, AD01, CD01, S03, S04 | The user attempts to create a booking that does not go with the facility rules and check if the booking is rejected and feedback is provided and check if no invalid booking record is created. |
| Authorised users need a reliable booking record and accurate feedback to be able to know whether the booking was successful or something went wrong | NFR06 | UC01, AD01, S06 | The user simulates a timeout during submitting a booking and check if there is a duplicate or incomplete record and check if the user receives feedback before they are allowed to retry again. |

## 8.2 Final verification, validation, and reflection

| Finding | Revision / Follow up | Status |
|---|---|---|
| **FR01 and FR05 potential duplication:** <br><br> At the beginning FR01 and FR05 had very similar purposes because both concerned checking bookings or availability, this could’ve led to duplicated functionality and confusion over the requirements but checking whether a facility is available is different than viewing a booking that already exists to a user. | I changed FR01 so that it focused on checking the facility availability for a selected date and time and I changed FR05, so it focuses on the users viewing of their booking and now both requirements have different purposes. | Resolved |
| **FR04 cancellation policy:** <br><br> The scenario talks about difficulties with cancellations, but it doesn’t really specify the cancellation policy, there is no info about how close to a booking’s time a user is allowed to cancel, without an established policy staff can’t really handle cancellations and facilities might remain unused. | I included a condition in FR04 that says that cancellation is subject to a policy requiring confirmation and that the facility manager would need to confirm the cancellation deadline and restrictions but once confirmed the requirement and the verification criteria could be updated. | Open |
| **UC01 and AD01 inconsistency:** <br><br> There is an inconsistency with my diagrams and that is that UC01 allows the user to adjust or abandon their booking if a restriction is violated but AD01 automatically returns the user to the facility selection, this is bad because it creates inconsistency between the two models | To resolve the inconsistency, I would need to confirm if the users should be allowed to abandon a booking when a restriction is violated and after checking it would mean that I would update AD01 or UC01 based on my findings. | Open |

### Reflection

While developing and reviewing my requirements engineering project, I learned that reviewing requirements and models helped me identify ambiguity, duplication and inconsistencies like I stated above those were the findings I found.

One of the most important improvements I made was separating FR01 and FR05 because having duplicated requirements its not very efficient and I wanted to have them solve separate problems, so it wasn’t my intention, but it was solved and I also improved the clarity of my requirements throughout the project.

Although I did improve my requirements and models, there is still some information that needs stakeholder confirmation which is the cancellation policies, staff permissions, facility restrictions and the required booking information, these were not specified by the scenario and needs stakeholder validation.