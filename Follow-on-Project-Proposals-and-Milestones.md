# Brainstorming
## Funding opportunity
https://nlnet.nl/entrust/ 1 October

## Ideas for milestones to include
* Augment the Federated Timesheets network to support tasks as well as timesheet entries. A timesheet entry can be linked to a task, but the tasks lives "next to" the timesheet entry, on the same home server.
* Tasks living on some oft-used "non-federated" Bug Tracker, e.g. GitHub, Jira, etc.
* See the value of m-ld's live linked data capabilities in a network where each node runs m-ld.
* Live data sync in a network where each node runs Prejournal with Filtered Diff Propagation
* Live data sync in a heterogeneous network (some m-ld nodes, some prejournal nodes, some non-federated nodes)

## Strawman simple bug tracker
Motivation: bug-tracking is regularly a multi-organisational and multi-system endeavour, with contributions drawn from the ranks of both individual freelancers / volunteers, and corporates / SMBs.  The time-criticality of some bug categories (such as security vulnerabilities) makes it advantageous for all participants to have access to the same data, but in different bug-tracking tools.  If, for example, a SaaS provider uses open source components for their application, and an issue is reported to them by a customer, that issue will need to be tracked to resolution.  The underlying cause of that issue might be a bug in a supporting open source component, which would be raised as an Issue on its public repo (e.g. GitHub).  Furthermore, the end customer may have logged the original issue in a system internal to them (e.g. Atlassian's JIRA), and wish to track it there too, but with additional internal-only data.  Being able to federate these bug-tracking systems to share relevant data about issues would improve productivity and data integrity.

### Live Collaboration Problem Statement
It can be complex to fill out details of a bug tracking form during the ticket's lifecycle. For example in a work planning meeting, it can be wasteful and frustrating to wait for the one person who has the ticket locked to type, especially if other people are better qualified for filling in some parts of the form.

It would be better to have everyone in the meeting able to fill in relevant parts of the form, and correct others as they type, like in a shared document. This solution should also apply to other collaborative parts of the workflow, like Wiki pages.

(Note that multi-player editing does not mean chaos, because people naturally cooperate; it is better for the human collaboration to be the limiting factor instead of the software's locking behaviour.)

### Access Control Problem Statement
To investigate whether and how we might use m-ld in a federation bug tracker, considering the following simple product description.

Say companies A, B and C collaborate on a bug. It has a status (open/closed) and a list of comments. Each comment has a text string (the comment), an author-employer enum (A, B or C), and a status (draft/final).

```
Bug:
  Status: open / closed
  Comments: Comment[]

Comment:
  AuthorEmployer: A / B / C
  Text: string
  Status: Final / Draft
```

So there are basically 7 access areas:
* 1: bug status
* 2a/b/c: draft comments from company A / B / C
* 3a/b/c: final comments from company A / B / C

In the node of company A, company A itself has "owner" role, and can do anything.

Company A gives company B a "partner" role, meaning they get read access to all 7 areas and write access to areas 1, 2b and 3b.

Company A gives company C an "observer" role, meaning they get read access to areas 1, 2c, and 3a/b/c, and write access to areas 2c and 3c.

### How to do this in a monolith MVC application
* The controller would have methods Status.get, Status.set and Comments.list/get/add/update.
* There would be some method annotation or if-statement at the beginning of the controller function, indicating that setStatus is restricted to owner+partner.
* The Comments model would have a method canRead (returning true for partner+owner and if status is final) and a method canWrite (returning true if the user is from the correct AuthorCompany).
* The Comments.list function would filter based on canRead.
* The Comments.get function would throw an error if canRead returns false.
* The Comments.add/update functions would throw an error if canWrite returns false.

Pretty straight-forward, but the trouble is we want companies A, B, and C to each have their own sovereign server, and we want real-time diff propagation between them.

### How to solve this with m-ld
See https://gitter.im/m-ld/community?at=632c6384aa0917742920bf69

### How to solve this with Prejournal
There are 3 possible answers to what Prejournal is: a script, a hosted app, something in between. See https://github.com/pondersource/prejournal/issues/173 for more background. Assuming we'll move to the third thing, the solution to this strawman problem would be what I'll try to write down in https://github.com/pondersource/prejournal/issues/174.