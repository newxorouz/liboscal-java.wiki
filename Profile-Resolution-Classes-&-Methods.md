# ProfileResolver
The purpose of this class is to turn profiles (which point at other profiles and catalogs) into catalogs (which, when derived from profiles are called resolved profiles).

### resolveProfile
This method takes a profile and builds a new resolved profile based on the contents of the input profile. This calls resolveImports, and then passes the resulting indexer through handleReferences, handleMerge, and handleModify before returning a new catalog constructed off of the results

### resolveImports
Iterate through each import statement listed in the profile and compile the controls they access into one large indexer. The handling of each individual import is done in resolveImport.

### resolveImport
Takes in an import statement and reads the document specified by it. It filters contents of the document based on what the import says to include. The code for this exists in Import.resolve

### handleMerge
Abstractly, this applies the contents of the merge section of the profile to the hereto produced catalog. In the code, this surfaces as calling structureFlat when the merge directive is to flatten

### structureFlat
This reshapes the catalog by passing it through the FlatteningStructuringVisitor.

# Import
It seems like during the profile resolution process the only time this class is instantiated is to promptly call its resolve method

### resolve
This method creates an indexer which it populates via the ControlSelectionVisitor. It then removes non-selected elements from the catalog it is passed using the FilterNonSelectedVisitor

# AbstractCatalogVisitor
A class that contains behavior common to many catalog visitors. Namely, how to iterate through elements of a catalog.
Though each method is given a description below for clarity, it can be summed up as walking through the tree in a depth-first order. Groups are visited before controls. When an item is visited, if it is a leaf or if all of its children are visited, then the visitor calls visitControl or visitGroup on the item (as appropriate to its type) before going back up the tree. This behavior is outlined in many methods so that specific parts of this process can be overloaded by child classes.

### visitCatalog
Walk through all groups, controls, etc. of the passed catalog. It will walk through groups first before walking through controls

### visitGroupContainer
Walks through each group contained by the passed item (being a catalog or a group). It calls visitGroupItem on each one. After this, it calls visitControlContainer on itself

### visitGroupItem
Upon arriving at a group, the visitor first puts it through visitGroupContainer, continuing the walk. Once that is complete, it puts it through visitGroupInternal.

### visitGroupInternal
Calls visitGroup, which we expect the child class to provide

### visitControlContainer
For every child control of the passed item, call visitControlItem on it.

### visitControlItem
Calls visitControlContainer on itself, before calling visitControlInternal

# AbstractCatalogEntityVisitor
An extension of AbstractCatalogVisitor that also visits the metadata and back matter during its walk.

### visitCatalog
Walk through a catalog. First walks groups and controls (via AbstractCatalogVisitor.visitCatalog) before walking the metadata and then the back matter.

# ControlSelectionVisitor
This visitor, when arriving at a group does nothing. When arriving at a control, it checks whether the control should be selected or not, and lists it in the indexer accordingly.

# FilterNonSelectedVisitor
This visitor walks through the catalog. If it arrives at a group or control that is not included, it removes it. It must promote controls which were underneath a control that is to be removed.

# FlatteningStructuringVisitor
This visitor unselects every group it visits and selects every control. Once the entire catalog has been visited, it uses FlatteningFilterNonSelectedVisitor (which uses FilterNonSelectedVisitor) to remove the groups from the catalog.

# Chart
This diagram roughly shows the flow of code. Traversing this tree in a DFS from left-to-right roughly shows the path the flow takes through the code.
```mermaid
flowchart TD
    resolveProfile[ProfileResolver.java: resolveProfile] --> resolveImports[resolveImports]
    resolveImports --> |for every import| resolveImport
    resolveImport --> resolve
    resolve[Import.class: resolve] --> CSVvC
    CSVvC(ControlSelectionVisitor.java: visitCatalog)
    resolve --> FNSVvC(FilterNonSelectedVisitor.java: visitCatalog)
    resolveProfile --> handleReferences(handleReferences*)
    resolveProfile --> handleMerge
    handleMerge --> |AS_IS| NOP(do nothing)
    handleMerge --> |STRUCTURE_FLAT| structureFlat
    structureFlat --> newDocumentNodeItem(newDocumentNodeItem*)
    structureFlat --> visitCatalog
    visitCatalog[FlatteningStructureVisitor.java: visitCatalog] --> ACEVvC
    ACEVvC[AbstractCatalogEntityVisitor.java: visitCatalog] --> ACEvC
    ACEvC[AbstractCatalogVisitor.java: visitCatalog] --> ACEvGC
    ACEvGC[visitGroupContainer] --> |for every child group| visitGroupItem
    visitGroupItem --> ACEvGC
    visitGroupItem --> |after visiting all child groups| visitGroupInternal
    visitGroupInternal --> FSVvisitGroup(FlatteningStructureVisitor.java: visitGroup)
    ACEvGC --> visitControlContainer
    visitControlContainer[AbstractCatalogEntityVisitor.java: visitControlContainer] --> ACVvCC
    ACVvCC[AbstractCatalogVisitor.java: visitControlContainer] --> |for every child control| ACVvCI
    ACVvCI[visitControlItem] --> visitControlContainer
    ACVvCI --> visitControlInternal
    visitControlInternal[AbstractCatalogEntityVisitor.java: visitControlInternal] --> FSVvisitControl(FlatteningStructureVisitor.java: visitControl)
    resolveProfile --> handleModify(handleModify*)

```