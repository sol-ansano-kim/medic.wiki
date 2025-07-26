
目次

* [ビルド](https://github.com/sol-ansano-kim/medic/wiki/Japaness#ビルド)
* [環境設定](https://github.com/sol-ansano-kim/medic/wiki/Japaness#環境設定)
* [medicの使用例](https://github.com/sol-ansano-kim/medic/wiki/Japaness#使用例)
* [Karteを作成](https://github.com/sol-ansano-kim/medic/wiki/Japaness#karte)
* [Custom Testerの作成](https://github.com/sol-ansano-kim/medic/wiki/Japaness#custom-tester)
* [Release Notes](https://github.com/sol-ansano-kim/medic/blob/master/CHANGES.md)
<!-- * [Reference](https://github.com/sol-ansano-kim/medic/wiki/Japaness#reference) -->
***

# ビルド
* Required:
[CMake](https://cmake.org)

* Medicのrepositoryとそのsubmoduleをclone・更新します。
```sh
$ git clone https://github.com/sol-ansano-kim/medic
$ cd medic
$ git submodule update --init
```

* cmakeでビルドを行います。使用例が必要な場合はbuild.sh, build.batを参考にしてください
```sh
mkdir .build
cmake -S . -B .build -DCMAKE_INSTALL_PREFIX=./release -DMAYA_VERSION=[Maya version]
cmake --build .build --config Release --target install
```

***

# 環境設定

## Pacakgeを使用する場合

MAYA_MODULE_PATHにpackageのdirectoryを追加

ex)
```sh
$ export MAYA_MODULE_PATH=$MAYA_MODULE_PATH:/User/MEDICUSR/medicPacakge
```
## マニュアル設定

### lib

以下のようにlibの環境を設定してください。

| os            | directory          | environment variable  |
| :-----------: |:------------------:| :--------------------:|
| windows       | bin/[MAYAVERSION]  | PATH                  |
| linux         | lib/[MAYAVERSION]  |   LD_LIBRARY_PATH     |
| osx           | lib/[MAYAVERSION]  |  DYLD_LIBRARY_PATH    |

ex)
```sh
$ export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:/User/MEDICUSR/medic/release/lib/2018
```

### python
PYTHONPATHに "py/[MAYAVERSION]"を設定します。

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

# 使用例


## UIを起動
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

# from v1.4.0
# medic.GetKarte(<karte nane>)
karte_all = medic.GetKarte("All")
```

visitorの作成
```python
visitor = medic.Visitor()
```

testerを取得しテストする
```python
#tester = manager.tester(<tester name>)
tester = manager.tester("NGon")
visitor.test(karte_all, tester)
reports = visitor.report(tester)

# from v1.4.0
#tester = medic.GetTester(<tester name>)
tester = medic.GetTester("NGon")
visitor.visitTester(tester)
```


karte毎テストする
```python
visitor.testAll(karte_all)
reports = visitor.reportAll()

# from v1.4.0
visitor.visitKarte(karte_all)
```


***

# Karte

Karteはpythonのdictionaryのstyleで書き、拡張子karteのファイルとして保存します。

```python
{
    "Name": "All",
    "Description": "All testers",
    "Testers": ["*"],
}
```

'Testers'にはtester名を直接もしくは、wildcard patternで記入できます。

ex) ["FaceAssigned", "HasLayer", "Non*"]



***

# Custom Tester

Custom Pluginをビルドするにはpluginのdirectoryを'plugin-path'で渡します。

```sh
$ scons plugin-path=myPluginDir
```

## C++ Tester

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

Name(), Description()はTesterの名前と説明を定義します。  
Match()はノードがチェックの対象かどうかを判断します。  
test()はチェックを行い、問題が見つかった場合はMdReportを、じゃない場合nullptrを返します。

TesterによるFixを可能にする場合はIsFixableとfixメソッドをoverrideします。

```c++
...
    bool IsFixable();
    bool fix(MdReport *report, MdParamContainer *params);
...
```
fixが成功した場合はtrueを返します。

fix用のparamterContainerを定義する場合はGetParametersメソッドをoverrideします。
```c++
...
    MdParamContainer *GetParameters();
...
```

## Python Tester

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

PyTesterを継承したクラスは以下のメソッドをoverrideする必要があります。

Name(), Description()はTesterの名前と説明を定義します。
Match()はノードがチェックの対象かどうかを判断します。
test()はチェックを行い、問題が見つかった場合はPyReportを、じゃない場合Noneを返します。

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
    def test(self, node):
        #return None
        return medic.PyReport(node)
```

またTesterによるFixを可能にする場合は以下のメソッドをoverrideします。

* (bool) IsFixable()
* (bool) fix(PyReport, ParamContainer)

fixが成功した場合はtrueを返します。

fix用のparamterContainerを定義する場合はGetParametersメソッドをoverrideします。
* (ParamContainer) GetParameters()

<!--
# Reference

[Reference page](https://github.com/sol-ansano-kim/medic/wiki/Reference) -->