![Fosforo logo](images/logos/fosforo_double_spiral.png)

# How does **fósforo** work?

## The flow: loops, edges and predges

The image-processing flow of **fósforo** is performed iteratively. During an iteration or step, all operation nodes process their inputs and produce their output in an ordered manner. This iterative flow makes us think about how to treat loops.

A _loop_ is formed whenever two or more nodes in a graph are connected forming a closed path. If we select any node from a loop and follow its connections through the loop, the process will bring us back to the starting node. In other words, the input of any node depends on the output of the same node. This might seem a bit weird, since during an iteration a node must have operated on its inputs to produce its output, and at least one of those inputs is that output. So, given a graph with loops, where do we start processing input images? How do we understand the flow of the system?

We solve this weird issue by following the example of Alexander the Great: we cut the loops. Once cut, a loop is no longer a loop but a chain of operations that can be sequentially carried out during an iteration. For this purpose we define two kinds of connections: edges and _predges_. During an iteration, an edge links the output of a node to the input of another node, whereas a predge links a node's previous iteration output to the input of another node. A predge corresponds to a loop's cut connection and any loop must have at least one predge.

## Sorting algorithm

The order of the operations within an iteration is given by the following sorting algorithm. Any node with no inputs nor outputs is discarded. We select as initial nodes those which have no inputs but some outputs, and those whose inputs are all predges or edges connecting to seeds. These kinds of nodes do not depend on the output of any other node within an iteration, so they can be computed in the first place. The rest of the nodes can be computed only if their input nodes have been computed. So we check for this condition iteratively and when a node meets it, we set it as computed and add it to the sorted list. We do this while there are pending nodes.