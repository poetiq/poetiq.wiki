# Welcome to the Poetiq wiki!

## Getting Started

Here's how to get the poetiq backtesting framework up and running so that you can begin contributing.

The project is built around the pub-sub messaging pattern so the first thing we need to do is get all of our processes up and running.  There are a few shell scripts that are going to help you do this which you can find in the /bin folder.

For running individual processes, you can use control.sh written by Morten but for getting a backtest running for the first time it is recommended to use the longer commands written in start_poetiq.sh and btunit.sh.  This is because they have all of the correct command line parameters included in them to make the basic strategies work correctly and in the foreground at this early stage of development!

If you are on windows and using the ConEmu terminal then you can just run the scripts as they are or if you are on mac/linux then you will need to run each one in a separate terminal window.  This can be automated fairly easily using tmux and tmuxinator.

Make sure to run the commands from start_poetiq.sh first as they fire up the core processes that all the other processes depend on, so they must be running first.

## Process Overview

From start_poetiq.sh we have the following processes:

### Discovery - _discovery.q_

This is a central process that is in charge of allowing other processes to discover each other.  All processes are only directly aware of this process which maintains a table of all running processes and the information required to get in touch with them.

### Housekeeping - _housekeeping.q_

This is a torq.q framework process that is responsible for compressing old log files etc in production.  It is not actually involved at all in the backtest.

### Backtest Control - _btctrl.q_

This maintains the time and the play/pause state during the backtest process.  It is the process that is aware of time in the backtest and if other processes need to know the 'current' time then they look to this like you would a clock in an office.  It also maintains the switch which determines whether events are currently being fed through into the CEP system or not.

### Tickerplant - _backtesttick.q_

This is the main workhorse of the CEP system.  All events are fed through here and this process is therefore in charge of publishing new events to interested subscribers.

From btunit.sh we have the following processes:

### HDB - _hdbstandard.q_

This is the database process which contains historical data, trade tables, quote tables etc for calculating signals and simulating portfolio fills.

### Gateway - _gateway.q_

This is the gateway process to connect to the HDB.  As the number of data sources grows, its relevance will increase.

### Optimiser - _opt.q_

The process subscribes signal (`signal) events from the tickerplant in order to calculate optimal portfolio weights after each signal.  It maintains the current state of alpha for each symbol and will also maintain the current state risk characteristics.  Its input is essentially a vector of alphas and its output is a vector of weights.

### Order Management System (OMS) - _o.q_

This process subscribes to target weight (\`targetw) events and target size (\`targetsz) events and generates order (`order) events.  Its input is a vector of weights or sizes and its output is a vector of orders by symbol.  To do this, it compares the newly received target weights, compares it with the current portfolio weights and then computes the difference.  It then looks up the current price for each symbol and total portfolio equity to determine the appropriate order size.  This will also incorporate the impact of a transaction cost model in the future.

To do this it maintains connections to both the portfolio and fill simulator processes.  These connections are not via pub-sub but direct tcp/ip.

### Fill Simulator (Fillsim) - _f.q_

This process subscribes to order events and generates fill (`fill) events.  Order events are received as a table but that table is then processed row by row to fill individual orders.

### Portfolio - _f.q_

This process subscribes to fill events and does not generate any events of its own.  In that sense (at least for now anyway), it is the end point of the CEP chain.  It uses fill events to update and maintain the current state of the portfolio and from this can calculate an equity curve, current position weights...etc.

### Feed - _backtestfeed.q_

The final piece of the puzzle - this process is responsible for taking a preprocessed table of signals and feeding the information in row by row to the CEP engine.  The analyst can create a table of signals based on any strategy she likes, though the current 'strategy' simply produces a signal every time the price change changes direction.

When a signal is processed from a row of the signal table then the update function (`upd) in the tickerplant is called while passing in a signal event and this sets the whole engine in motion.

## Running a Backtest

Once you have run all of the relevant commands in separate terminal panes you should confirm that everything is working by going to the pane where you are running the discovery process and typing the command `.servers.SERVERS`.

If all is well, you should see a table with all of the above processes registered and running like this:

[[images/poetiq_serversSERVERS.png]]

Then head over to the window where you are running the backtest feed process and type the command `run[]` to execute the run function and run the current strategy.  You will get a message saying 'feeding events' and then, assuming all is well, 'events fed', indicating that the test is finished.  It looks like this:

[[images/poetiq_run.png]]

Finally, head over to the portfolio process and inspect the final state of the portfolio, weights and equity curve by using the variables positions, w and ec:

[[images/poetiq_positions.png]]

At present, as we have not made the swapping out of strategies fully modular, in order to use a different strategy you will have to change the code slightly in opt.q and r.q.  All you have to do is comment/uncomment the relevant lines like so:

Single unit strategy:

[[images/poetiq_singleunit.png]]

Equal weight strategy:
[[images/poetiq_equalweight.png]]
