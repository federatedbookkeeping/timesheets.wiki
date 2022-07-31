# Purpose
To simplify the work involved in establishing federation between systems.
# API Definitions
## timeld
This is currently captured in [here](https://github.com/m-ld/timeld/blob/main/doc/api.md) in the timeld docs, but will be reproduced and expanded here to provide relevant additional examples as needed.

## Ponder Source PreJournal
There is an instance of Prejournal at https://time.pondersource.com that tracks timesheet data for Ponder Source team members, and for other teams (m-ld, Muze, EvoluData, etc.), if those data have been transmitted to PreJournal.

Members of the Ponder Source team (@ishifoev, @michielbdejong) can administer the server using the scripts from [this private repo](https://github.com/pondersource-books/time) which contains password settings etc. For generic instructions on how to administer a Prejournal server, see the main website of the [Prejournal](https://prejournal.org/) software project.

If you want to share your personal timesheets through time.pondersource.com, ping @michielbdejong or @ishifoev in the [Federated Timesheets Gitter channel](https://gitter.im/federatedbookkeeping/timesheets) to get an account, and then access its API such as in the following snippet:
```
curl -d'["nlnet-timesh:Federated Timesheets","0","100"]' https://example:password123@time.pondersource.com/v1/print-timesheet-json
[
    {
        "id": 1,
        "worker": "ismoil",
        "project": "nlnet-timesh:Federated Timesheets",
        "timestamp_": "2022-09-12 00:00:00",
        "amount": "40",
        "description": ""
    }
]
```

The structure for data submitted includes the following fields:  

`command`: this can be `worked-hours`, `update-entry`, etc.
`id`: the URI for the entry  
`worker`: the user identity whose time is being recorded  
`project`: the project the timesheet relates to  
`timestamp`: the date of the timesheet entry  
`amount`: the duration of time worked in the entry  
`description`: optional  

Ponder Source will be loading real live data into this instance once it's got appropriate access control in place.

User identities will also be created for the other two Tier-2 systems in the network ([timeld](https://timeld.org/) and [WikiSuite](https://timesheet.dev3.evoludata.com/)).

## WikiSuite
(to be added)