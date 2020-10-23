# HiView 2.7 User Guide

## Introduction

The HiView is an interactive web-based visualization tool of hierarchical models.
 
 Hierarchical models provide an effective abstraction of data in many scientific fields. In systems biology, such models are based on grouping biological entities (e.g. genes, proteins, cells, species) into _systems_ at multiple scales. The main feature of hierarchical models is the nesting of systems, i.e. a small system can be seen as a subcomponent of one or more large systems.

## Why using HiView
Hierarchical models often contain pleiotropic systems, i.e. a system can be a child of multiple parent systems. As a result, models take the form of directed acyclic graphs (DAGs), making it challenging to clearly visualize models with traditional formats like dendrograms. HiView allows the user to interactively zoom across many scales in the model, from an expansive view of the entire hierarchy to more focused views of particular systems; HiView also includes convenient searching functions, which makes it easier to locate any entity of interest in the model.  

HiView is tightly integrated with the research and tools in network biology. In HiView, each system can be coupled with network data to show the interactions between members of the system. HiView also provides APIs to Cytoscape, NDEx, GeneCards, and Enrichr, making it easy to query and expand the information of genes and systems of interest.  

## How to use HiView

The HiView interface includes the following components: 
1. [Model view]() 
2. [Data View](#dataview) 
3. Search panel
4. Enrichment panel 
5. Control panel

### Model View

The model view takes the majority of the interface. HiView uses a circle packing view from D3.js to represent the nested systems. In the viewport upon instantiating a session, the outer circle is the _root_ of the model (a system containing all subsystems and genes), and the inner circles represent all the 1st level subsystems. The name of each system is shown in each circle. 

> Note: here we use "genes" as a general term referring to all terminal entities (i.e. those do not have further substructures) in a model; since the design of HiView was mainly motivated by visualizing hierarchical models of genes, and there are functionalities developed specifically for genes (such as APIs for NDEx-iQuery, GeneCards, and Enrichr). Nonetheless, HiView does not require the terminal entities to be genes. 

The model can be browsed with intuitive mouse operations:  
* Double-click on a circle: expand a system and display all the subsystems and genes in the next level. Also, it will load a in the Data View
    - Double-click on a gene will display the information of the gene, such as aliases, gene IDs, and associated GO terms.
* Hold and drag: move the viewport
* Scroll the mouse: zoom in and out for the viewport
* Hovering on a circle: when the viewport focuses on a system and if there is a network in the data view, hovering mouse on the circle of a subsystem will highlight the genes belonging to this subsystem in the network.

> Note: if a system/gene is a child of multiple parent systems, it will appear to be nested inside the circles of all its parent systems. 

### Data view <a name="dataview">

The data view is on the right side of the interface. The user can browse the interaction network supporting a 

### Search panel

### Enrichment panel

### Control panel

## How to upload your data to HiView

The user can create a customized hierarchical model and upload it to HiView via the [DDOT](https://github.com/idekerlab/ddot) package. Please see the 
[tutorial](https://github.com/fanzheng10/ddot/blob/master/examples/1.0.1_HiView_tutorial/hiview_tutorial.ipynb) we provide (which requires DDOT v1.0.1+ and HiView 2.6+)

## References

If you use HiView in research we wish you cite either of the following papers:

Zheng, F. et al. Convergence of cancer mutations on a hierarchy of protein systems.
Under review.

Yu, M. K. et al. DDOT: A Swiss Army Knife for Investigating Data-Driven Biological Ontologies. Cell Syst 8, 267–273.e3 (2019)


