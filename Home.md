# pythonでmcmdを利用するライブラリ(開発中)

## install

`pip install git+https://github.com/nysol/nysol_python.git`

## soruce install
`pip install git+https://github.com/nysol/nysol_python.git`

`python setup.py build`

`python setup.py install`


## 必要なもの

c++ compiler

boost C++ library

lib2xml Library

### 利用例1

`import nysol.mod as nm`

`xxx1 = nm.mcal(i="jp/0.csv",c="left($s{date},6)",a="month").mcut("f=month,ret_00_00").msum({"k":"month","f":"ret_00_00"})`

`xxx1.run()`

### 利用例2

`import nysol.mod as nm`

`para1 = { "i":"jp/0.csv", "c":"left($s{date},6)","a":"month"}`

`para2 = { "f":"month,ret_00_00"}`

`para3 = { "k":"month","f":"ret_00_00","o":"rls000"}`

`xxx1 = nm.mcal(para1).mcut(para2).msum(para3)`

`xxx1.run()`

### 利用例3

`import nysol.mod as nm`

`xxx1 = nm.mcal(i="0.csv",c="left($s{date},6)",a="month").mcut("f=month,ret").msum("k=month f=ret")`

`xxx2 = nm.mcal(i="0.csv",c="left($s{date},6)",a="month").mcut("f=month,ret").mjoin(k="month",f="ret:mret0000",m=xxx1)`

`xxx2.run()`

### 利用例4
`import nysol.mod as nm`

`xxx1 = nm.mcal(i="xxxx.csv",c="left($s{date},6)",a="month")`

`xxx2 = xxx1.msum({"k":"month","f":"val"})`

`for x in xxx2:`

`　　if x[6] == "201608":`

`　　　　print x`

### 利用例5
`import nysol.mod as nm`

`import nysol.shell as ns`

`rls = []`

`xxx = ns.script()`

`xxx.add( nm.readcsv("jp/0.csv") )`

`xxx.add( nm.mcal(c="left($s{date},6)",a="month"))`

`xxx.add( nm.mcut("f=month,ret_00_00") )`

`xxx.add( nm.writelist(rls) )`

`xxx.show()`

`xxx.run()`

`print rls`

### 利用例6
`import os`

`import glob`

`import nysol.mod as nm`

`ilists = glob.glob("jp/*.csv")`

`olists = [ilist.replace("jp","jpr") for ilist in ilists]`

`xxx1 = nm.mcal(c="left($s{date},6)",a="month")`

`xxx2 = xxx1.msum("k=month f=longShort")`

`xxx2.parallelrun(ilists,olists)`

