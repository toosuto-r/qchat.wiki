* Every bot should be contained in a single `.q` file
* Worker process will load all bots `.q` files (from a specific directory)
* bot should be contained within own namespace (e.g. BTCBOT wouldn't change anything outside of `.btc`)
* bot should use a callback provided by the worker in order to register itself with main process
  * This callback should be passed several elements:
    - worker name (e.g. "BTCBOT")
    - entry point command (.e.g "bc" -> users access functionality via `\bc`)
    - help string (usage instructions etc., accessible via e.g. `\hp bc`) -> format TBD
    - worker label (e.g. "bitcoin" -> to be shown in list of available functions, `\`) -> potential for combining with worker name and/or help string?
    - main process function (i.e. function that does minimal parsing on input string if necessary and then calls function(s) on worker proc asynchronously) - function should be mostly a "wrapper" around real functionality existing on worker

In this way, each bot can be a standalone file that can be added or removed easily, without having to add functions and configuration elements in numerous places throughout the code base.