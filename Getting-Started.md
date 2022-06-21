Here you can find the basic examples on how to get started!

### Hello World!
This is the fastest way to get started, this will initialize the `GraphView` with a default state and handler

```ts
import { GraphView } from 'graphmo'

const container = document.getElementById('container')

const graph = new GraphView({
  parent: container
})
```

---

### View with a simple custom State
```ts
import {
  GrapView,
  GraphState,
  GraphNode,
  GraphConn
} from 'graphmo'

const container = document.getElementById('container')

// create nodes
const nodes = [
  new GraphNode({
    x: 0,
    y: 0,
    text: 'node 0'
  }),
  new GraphNode({
    x: 100,
    y: 100,
    text: 'node 1'
  })
]

// create conns between nodes
const conns = [
  new GraphConn({
    nodes[0],
    nodes[1]
  })
]

// initialize state
const customState = new GraphState({
  nodes: nodes,
  conns: conns
})

const graph = new GraphView({
  parent: container,
  state: customState,
})
```

---

### Create State from graph data
```ts
import { GraphView, GraphState } from 'graphmo'

const container = document.getElementById('container')

const graphData = {
  'i': ['j', 'k'],
  'j': ['i'],
  'k': ['i', 'm', 'l'],
  'm': ['k'],
  'l': ['k'],
  'o': ['n'],
  'n': ['o']
}

const graph = new GraphView({
  parent: container,
  state: GraphState.fromGraph(graphData)
})
```

---

### Create State from edges
```ts
import { GraphView, GraphState } from 'graphmo'

const container = document.getElementById('container')

const edges = [
  ['i', 'j'],
  ['k', 'i'],
  ['m', 'k'],
  ['k', 'l'],
  ['o', 'n']
]

const graph = new GraphView({
  parent: container,
  state: GraphState.fromEdges(edges)
})
```