To control Poetiq processes load run `source bin/control.sh`.

### startp
To start a process run `startp`:
````
$ startp
Usage:
	startp <proctype> <procname> [-w <size>] [--log <loglevel>] [--debug]
`````
Use the `--debug` flag to run the process in the foreground. This is useful for debugging. The startup parameters for all processes are defined in `config/start.csv`.

### stopp
To stop a process run `stopp`:
````
$ stopp
Usage:
	stopp <proctype> <procname>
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
30680  hdb           equitysim
30696  gateway       gateway1
31490  discovery     discovery1
31574  housekeeping  housekeeping1
`````