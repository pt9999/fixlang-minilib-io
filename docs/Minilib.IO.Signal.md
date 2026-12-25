# Minilib.IO.Signal

Defined in minilib-io@0.11.1

Unix signal handling

## Values

### namespace Minilib.IO.Signal

#### kill_process

Type: `[m : Minilib.Monad.IO::MonadIOFail] Std::I64 -> Std::String -> m ()`

`kill_process(pid, signal_name)` sends a signal to the process specified by `pid`.
`signal_name` should be one of `signal_names`.

For details, see see Linux manual page for [kill(2)](https://man7.org/linux/man-pages/man2/kill.2.html).

##### Parameters

- `pid`: a process ID
- `signal_name`: a signal name. (should be one of `signal_names`)

##### Example

```fix
let pid = 12345;
kill_process(pid, "SIG_TERM").try(undefined)
```

#### set_signal_handler

Type: `[m : Minilib.Monad.IO::MonadIOFail] Std::String -> Std::String -> m ()`

Sets the handler for the signal.

##### Parameters

- `signal_name`: a signal name. (should be one of `signal_names`)
- `sighandle_name`: a sighandle name. (should be one of `sighandler_names`)

##### Example

```fix
set_signal_handler("SIGUSR1", "SIG_IGN").try(undefined)
```

#### sighandler_names

Type: `Std::Array Std::String`

An array of supported signal handler names.

#### signal_names

Type: `Std::Array Std::String`

An array of supported signal names.

## Types and aliases

## Traits and aliases

## Trait implementations