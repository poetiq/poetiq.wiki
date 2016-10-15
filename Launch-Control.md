To control Poetiq processes run `source bin/control.sh`.

### startp
To start a process run `startp`:
````
$ startp
Usage:
	startp <proctype> <procname> [-w <size>] [--log <loglevel>] [--debug]  [--args <customargs>]
`````
The startup parameters for all processes are defined in `config/start.csv`.
The `--debug` and `--args` flags are useful for debugging. Use the `--debug` flag to run the process in the foreground. The  flag `--args` can be used to append custom parameters to the start command, such as
````
$ startp discovery discovery1 -debug -new_console:nc:t:'discovery'
````

### stopp
To stop a process run `stopp`:
````
$ stopp
Usage:
	stopp <proctype> <procname>
`````

### stopallp
Stop all running Poetiq processes with `stopallp`. For example:
`````
$ stopallp
2016.10.14T23:16:25.3N |INFO| -bash[26424] | - Stopping <discovery discovery1>
2016.10.14T23:16:25.3N |INFO| -bash[26424] | - Stopping <gateway gateway1>
2016.10.14T23:16:25.3N |INFO| -bash[26424] | - Stopping <hdb equitysim>
2016.10.14T23:16:25.3N |INFO| -bash[26424] | - Stopping <housekeeping housekeeping1>
`````

### queryp
To see if a process is running run `queryp`:
````
$ queryp
Usage:
	queryp <proctype> <procname>
`````
For example:
````
$ queryp discovery discovery1
2016.10.12T21:26:23.3N |INFO| -bash[23648] | - <discovery,discovery1> is running with PID = 23761
````

### restartp
To restart a process run `restartp`:
`````
$ restartp
Usage:
	restartp <proctype> <procname> [-w <size>] [--log <loglevel>] [--debug]
`````

### tailp
To check the log of a process run `tailp`:
`````
$ tailp
Usage:
	tailp <proctype> <procname> -t <out|err|usage> [-n <lines>] [-F]
`````
`proctype`, `procname` and type `-t` are mandatory parameters. Other options include number of lines to display and streaming of file `-F`.

### listp
To list all running Poetiq processes run `listp`. For example:
`````
$ listp
PID    PROCTYPE      PROCNAME
31490  discovery     discovery1
30696  gateway       gateway1
30680  hdb           equitysim
31574  housekeeping  housekeeping1
`````