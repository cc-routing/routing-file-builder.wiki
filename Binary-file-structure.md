# Class-like description

```java
class SaraApp {
    Int2 regionCount;
    Region[int2] regions;
}
 
class Region {
    ZeroLayer zeroLayer;
    Int1 overLayersCounts;
    Int[int1] layerMap;
    OverLayer[int1] overLayers;
    int2 turnTablesCount;
    TurnTable[int2] turnTables;
}
 
class TurnTable{
    Int2 size;
    Matrix ???;
}
 
class ZeroLayer {
    Int4 zeroCellCount; 
    Int4[int3] cellMap;
    ZeroCell[int3] zeroCells;
}
 
class ZeroCell {
    Int4 byteCount;
    Int2 nodeCount;
    Int4[int2] nodeMap;
    Node[int2] nodes;
    Int4 edgeCount;
    Int4[int4] edgeMap;
    Edge[int4] edges;
}
 
class Link3 {
    Int2 region;
    Int4 cell;
    Int2 index;
}
 
class Node {
    Int4 turnTable;
    Int1 inEdgesCount;
    Int4[int1] inEdges;
    Int1 outEdgesCount;
    Int4[int1] outEdges;
}
 
class Edge {
    Link3 node;
    Int1 turnIndexIn;
    Int1 turnIndexOut;
    Int1 bordersCount;
    Link2[int1] borders;
}
 
class Link2 {
    Int4 cell;
    Int4 index;
}
 
class OverLayer {
    Int2 overCellCount;
    OverCell[int2] overCells;
}
 
class OverCell {
    Int4 byteCount;
    Int4 entryEdgesCount;
    Link2[int4] entryEdges;
    Int4 exitEdgesCount;
    Link2[int4] exitEdges;
}
 
class MldState {
    Int2 region;
    Int4 cell;
    Int4 edge;
    Int2 node;
    Int? metrics;
}
```