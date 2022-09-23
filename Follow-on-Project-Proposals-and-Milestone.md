# Brainstorming


## Strawman simple bug tracker
### Problem Statement
To think about if and how we could use m-ld for a federated bug tracker, consider the following simple product description.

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