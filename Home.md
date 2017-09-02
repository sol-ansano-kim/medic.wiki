Welcome to the medic wiki!


***

# Building
Required:
[SCons](http://www.scons.org)

Clone the Medic repository and submodules.
```sh
$ git clone https://github.com/sol-ansano-kim/medic
$ cd medic
$ git submodule update --init
```

Run the scons command.
```sh
$ scons with-maya=<Version or Maya install directory> 
```

***

# Usage


UIを使用する場合
```python
import medicUI
medicUI.Show()
```

medicはUI無しで使用できます。

```python
import medic
```

karteを取得
```python
manager = medic.PluginManager()
karte_all = manager.karte("All")
```

visitorの作成
visitor = medic.Visitor()
visitor.testAll(karte_all)
reports = visitor.reportAll()

visitor = medic.Visitor()

for tester_name in manager.testerNames():
    tester = manager.tester(tester_name)
    if karte_all.hasTester(tester):
        visitor.test(karte_all, tester)
reports = visitor.reportAll()
```


***

Plugin

***