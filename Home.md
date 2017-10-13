# pythonでmcmdを利用するライブラリ(開発中)

## install

`pip install git+https://github.com/nysol/nysol_python.git`

## 必要なもの

c++ compiler

boost C++ library

lib2xml Library

### 利用例1

`import nysolmod as n`

`xxx1 = n.mcal(i="jp/0.csv",c="left($s{date},6)",a="month").mcut("f=month,ret_00_00").msum({"k":"month","f":"ret_00_00"})`

`xxx1.run()`

### 利用例2

`import nysolmod as n`

`para1 = { "i":"jp/0.csv", "c":"left($s{date},6)","a":"month"}`

`para2 = { "f":"month,ret_00_00"}`

`para3 = { "k":"month","f":"ret_00_00","o":"rls000"}`

`xxx1 = n.mcal(para1).mcut(para2).msum(para3)`

`xxx1.run()`

### 利用例3

`import nysolmod as n`

`xxx1 = n.mcal(i="0.csv",c="left($s{date},6)",a="month").mcut("f=month,ret").msum("k=month f=ret")`

`xxx2 = n.mcal(i="0.csv",c="left($s{date},6)",a="month").mcut("f=month,ret").mjoin(k="month",f="ret:mret0000",m=xxx1)`

`xxx2.run()`

### 利用例4
`import nysolmod as n`

`xxx1 = n.mcal(i="xxxx.csv",c="left($s{date},6)",a="month")`

`xxx2 = xxx1.msum({"k":"month","f":"val"})`

`for x in xxx2:`

`　　if x[6] == "201608":`

`　　　　print x`

### 利用例5
`import nysolmod as n`

`from nysolmod.nysolshSequence import NysolShellSequence`

`xxx = NysolShellSequence()`

`xxx.add( n.mcal(i="jp/0.csv",c="left($s{date},6)",a="month") )`

`xxx.add( n.mcut("f=month,ret_00_00") )`

`xxx.show()`

`rls = xxx.run()`

### 利用例6
`import os`

`import glob`

`import nysolmod as n`

`ilists = glob.glob("jp/*.csv")`

`olists = [ilist.replace("jp","jpr") for ilist in ilists]`

`xxx1 = n.mcal(c="left($s{date},6)",a="month")`

`xxx2 = xxx1.msum("k=month f=longShort")`

`xxx2.parallelrun(ilists,olists)`

