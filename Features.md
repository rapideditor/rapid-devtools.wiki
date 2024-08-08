# History State
## Without DevTools
Outside of the devtools, in order to observe changes in the history state, developers would have to check Rapid's context via the console.

The following accesses Rapid's history under the EditSystem.

```
> editor = rapidContext.systems.editor
EditSystem {_events: Events, _eventsCount: 5, context: Context, id: 'editor', dependencies: Set(4), …}
> editor.history
(8) [Edit, Edit, Edit, Edit, Edit, Edit, Edit, Edit]
```

### Entities
Entities in history are represented by certain identifiers.
Entities starting with `w` are ways, which can represent either lines or areas.
Entities starting with `n` are nodes, which represent points within an area.

Entities with identifiers excluding a dash (`-`) are entities originally retrieved from OpenStreetMap.
Entities with identifiers including a dash (`-`) are entities created in Rapid.

Inspecting these entities, requires us to look deeper into the history object. Below is an example of inspecting changes in an area.
```
> editor.history[6].graph.entity('w-3').nodes
 ['n-9', 'n-10', 'n-11', 'n-9']

> editor.history[7].graph.entity('w-3').nodes
 ['n-9', 'n-10', 'n-11', 'n-12', 'n-9']

> editor.history[8].graph.entity('w-3').nodes
 ['n-9', 'n-10', 'n-11', 'n-12', 'n-13', 'n-9']

> editor.history[6].graph.entity('w-3').nodes
 ['n-9', 'n-10', 'n-11', 'n-9']
```

### Difference Method
The EditSystem also has a Difference method, which returns the difference between base and stable states. Difference can be used to compare any 2 graphs.

```
> d = new Rapid.Difference(editor.history[5].graph, editor.history[6].graph)
Difference {_base: _Graph, _head: _Graph, _changes: Map(4), didChange: {…}}
```