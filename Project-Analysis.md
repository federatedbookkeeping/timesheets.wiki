As the project has progressed, several insights and learnings have emerged.  This page's purpose is to capture those.

# Impacts of data retransmission by intermediate systems

The fact that each receiving system is expected to retransmit data received from sending systems has two beneficial consequences:
1. It reduces the number of point-to-point interactions required between systems, by the sending system treating each receiving system it posts to as a proxy for the other systems in the federation, which makes that federation more scaleable; and
2. In the event of defects in sending systems, the data in the overall federation may be more correct, by virtue of there bing multiple intermediate sources having furnished them.

These are hypotheses to explore further in later projects.