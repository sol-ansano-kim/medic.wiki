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
|:-------------------------------------------------------------|:---------------------------------------|
|_string_ **Name**()<br>_bool_ **Name**()|Return the name of tester|
|_string_ **Description**()<br>_str_ **Description**()|Return the description of tester|
|_bool_ **Match**(_MdNode*_ node)<br>_bool_ **Match**(_PyNode_ node)|Determines whether the node is a test target|
|_bool_ **IsFixable**()<br>_bool_ **IsFixable**()|Return |
|_MdParamContainer*_ **GetParameters**()<br>_ParamContainer_ **GetParameters**()||
|_MdReport*_ **test**(_MdNode*_ node)<br>_PyReport_ **test**(_PyNode_ node)||
|_bool_ **fix**(_MdReport*_ report, _MdParamContainer*_ params)<br>_bool_ **fix**(_PyReport_ report, _ParamContainer_ params)||
  
  
## Node
  
|c++                                         |python                      |
|:-------------------------------------------|:---------------------------|
|`MdNode(c++)`                                    |`Node(python)`                      |
|_MObject_ **&object**()                     |_MObject_ **object**()      |
|_string_ **name**()                         |_str_ **name**()            |
|_string_ **type**()                         |_str_ **type**()            |
|_bool_ **isDag**()                          |_bool_ **isDag**()          |
|_void_ **parents**(_MdNodeContainer*_ out)  |_list_ **parents**()        |
|_void_ **children**(_MdNodeContainer*_ out) |_list_ **children**()       |
|_MDagPath_ **getPath**()                    |_MDagPath_ **getPath**()    |
|_MFnDependencyNode&_ **dg**()               |_MFnDependencyNode_ **dg**()|
|_MFnDagNode&_ **dag**()                     |_MFnDagNode_ **dag**()      |
  
  
## Report
  
|c++                                                |python                                                |
|:--------------------------------------------------|:-----------------------------------------------------|
|`MdReport(c++)`                                         |`PyReport(python)`                                            |
|**MdReport**(_MdNode*_ node)                       |_None_ **PyReport**(_Node_ node)                      |
|**MdReport**(_MdNode*_ node, _MObject&_ components)|_None_ **PyReport**(_Node_ node, _MObject_ components)|
|_MdNode*_ **node**()                               |_Node_ **node**()                                     |
|_MObject&_ **components**()                        |_MObject_ **components**() **(MISSING)**              |
|_void_ **addSelection**()                          |_None_ **addSelection**()                             |
|_bool_ **hasComponents**()                         |_bool_ **hasComponents**()                            |
  
  