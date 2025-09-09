# `AStar.java`

Main pathfinding algorithm. Here's our definition of AStar:

```java
    @Override
    public Queue<Vector2> findPath(ITraversable start, ITraversable target) {
        Node startNode = new Node(start);
        Node targetNode = new Node(target);

        Queue<Node> frontier = new PriorityQueue<>();
        List<Node> visited = new LinkedList<>();

        // Init start node
        startNode.cost = 0;
        startNode.heuristic = computeManhattanDistance(startNode, targetNode);
        startNode.parent = null;

        frontier.add(startNode);

        System.out.println("findPath - from " + start + " to " + target + "startNode = " + startNode);

        while(!frontier.isEmpty() && !frontier.peek().equals(targetNode)) {
            Node currNode = frontier.poll();
            visited.add(currNode);

            List<Node> neighbours = getNeighbours(currNode);
            for(Node neighbour : neighbours) {
                float nextNodeCost = currNode.cost + computeManhattanDistance(currNode, neighbour);

                // The node has not been visited so far, nor has been added
                // for further inspection in the frontier, we need to consider it
                if(currNode.isTraversable() && !frontier.contains(neighbour) && !visited.contains(neighbour)) {

                    // Expand the frontier
                    neighbour.cost = nextNodeCost;
                    neighbour.heuristic = computeManhattanDistance(neighbour, targetNode);
                    neighbour.parent = currNode;

                    // Push to frontier
                    frontier.add(neighbour);
                }
            }
        }

        // Reconstruct path
        Node reachedTargetNode = frontier.poll();
        Stack<Node> pathStack = new Stack<>();

        Node curr = reachedTargetNode;
        while(curr.parent != null) {
            pathStack.push(curr);
            curr = curr.parent;
        }

        Queue<Vector2> path = new LinkedList<>();
        while(!pathStack.isEmpty()) {
            path.add(pathStack.pop().getTraversable().getPosition());
        }

        return path;
    }
```

The `getTotalCost` method is implemented in a dumb way on purpose, it ignores the cost modifiers on the fields, but however, they are taken into account when calculating path cost. This is done in order to make the gameplay a bit more interesting. Additional mechanics were planned, such as adjusting how smart the algorithm is based on buffs / debuffs, but this is currently not implemented.

```java
        // public float getTotalCost() { return (cost + heuristic) * this.t.getCostModifier(); }

        public float getTotalCost() { return (cost + heuristic); }
```