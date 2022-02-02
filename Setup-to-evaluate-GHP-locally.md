The evaluation of the `GHP` technology requires a ground heat exchanger (GHX) model which is governed by a more restrictive [license](https://github.com/NREL/GHX-Model-REopt/blob/main/LICENSE.md) than the BSD-3 license which governs `REopt_API` usage and development. The separation of license terms between `REopt_API` and the GHX model is accomplished by a git version control feature called `git submodule`.

After you clone the `REopt_API` repository, you need to run these two commands in a terminal inside of the `REopt_API` directory in order to evaluate the `GHP` technology:

1. git submodule init
2. git submodule update

These two steps effectively clone the [GHX model repository](https://github.com/NREL/GHX-Model-REopt) into the expected location in the `REopt_API` to enable it to evaluate `GHP` while preserving the governance of the [separate license terms](https://github.com/NREL/GHX-Model-REopt/blob/main/LICENSE.md) of using the GHX model.