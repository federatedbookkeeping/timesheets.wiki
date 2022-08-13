# Purpose
To simplify the work involved in establishing federation between systems.
# API Definitions
## timeld
This is currently captured in [here](https://github.com/m-ld/timeld/blob/main/doc/api.md) in the timeld docs, but will be reproduced and expanded here to provide relevant additional examples as needed.

## Ponder Source PreJournal
There is an instance of Prejournal at https://time.pondersource.com that tracks timesheet data for Ponder Source team members, and for other teams (m-ld, Muze, EvoluData, etc.), if those data have been transmitted to PreJournal.

Members of the Ponder Source team (@ishifoev, @michielbdejong) can administer the server using the scripts from [this private repo](https://github.com/pondersource-books/time) which contains password settings etc. For generic instructions on how to administer a Prejournal server, see the main website of the [Prejournal](https://prejournal.org/) software project.

If you want to share your personal timesheets through time.pondersource.com, ping @michielbdejong or @ishifoev in the [Federated Timesheets Gitter channel](https://gitter.im/federatedbookkeeping/timesheets) to get an account, and then access its API as described in [the Prejournal docs section about time-pondersource-com usage](https://github.com/pondersource/prejournal#usage-timepondersourcecom).

Note that Prejournal (or at least this current configuration of it) uses a Source-as-Truth architecture, and its database contents will be reset from the original source documents periodically. This means write operations that you push to its API don't stick! You can push data to time-pondersource-com but it will only exist until the next time the server is reset. It will then reload its data from your system using API "pull", and (if all pushes were correct) reach the same state as before the server reset.

Ponder Source will be loading real live data into this instance once it's got appropriate access control in place.

User identities will also be created for the other two Tier-2 systems in the network ([timeld](https://timeld.org/) and [WikiSuite](https://timesheet.dev3.evoludata.com/)).

## WikiSuite
https://gitter.im/federatedbookkeeping/timesheets?at=626a7fead30b6b44ebc2a8ab

> Demo site you can use to review: https://timesheet.dev3.evoludata.com/ - register, login and follow instructions on the home page. By default, we have an empty Tiki installation with timesheets (https://profiles.tiki.org/Timesheets) profile applied. This creates a sample tracker app to track user's time, 2 tabular formats to import/export (from Time.json format and full/complete format to be used for WikiSuite - this latter one is going to evolve to cover the data model we come up with). Tabulars can be used to import/export to/from csv/json format. URIs are automatically generated and used for deduplication. APIs to import/export are also available: https://timesheet.dev3.evoludata.com/api/#/default/get_tabulars__tabularId__export and https://timesheet.dev3.evoludata.com/api/#/default/post_tabulars__tabularId__import - auth tokens are required, so if you want to use them, please register and let me know to create tokens for your users (currently admin-only task))