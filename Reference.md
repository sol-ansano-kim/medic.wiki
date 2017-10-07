# Tester
|c++                                                           |python                                  |  |
|:-------------------------------------------------------------|:---------------------------------------|:-|
|`MdTester`                                                    |`PyTester`                              |  |
|_string_ **Name**()                                           |_bool_ **Name**()                       |  |
|_string_ **Description**()                                    |_str_ **Description**()                 |  |
|_bool_ **Match**(_MdNode*_ node)                              |_bool_ **Match**(_PyNode_ node)         |  |
|_bool_ **IsFixable**()                                        |_bool_ **IsFixable**()                  |  |
|_MdParamContainer*_ **GetParameters**()                       |_ParamContainer_ **GetParameters**()    |  |
|_MdReport*_ **test**(_MdNode*_ node)                          |_PyReport_ **test**(_PyNode_ node)      |  |
|_bool_ **fix**(_MdReport*_ report, _MdParamContainer*_ params)|_bool_ **fix**(_PyReport_ report, _ParamContainer_ params)|  |
  
  
# Node
|c++                                         |python                      |  |
|:-------------------------------------------|:---------------------------|:-|
|`MdNode`                                    |`Node`                      |  |
|_MObject_ **&object**()                     |_MObject_ **object**()      |  |
|_string_ **name**()                         |_str_ **name**()            |  |
|_string_ **type**()                         |_str_ **type**()            |  |
|_bool_ **isDag**()                          |_bool_ **isDag**()          |  |
|_void_ **parents**(_MdNodeContainer*_ out)  |_list_ **parents**()        |  |
|_void_ **children**(_MdNodeContainer*_ out) |_list_ **children**()       |  |
|_MDagPath_ **getPath**()                    |_MDagPath_ **getPath**()    |  |
|_MFnDependencyNode&_ **dg**()               |_MFnDependencyNode_ **dg**()|  |
|_MFnDagNode&_ **dag**()                     |_MFnDagNode_ **dag**()      |  |

# ****Report****

|c++                                                |python                                                |  |
|:--------------------------------------------------|:-----------------------------------------------------|:-|
|`MdReport`                                         |`PyReport`                                            |  |
|**MdReport**(_MdNode*_ node)                       |_None_ **PyReport**(_Node_ node)                      |  |
|**MdReport**(_MdNode*_ node, _MObject&_ components)|_None_ **PyReport**(_Node_ node, _MObject_ components)|  |
|_MdNode*_ **node**()                               |_Node_ **node**()                                     |  |
|_MObject&_ **components**()                        |_MObject_ **components**() **(MISSING)**              |  |
|_void_ **addSelection**()                          |_None_ **addSelection**()                             |  |
|_bool_ **hasComponents**()                         |_bool_ **hasComponents**()                            |  |


# Visitor
|python                                           |  |
|:------------------------------------------------|:-|
|`Visitor`                                        |  |
|_None_ **test**(_Karte_ karte, _Tester_ tester)  |  |
|_None_ **testAll**(_Karte_ karte)                |  |
|_dict_ **reportAll**()                           |  |
|_list_ **report**()                              |  |
|_None_ **reset**()                               |  |

# PluginManager

|python                        |  |
|:-----------------------------|:-|
|`PluginManager`               |  |
|_Tester_ **test**(_str_ name) |  |
|_Karte_ **karte**(_str_ name) |  |
|_list_ **testerNames**()      |  |
|_list_ **karteNames**()       |  |