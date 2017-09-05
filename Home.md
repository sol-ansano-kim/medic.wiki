# Welcome to the medic wiki!（[日本語](https://github.com/sol-ansano-kim/medic/wiki/Japaness)）

Contents

* [How to build](https://github.com/sol-ansano-kim/medic/wiki#building)
* [Environment Setting](https://github.com/sol-ansano-kim/medic/wiki#environment)
* [How to use medic](https://github.com/sol-ansano-kim/medic/wiki#usage)
* [Writing a Karte](https://github.com/sol-ansano-kim/medic/wiki#karte)
* [Writing a custom Tester](https://github.com/sol-ansano-kim/medic/wiki#custom-tester)

***

# Building
* Required:
[SCons](http://www.scons.org)

* Clone the Medic repository and update submodules.
```sh
$ git clone https://github.com/sol-ansano-kim/medic
$ cd medic
$ git submodule update --init
```

* Run the scons command.
```sh
$ scons with-maya=[Version or Maya install directory]
```

***

# Environment

## Using pre-built package
Add the extracted package directory to MAYA_MODULE_PATH

ex)
```sh
$ export MAYA_MODULE_PATH=$MAYA_MODULE_PATH:/User/MEDICUSR/medicPacakge
```
## Setup manually

### Libs

Add lib directory to the environment variable.

| os            | directory          | environment variable  |
| :-----------: |:------------------:| :--------------------:|
| windows       | bin/[MAYAVERSION]  | PATH                  |
| linux         | lib/[MAYAVERSION]  |   LD_LIBRARY_PATH     |
| osx           | lib/[MAYAVERSION]  |  DYLD_LIBRARY_PATH    |


ex)
```sh
$ export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:/User/MEDICUSR/medic/release/lib/2018
```

### Python
Add "py/[MAYAVERSION]" to PYTHONPATH.

ex)
```sh
$ export PYTHONPATH=$PYTHONPATH:/User/MEDICUSR/medic/release/py/2018
```

### Plugins
Set plug-ins search paths. MEDIC_KARTE_PATH, MEDIC_TESTER_PATH

ex)
```sh
$ export MEDIC_KARTE_PATH=$MEDIC_KARTE_PATH:/User/MEDICUSR/medic/release/plugins/2018/Karte
$ export MEDIC_TESTER_PATH=$MEDIC_TESTER_PATH:/User/MEDICUSR/medic/release/plugins/2018/Tester
```



***

# Usage


## Using medic GUI
```python
import medicUI
medicUI.Show()
```

## Using medic module.

```python
import medic
```

Get a karte.
```python
manager = medic.PluginManager()
# manager.karte(<karte nane>)
karte_all = manager.karte("All")
```

Create a Visitor.
```python
visitor = medic.Visitor()
```

Check single 'Tester'
```python
#tester = manager.tester(<tester name>)
tester = manager.tester("HasLayer")
visitor.test(karte_all, tester)
reports = visitor.report(tester)
```


Check every 'Tester' of 'Karte'
```python
visitor.testAll(karte_all)
reports = visitor.reportAll()
```

# Karte

Write Karte in style of python's dictionary, and save as '.karte' extension file.

```python
{
    "Name": "All",
    "Description": "All testers",
    "Testers": ["*"],
}
```

The list of testers can be entered by tester name or wildcard pattern.

ex) ["FaceAssigned", "HasLayer", "Non*"]


***

# Custom Tester

Pass the custom plugin directory to 'plugin-path' when you build with scons.

```sh
$ scons plugin-path=myPluginDir
```

## C++ Tester

Include "medic/pluginapi.h" and inherit the MdTester class.
And return an instance of the custom tester class by Create().

```c++
#include "medic/pluginapi.h"

class CustomTester : public MdTester
{
    std::string Name();
    std::string Description();
    bool Match(MdNode *node);
    MdReport *test(MdNode *node);
};

MEDIC_PLUGIN_API MdTester *Create()
{
    return new CustomTester();
}
```

Name() and Description() each specify a name and description.
Match() judges whether the node is subject to test.
test() is a function to check, returns MdReport if there is a problem, nullptr otherwise.


Override IsFixable() and fix(), if you enable fixing by Tester.

```c++
...
    bool IsFixable();
    bool fix(MdReport *report, MdParamContainer *params);
...
```
fix() returns true if fixing is successful.

When defining parameters passed to fix(), override GetParameters().
```c++
...
    MdParamContainer *GetParameters();
...
```

## Python Tester

Inherit the PyTester class, and return an instance of the custom tester class by Create().

```python
import medic
from Maya import OpenMaya

class CustomTester(medic.PyTester):
    def __init__(self):
        super(CustomTester, self).__init__()

def Create():
    return CustomTester()

```

Name() and Description() each specify a name and description.
Match() judges whether the node is subject to test.
test() is a function to check, returns PyReport if there is a problem, None otherwise.


* (str) Name()
* (str) Description()
* (bool) Match(PyNode)
* (PyReport) test(PyNode)

```python
    def Name(self):
        return "CustomTester"
    def Description(self):
        return "A Custom Tester"
    def Match(self, node):
        return node.object().hasFn(OpenMaya.MFn.kDagNode)
    def tester(self, node):
        #return None
        return medic.PyReport(node)
```

Override IsFixable() and fix(), if you enable fixing by Tester.

* (bool) IsFixable()
* (bool) fix(PyReport, ParamContainer)

When defining parameters passed to fix(), override GetParameters().
* (ParamContainer) GetParameters()

***