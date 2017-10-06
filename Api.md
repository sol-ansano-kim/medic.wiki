# Tester
|c++                                          |python                                   |  |
|:--------------------------------------------|:----------------------------------------|:-|
|MdTester                                     |PyTester                                 |  |
|_string_ **Name** ()                         |_bool_ **Name** ()                       |  |
|_string_ **Description** ()                  |_str_ **Description** ()                 |  |
|_bool_ **Match** (MdNode*)                   |_bool_ **Match** (PyNode)                |  |
|_bool_ **IsFixable** ()                      |_bool_ **IsFixable** ()                  |  |
|_MdParamContainer*_ **GetParameters** ()     |_ParamContainer_ **GetParameters** ()    |  |
|_MdReport*_ **test** (MdNode*)               |_PyReport_ **test** (PyNode)             |  |
|_bool_ **fix** (MdReport*, MdParamContainer*)|_bool_ **fix** (PyReport, ParamContainer)|  |
  
  
# Node
|c++                                    |python                       |  |
|:--------------------------------------|:----------------------------|:-|
|MdNode                                 |Node                         |  |
|_MObject_ **&object** ()               |_MObject_ **object** ()      |  |
|_string_ **name** ()                   |_str_ **name** ()            |  |
|_string_ **type** ()                   |_str_ **type** ()            |  |
|_bool_ **isDag** ()                    |_bool_ **isDag** ()          |  |
|_void_ **parents** (MdNodeContainer*)  |_list_ **parents** ()        |  |
|_void_ **children** (MdNodeContainer*) |_list_ **children** ()       |  |
|_MDagPath_ **getPath** ()              |_MDagPath_ **getPath** ()    |  |
|_MFnDependencyNode&_ **dg** ()         |_MFnDependencyNode_ **dg** ()|  |
|_MFnDagNode&_ **dag** ()               |_MFnDagNode_ **dag** ()      |  |

# ****Report****

|c++                            |python                            |  |
|:------------------------------|:---------------------------------|:-|
|MdReport                       |PyReport                          |  |
|**MdReport** (MdNode*)           |_None_ *PyReport* (Node)          |  |
|MdReport (MdNode*, MObject&) |_None_ *PyReport* (Node, MObject) |  |
|_MdNode*_ *node* ()            |_Node_ *node* ()                  |  |
|_MObject&_ *components* ()     |                                  |  |


# Visitor (python)
|python                |  |
|:---------------------|:-|
|*test* (Karte, Tester)|  |
|*testAll* (Karte)     |  |
|_dict_ reportAll ()   |  |
|_list_ report ()      |  |
|*reset* ()            |  |

# PluginManager