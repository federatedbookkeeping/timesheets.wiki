To ensure that this project credibly fulfils its stated and intended aims, evidence is required.  There are two complementary aspects to that: tests that pass and demonstrations.

> [Discussion ticket for this page](https://github.com/federatedbookkeeping/timesheets/issues/42)

# Testing
This involves each system in the federation having tests that indicate whether it can share data with the other two.  These tests will be push-only - which imposes primary responsibility on the sending system for successful delivery of correct data.  The only corresponding responsibility of the receiving system is to provide an HTTP endpoint that sending systems can use.

## Proposed tests
1. Data update transmission: when a data update occurs in the tested system, the update is automatically transferred (on a schedule, or as an event) using HTTP POST to each federated system using the target systems' specification, taking into account considerations such as the following:
   1. Data formats
   1. Entity Identities (timesheets, etc.)
   1. User Identities
   1. Access Control
   1. Etc.
2. Data update transmission: if the data sent to the federated system are incorrectly formatted, the transfer attempt fails.
3. Data sovereignty: data received by the tested system from other federated systems are read-only in the tested system.
4. Data integrity: individual entities transmitted by systems able to sign data are expected to remain accurate as they travel between systems.  Data integrity violations may also arise from wrongly ordered updates; however, that is out of scope for the project.
5. Data deletion: to be discussed

# Demonstrations
These can be live, and should also be recorded for those that are unable to attend the live occasion.
## Demo scripts
The following are proposed:
1. Show all 3 federated systems with no timesheet data for a particular day / project; enter timesheet data into one federating system; await transfer from that system to both other federated systems; show that those data now appear accurately and unduplicated in the other two systems.
2. For that same day / project, enter further timesheet data into one federating system; await transfer from that system to both other federated systems; show that those data now appear in those systems.
3. For that same day / project, amend timesheet data in one federating system; await transfer from that system to both other federated systems; show that those data now appear in those systems.
4. Attempts to amend timesheet data originating in a federated system fail.