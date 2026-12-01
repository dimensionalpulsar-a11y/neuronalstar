# NeuronalStar — 3D Semantic Neural Browser

**NeuronalStar** is an interactive 3D semantic graph navigator and spatial knowledge explorer engineered to visualize high-dimensional digital identities, social network topologies, and real-time vector embeddings directly inside a hardware-accelerated WebGL viewport.

### Technical Architecture & Rendering Pipeline
At its core, the application maps semantic entities and user profiles into a 3D force-directed / spherical manifold. Nodes are positioned dynamically using cosine-similarity proximity metrics and cluster-attraction forces, allowing users to visually inspect semantic neighborhoods, bridge nodes, and influence hubs without flat-table cognitive overload.

The rendering layer leverages GPU-instanced WebGL geometry, custom shader materials for glowing synaptic edges, and smooth quaternion camera interpolation (`OrbitControls` + raycasted node picking). Even with dense multi-cluster graphs, frame pacing remains fluid by batching edge draw calls and decoupling layout physics ticks from the render loop.

### Key Capabilities
- **Semantic Vector Clustering:** Groups explorers, topics, and digital identities by contextual similarity and shared interaction graphs.
- **Interactive 3D Raycasting:** Hover and click inspection of individual neural nodes with instant metadata cards and neighbor highlighting.
- **Real-Time Graph Filtering:** Dynamic search, cluster isolation, and degree-centrality filtering directly in the browser.

## Links
- **Portfolio:** https://dimensionalpulsar-portafolios.static.hf.space
- **Live App:** https://dimensionalpulsar-neuronalstar.static.hf.space
