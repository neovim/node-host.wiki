### Sandboxing

Except for the contents of the `global` object (like `Array`, `Function`, etc.), each plugin receives its own context in which to assign variables.
The `require` function presents a bit of a challenge which must be worked around, though.
Namely, a required module is [loaded in the same context](https://github.com/nodejs/node/blob/04b1a2f7564d70dfdab838d2830e04af34b97fe6/lib/module.js#L374) as the caller of `require`.
Additionally, since the `require` method of the main module is [passed into the wrapper](https://github.com/nodejs/node/blob/04b1a2f7564d70dfdab838d2830e04af34b97fe6/lib/module.js#L397), code required from sandboxed code will be run in the top-level context!
The way around that is to [patch require](https://github.com/neovim/node-host/blob/master/lib/plugin.js#L128) so that it loads the new module in an existing sandbox.

As an extra measure of safety, some "dangerous" methods attached to the `process` object are [disabled](https://github.com/neovim/node-host/blob/master/lib/plugin.js#L138).
Dangerous, here, is defined as changing the operation of other plugins running under the same host.
While a solution would be to run each plugin in its own process, this introduces the overhead of IPC, so it would be preferable to find a solution/workaround in the plugin code, itself.
