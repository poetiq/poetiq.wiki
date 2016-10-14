
WIP

````
├───bin
│   │   backtest.sh
│   │   control.sh
│   │   setenv.sh
│   │   util.sh
│   │
│   └───ci
|
├───docs
│
├───lib
│
├───sandbox
│
├───src
│   ├───alpha
│   │       cl-deltas.q
│   │       upd.q
│   │
│   ├───backtestfeed
│   │   │   btfeed.q
│   │   │
│   │   └───control
│   │           btctrl.q
│   │
│   ├───construction
│   │       proc.q
│   │       targetw.q
│   │       wfun.q
│   │
│   ├───hdb
│   │       hdbstandard.q
│   │
│   ├───market
│   │       fill100nexttrade.q
│   │       proc.q
│   │
│   ├───oms
│   │       marketorder.q
│   │       proc.q
│   │
│   ├───portfolio
│   │       ec.html
│   │       ec.js
│   │       ec.q
│   │       p.q
│   │       proc.q
│   │
│   ├───risk
│   ├───strategy
│   │   └───random1share
│   │       │   bt.csv
│   │       │   strategy.csv
│   │       │
│   │       └───mod
│   │           ├───alpha
│   │           │       cl-deltas.q
│   │           │
│   │           ├───construction
│   │           │       targetsz.q
│   │           │       unit.q
│   │           │
│   │           ├───exchange
│   │           │       fill100nexttrade.q
│   │           │
│   │           └───oms
│   │                   marketorder.q
│   │
│   ├───tickerplant
│   │   ├───btt
│   │   │       btt.q
│   │   │       marshal.q
│   │   │       proc.q
│   │   │
│   │   └───kdbtick
│   │           cx.q
│   │           equitysim.q
│   │           r.q
│   │           tick.q
│   │           u.q
│   │
│   └───torq
│       │   torq.q
│       │
│       └───config
└───tests
    │   test_init.q
    │   test_p.q
    │   test_test.q
    │
    └───fixtures