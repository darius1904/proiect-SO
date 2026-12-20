# Treasure Hunt Manager

A C project for exploring POSIX file handling and interprocess communication. Each hunt stores treasure records on disk. A separate interactive shell starts a monitor process and delegates score calculation to a helper program.

## Build on Linux

Use GCC and GNU Make from the repository root. Rebuild the binaries locally because the repository includes compiled artifacts.

```sh
make -B CFLAGS='-Wall -include sys/wait.h'
```

The extra header declares `waitpid` for [shell.c](src/hub/shell.c). Without it, recent GCC versions can stop the build.

## Create a hunt

Run this example once in a fresh checkout. The first input selects quick entry. The second supplies the ID, username, latitude, longitude, single-word clue, and value.

```sh
printf '1\nt1 Alex 45.75 21.23 bridge 10\n' | ./treasure_hunter --add demo
./treasure_hunter --list demo
./treasure_hunter --view demo t1
```

Both queries should show Alex's treasure worth 10 points. Records and logs live under `treasure_hunts/demo/`. To enter a record interactively, run `./treasure_hunter --add demo` and choose `0`. Prompts are in Romanian.

## Explore the process model

Launch `./treasure_hub` from the repository root so it can locate `./treasure_monitor` and `./calculator`. Enter `help`, then `start_monitor` and `list_hunts`. Use `stop_monitor` and wait for shutdown before entering `exit`.

Follow a command from the [shell](src/hub/shell.c) to the [monitor](src/hub/monitor.c), or inspect the [score calculator](src/calculator/calculator.c). The [Makefile](Makefile) builds the sources under [src](src/).
