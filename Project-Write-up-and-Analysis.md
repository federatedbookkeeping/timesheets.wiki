# Abstract 
As the project has progressed, several insights and learnings have emerged.  This page summarises what we set out to do, what we learned, and what we propose as next steps.

# Project Objectives
Our primary hypothesis was that it was possible for multiple Open Source time-tracking tools to act in concert as part of a federation of systems, with their users "connected, but sovereign".

# Learnings - Technical
## Understanding Metadata
We recognised that for data to flow between those systems, a common understanding of the data they needed to exchange was required.  This initially focussed on the low-level structure (such as CSV or JSON), proposing a "union" data format [*bring in MdeJ's CLOGS article here*] to which all participating federated systems would conform.  This seemed the right approach at the time, since timesheets is ostensibly a simple domain, with relatively few concepts and associated data fields.  We then began considering the implications of metadata mapping between systems, and invested considerable effort into research and discussion of the most appropriate single public ontology to which all the relevant concepts and all metadata could be mapped, selecting [Valueflows](https://www.valueflo.ws/) for this.  We soon discovered flaws with this approach, however.

When m-ld sought to map each of its **timeld** concepts to Valueflows, we found that ontology's concept set insufficient to support a domain even as simple as timesheet data.  Furthermore, we found less concept commonality between time-tracking systems than expected - for example, Evoludata's **Tiki** tool has two fields 'Task' and 'Description', which only partially match the equivalent 'activity' concept in timeld.  A greater challenge was that there are differences in the syntactic approach between federated systems - for example, timeld uses RDF for its knowledge representation (hence URIs for every entity it stores), as does Tiki (as identifiers for timesheet entries); however, this is a syntactic, rather than a semantic use.

Another limitation that emerged is that this approach would not scale to larger and more complex domains such as Bookkeeping, with many more concepts.  Hence, the approach was adapted to identify additional public ontologies with concepts having the best match to those in the tools' data model, beginning with timeld's.

The **learning** from this: when documenting a system's data model and API, be very clear about the semantics of individual fields to ease the mapping task between federated systems - the more information is available about their meaning and definition, the easier it is to determine which properties to map other systems' metadata to.

**Follow-on hypothesis**: it is better to approach the integration aspect of federating sovereign systems by identifying the common semantic concepts between them, using Linked Data to anchor the associated metadata in each system to public ontologies

## Impacts of data retransmission by intermediate systems

The fact that each receiving system is expected to retransmit data received from sending systems has two beneficial consequences:
1. It reduces the number of point-to-point interactions required between systems, by the sending system treating each receiving system it posts to as a proxy for the other systems in the federation, which makes that federation more scaleable; and
2. In the event of defects in sending systems, the data in the overall federation may be more correct, by virtue of there bing multiple intermediate sources having furnished them.

These are hypotheses to explore further in later projects.

# Learnings - Governance