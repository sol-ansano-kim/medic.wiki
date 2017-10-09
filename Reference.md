## PluginManager
  
|`PluginManager(python)`       |                                       |
|:-----------------------------|:--------------------------------------|
|_Tester_ **test**(_str_ name) |Return the tester of the given name    |
|_Karte_ **karte**(_str_ name) |Return the karte of the given name     |
|_list_ **testerNames**()      |Returns a list with all tester names   |
|_list_ **karteNames**()       |Returns a list with all karte names    |  
  
## Visitor
  
|`Visitor(python)`                                |                                              |
|:------------------------------------------------|:---------------------------------------------|
|_None_ **test**(_Karte_ karte, _Tester_ tester)  |Test nodes with the given karte and tester    |
|_None_ **testAll**(_Karte_ karte)                |Test nodes with the given karte               |
|_dict_ **reportAll**()                           |Return a dict with all errors                 |
|_list_ **report**(_Tester_ tester)               |Return a list with errors of the given tester |
|_None_ **reset**()                               |Reset the visitor (nodes, reports)            |
  
  
## Tester
  
|`MdTester(c++)`<br>`PyTester(python)`||
|:----------------------------------------------------------------|:------------------------------------------|
|_string_ **Name**()<br>_bool_ **Name**()|Return the name of tester|
|_string_ **Description**()<br>_str_ **Description**()|Return the description of tester|
|_bool_ **Match**(_MdNode*_ node)<br>_bool_ **Match**(_PyNode_ node)|Return whether the node is a test target|
|_bool_ **IsFixable**()<br>_bool_ **IsFixable**()|Return whether the tester can fix the node|
|_MdParamContainer*_ **GetParameters**()<br>_ParamContainer_ **GetParameters**()|Return the ParamContainer of the tester|
|_MdReport*_ **test**(_MdNode*_ node)<br>_PyReport_ **test**(_PyNode_ node)|Run the check and returns MdReport(PyReport) if there was a problem, otherwise returns nullptr(None)|
|_bool_ **fix**(_MdReport*_ report, _MdParamContainer*_ params)<br>_bool_ **fix**(_PyReport_ report, _ParamContainer_ params)|Fix the given node|
  
  
## Node
  
|`MdNode(c++)`<br>`Node(python)`                                      |                                     |
|:--------------------------------------------------------------------|:------------------------------------|
|_MObject_ **&object**()<br>_MObject_ **object**()                    |Return MObject of the node           |
|_string_ **name**()<br>_str_ **name**()                              |Return the name of the node          |
|_string_ **type**()<br>_str_ **type**()                              |Return the type of the node          |
|_bool_ **isDag**()<br>_bool_ **isDag**()                             |Return whether the node is a dag node or not|
|_void_ **parents**(_MdNodeContainer*_ out)<br>_list_ **parents**()   |Return parents of the node           |
|_void_ **children**(_MdNodeContainer*_ out)<br>_list_ **children**() |Return children of the node          |
|_MDagPath_ **getPath**()<br>_MDagPath_ **getPath**()                 |Return MDagPath of the node          |
|_MFnDependencyNode&_ **dg**()<br>_MFnDependencyNode_ **dg**()        |Return MFnDependencyNode of the node |
|_MFnDagNode&_ **dag**()<br>_MFnDagNode_ **dag**()                    |Return MFnDagNode of the node        |
  
  
## Report
  
|`MdReport(c++)`<br>`PyReport(python)`                              |                                         |
|:------------------------------------------------------------------|:----------------------------------------|
|**MdReport**(_MdNode*_ node)<br>_None_ **PyReport**(_Node_ node)   |Constructor with an error node|
|**MdReport**(_MdNode*_ node, _MObject&_ components)<br>_None_ **PyReport**(_Node_ node, _MObject_ components)|Constructor with an error node and components|
|_MdNode*_ **node**()<br>_Node_ **node**()                          |Return the node of the report|
|_MObject&_ **components**()<br>_MObject_ **components**()          |Return MObject of the components|
|_void_ **addSelection**()<br>_None_ **addSelection**()             |Add the error item to the active selection list|
|_bool_ **hasComponents**()<br>_bool_ **hasComponents**()           |Return whether the report has components or not|
  
  