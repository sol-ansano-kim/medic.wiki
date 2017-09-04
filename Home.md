Welcome to the medic wiki!（[日本語](https://github.com/sol-ansano-kim/medic/wiki/Japaness)）

Contents

* [How to build](https://github.com/sol-ansano-kim/medic/wiki#building)
* [Environment Setting](https://github.com/sol-ansano-kim/medic/wiki#environment)
* [How to use medic](https://github.com/sol-ansano-kim/medic/wiki#usage)
* [Write custom plugin](https://github.com/sol-ansano-kim/medic/wiki#custom-plugin)

***

# Building
* Required:
[SCons](http://www.scons.org)

* Clone the Medic repository and submodules.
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

## Pacakgeを使用する場合

MAYA_MODULE_PATHにpackageのdirectoryを追加

ex)
```sh
$ export MAYA_MODULE_PATH=$MAYA_MODULE_PATH:/User/MEDICUSR/medicPacakge
```
## manual設定

### lib
windowsの場合PATHに、linuxの場合LD_LIBRARY_PATH、osxの場合DYLD_LIBRARY_PATHに　"lib/[MAYAVERSION]"を追加

ex)
```sh
$ export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:/User/MEDICUSR/medic/release/lib/2018
```

### python
PYTHONPATHに "py/[MAYAVERSION]"を設定

ex)
```sh
$ export PYTHONPATH=$PYTHONPATH:/User/MEDICUSR/medic/release/py/2018
```

### Plugins

MedicのKarteとTesterは次の環境変数で追加することができます。"MEDIC_KARTE_PATH", "MEDIC_TESTER_PATH"

ex)
```sh
$ export MEDIC_KARTE_PATH=$MEDIC_KARTE_PATH:/User/MEDICUSR/medic/release/plugins/2018/Karte
$ export MEDIC_TESTER_PATH=$MEDIC_TESTER_PATH:/User/MEDICUSR/medic/release/plugins/2018/Tester
```



***

# Usage


## UIを使用
```python
import medicUI
medicUI.Show()
```

## medic単体で使用

```python
import medic
```

karteを取得
```python
manager = medic.PluginManager()
# manager.karte(<karte nane>)
karte_all = manager.karte("All")
```

visitorの作成
```python
visitor = medic.Visitor()
```

testerを取得しテストする
```python
#tester = manager.tester(<tester name>)
tester = manager.tester("HasLayer")
visitor.test(karte_all, tester)
reports = visitor.report(tester)
```


karte毎テストする
```python
visitor.testAll(karte_all)
reports = visitor.reportAll()
```



***

# Custom Plugin

Custom Pluginをbuildするにはpluginのdirectoryを'plugin-path'で渡します。

```sh
$ scons plugin-path=myPluginDir
```

## Custom Tester(c++)

Custom Testerを作成する時は"medic/pluginapi.h"をincludeし、MdTesterを継承したクラスを作成します。
またclassのinstance返すCreate()を用意します。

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

TesterによるFixを可能にする場合はIsFixableとfixメソッドをoverrideします。

```c++
...
    bool IsFixable();
    bool fix(MdReport *report, MdParamContainer *params);
...
```


fix用のparamterContainerを定義する場合はGetParametersメソッドをoverrideします。
```c++
...
    MdParamContainer *GetParameters();
...
```

## Custom Tester(python)

Custom TesterはPyTesterを継承する必要があります。またclassのinstanceを返すCreate()を用意します。

```python
import medic
from Maya import OpenMaya

class CustomTester(medic.PyTester):
    def __init__(self):
        super(CustomTester, self).__init__()

def Create():
    return CustomTester()

```

PyTesterを継承したクラスは以下のmethodをoverrideする必要があります。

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

また、TesterによるFixを可能にする場合は以下のmethodをoverrideします。

* (bool) IsFixable()
* (bool) fix(PyReport, ParamContainer)

fix用のparamterContainerを定義する場合はGetParametersメソッドをoverrideします。
* (ParamContainer) GetParameters()

***