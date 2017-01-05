# Use of Namespaces and Contexts

Data is organised hierarchically in global namespace, functions and config variables in directories/contexts, following best practice recommended [here](http://code.kx.com/q4m3/12_Workspace_Organization/) and [here](https://groups.google.com/forum/#!msg/personal-kdbplus/rwWTHj18PCU/HbAZLVP6CgAJ)

Examples will follow soon.

# Backtesting/Live Trading Modes Duality

````
.marketh: 0
upd.order: {i+::x}
\d .market
upd.order: {i+::x}

msg:{[w;x] $[-7=type w; @[w;x]; .[w;x]]}

.market (`upd;`order; 1) /'type
.marketh [`upd;`order; 1] /'length
\t:1000000 .marketh (`upd;`order; 1) / ok 2000ms on localhost
\t:1000000 .market.upd.order 1 / ok 422ms

\t:1000000 @[.marketh; (`upd;`order; 1)] / ok +50ms
\t:1000000 @[get `.marketh; (`upd;`order; 1)] / ok +200ms
\t:1000000 @[value `.marketh; (`upd;`order; 1)] / ok +200ms

\t:1000000 .market [`upd;`order; 1] / ok 687ms
\t:1000000 .[.market; (`upd;`order; 1)] / ok 793ms
\t:1000000 .[`.market; (`upd;`order; 1)] / ok 793ms
\t:1000000 .[;(`upd;`order; 1)] .market / ok 793ms
\t:1000000 .market . (`upd;`order; 1) / ok 793ms
\t:1000000 msg[.market;(`upd;`order;1)] / ok 2.537x (+600ms; 400ms)
\t:1000000 msg[.marketh;(`upd;`order;1)] / ok 1.21x (+450ms; 2200ms)

t:([]a:1 2; b:3 4)
\d .market
`t insert (5;6) / 'type - can't insert into global without clumsy get set. 

/ due to the above, use global namespace only, no directories.
/ write source code without notion of namespacing. This is for multi-process vs single-process-multi-namespace equivalence. 
/ On initialisation of single process for backtesting, loading the files will create module hierarchy in the global namespace. One file per module
/ On initialisation of multiple processes for live trading, just source the files, but name handles as modules.

\d .market
a:1
b:`foo

nsname: module: `market
nsname set (enlist `)!enlist (::)

{.[x;();,; get ` sv `,x]} nsname

market2.a:1
market2.b:`foo

market ~ market2 / 1b

/ source code like this: module.fun.eventtype.data: blah
/ backtester loads as is. 
/ loader for live trading exports market namespace to process handing broker interface
/ and dt interface to feedhandler process and/or tickerplant

market.upd.order:{x+1}
oms.upd.order:{y+1}
dt.trade: 1

\t:1000000 a:oms.upd / 189ms
\t:1000000 a:oms 	 / 111ms; faster