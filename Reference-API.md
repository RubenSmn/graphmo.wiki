### *interface* GraphViewConfig
- **parent**: Element
- **handler?**: GraphInputHandler
- **state?**: GraphState

### *class* GraphView
Handles the view of the graph
- *new* **GraphView**(config: GraphViewConfig): GraphState
  > creates a new state from the given config\
  > default handler: DefaultInputHandler\
  > default state: DefaultState
- **addNode**(node: GraphNode): void
  > add new node to the state of the view and draw the node on the canvas
- **connectNode**(nodeA: GraphNode, nodeB: GraphNode): void
  > add new conn between nodeA and nodeB and update the canvas
- **getNodeWithin**(x: number, y: number): GraphNode | null
  > checks if there is a node on coordinate x,y\
  > if there is a node on coordinate x,y returns the node, else null
- **updateCanvas**(): void
  >  clean the canvas and redraw all the nodes and conns of the state

---

### *interface* GraphStateConfig
- **nodes?**: GraphNode[]
- **conns?**: GraphConn[]

### *class* GraphState
- *new* **GraphState**(config?: GraphStateConfig = {}): GraphState
  > creates a new state from the given config
- **has**(elm: GraphNode | GraphConn): boolean
  > checks whether the element exists in the state\
  > returns true if exists, false if not
- **addOffsetToNodes**(x: number, y: number): void
  > adds an offset of x,y to all the nodes in the state
- *static* **fromGraph**(graph: { [key: string]: string[] ): GraphState
  > creates a new state from the given graph
- *static* **fromEdges**(edges: string[][] ): GraphState
  > creates a new state from the given edges

---

### *interface* GraphNodeConfig
- **x**: number
- **y**: number
- **radius?**: number
- **fillStyle?**: string
- **strokeStyle?**: string
- **activeStyle?**: string
- **active?**: boolean
- **text?**: string

### *class* GraphNode
- *new* **GraphNode**(config: GraphNodeConfig): GraphNode
  > creates a new node from the given config
- **draw**(ctx: CanvasRenderingContext2D): void
  > draws a simple node on the given ctx
- **setPos**(x: number, y: number): void
  > set new pos
- **isInbounds**(x: number, y: number): boolean
  > check if x,y is within the node's radius

---

### *interface* GraphConnConfig
- **nodeA**: GraphNode
- **nodeB**: GraphNode
- **strokeStyle?**: string

### *class* GraphConn
- *new* **GraphConn**(config: GraphConnConfig): GraphConn
  > creates a new conn from the given config
- **draw**(ctx: CanvasRenderingContext2D): void
  > draws a line between nodeA and nodeB on the given ctx