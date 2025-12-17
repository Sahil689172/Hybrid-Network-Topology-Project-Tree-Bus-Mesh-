# 📘 README — Hybrid Network Topology Project (Tree + Bus + Mesh)

**Computer Networks Laboratory — Scilab + NARVAL Toolbox**

## 1. Project Overview

This project focuses on designing and analyzing a Hybrid Network Topology using Scilab and the NARVAL Graph Toolbox.

The hybrid network combines Tree, Bus, and Mesh topologies to improve:

- Scalability
- Reliability
- Fault tolerance
- Structural flexibility

The constructed hybrid topology has **25 nodes**, divided as:

- **Tree Topology**: Nodes 1–7
- **Bus Topology**: Nodes 8–17
- **Mesh Topology**: Nodes 18–25

After creating the network, the project performs:

- Graph visualization
- Node & edge numbering
- Colouring nodes by topology
- Counting edges per node
- Obtaining total nodes & edges
- Scenario-based analysis

## 2. Software Requirements

- Scilab 6.0+
- NARVAL Toolbox (Graphs) installed via ATOMS
- CN Lab experiment files (Experiments 1–5 & 11)

### Installation Steps

1. Install Scilab from [scilab.org](https://www.scilab.org)
2. In Scilab:
   - Applications → ATOMS → Modules Manager → Graphs → NARVAL
   - Restart Scilab.
3. Download CN lab experiments from [scilab.in](https://www.scilab.in).

## 3. Topology Breakdown

### Tree Topology (Nodes 1–7)

Hierarchical communication between departments.

**Connections:**
- 1–2, 1–3, 2–4, 2–5, 3–6, 3–7

### Bus Topology (Nodes 8–17)

Linear continuous backbone for lab/corridor systems.

**Connections:**
- 8–9–10–11–12–13–14–15–16–17

### Mesh Topology (Nodes 18–25)

High-redundancy server cluster.

Used minimal cycle mesh to maintain compatibility:
- 18–19–20–21–22–23–24–25–18

### Hybrid Integrations

The topologies are connected using:

- **7 → 8**       (Tree → Bus)
- **17 → 18**     (Bus → Mesh)
- **25 → 18**     (Mesh interlink)

## 4. Project Functionalities

### 4.1 Graph Creation

Graph constructed using:
```
NL_G_MakeGraph()
```

### 4.2 Display Topology

```
NL_G_ShowGraph()
```

### 4.3 Show Nodes & Edges

```
NL_G_ShowGraphNE()
```

### 4.4 Colour Topology Sections

- Tree → Green
- Bus → Blue
- Mesh → Red

Using:
```
[go, f] = NL_G_HighlightNodes(...)
```

### 4.5 Node Degree & Max Degree

Using:
```
NL_G_EdgesOfNode()
```

Lists number of edges per node and identifies the most connected node.

### 4.6 Total Nodes & Edges

Using:
```
NL_G_GraphSize()
```

## 5. Scenario-Based Question

### Scenario: Emergency Routing in Hybrid Network

A faculty computer connected at **Node 4** (Tree) needs to send an urgent message to the analytics server at **Node 22** (Mesh).

During this transmission:

- **Bus Node 12 fails**, breaking part of the corridor backbone.

### Your Tasks:

1. Identify the original shortest path from Node 4 → 22.
2. After Bus Node 12 failure, determine the new rerouted path.
3. Calculate the hop count for both routes.
4. Explain how the mesh topology maintains connectivity.
5. Suggest one improvement to increase overall network reliability.

## 6. Learning Outcomes

After completing this experiment, you will understand:

- ✔ Hybrid topology construction
- ✔ Merging multiple topology structures
- ✔ Visual graph representation in Scilab
- ✔ Highlighting and analysing nodes
- ✔ How redundancy improves network routing
- ✔ Fault tolerance in hybrid models

## 7. Conclusion

This project demonstrates the creation, visualisation, and analysis of a Hybrid Network Topology using Scilab's NARVAL toolbox.

By combining Tree, Bus, and Mesh structures, the hybrid network achieves:

- Improved connectivity
- Reduced chances of network failure
- Better routing and redundancy
- Realistic simulation of enterprise networks

This experiment enhances both conceptual and practical understanding of advanced Computer Network architectures.

