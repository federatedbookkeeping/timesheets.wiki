To ensure that this project credibly fulfils its stated and intended aims, evidence is required.  There are two complementary aspects to that: tests that pass and demonstrations.

> [Discussion ticket for this page](https://github.com/federatedbookkeeping/timesheets/issues/42)

# Testing
This involves each system in the federation having tests that indicate whether it can share data with the other two.

## Proposed tests
1. Data update request: from the tested system, it is possible to request and receive correctly formatted data from each federated system.
2. Data update request: if the data obtained from the federated system are incorrectly formatted, the import attempt fails in the tested system.
3. Data update transmission: when a data update occurs in the tested system, the update is automatically transferred (on a schedule, or as an event) to each federated system using the target systems' data formats.
4. Data update transmission: if the data sent to the federated system are incorrectly formatted, the transfer attempt fails.
5. Data sovereignty: data received by the tested system from other federated systems are read-only in the tested system.
6. Data deletion: to be discussed

# Demonstrations
These can be live, and should also be recorded for those that are unable to attend the live occasion.
## Demo scripts
The following are proposed:
1. Show all 3 federated systems with no timesheet data for a particular day / project; enter timesheet data into one federating system; await transfer from that system to both other federated systems; show that those data now appear in the other two systems.
2. For that same day / project, enter further timesheet data into one federating system; initiate update requests from each of the other two federated systems; show that those data now appear in those systems.