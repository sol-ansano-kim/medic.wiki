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

Plugin

***