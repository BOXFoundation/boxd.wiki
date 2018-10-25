<!---
 Copyright (c) 2018 ContentBox Authors.
 Use of this source code is governed by a MIT-style
 license that can be found in the LICENSE file.
-->

Prerequirements
===

- Golang 1.11 or above

    [gvm](https://github.com/moovweb/gvm) is prefered to install golang.

- IDE: [vscode](https://code.visualstudio.com/)

    *Skip the section if you are using goland/vim/emacs.*

    Next plugins are prefered for vscode:

    + [Go](https://marketplace.visualstudio.com/items?itemName=ms-vscode.Go)
    + [Go Outliner](https://marketplace.visualstudio.com/items?itemName=766b.go-outliner)
    + [licenser](https://marketplace.visualstudio.com/items?itemName=ymotongpoo.licenser)

        Add below config to your vscode project settings, which is to insert license header to source code.

            {
                "licenser.license": "Custom",
                "licenser.customHeader": "Copyright (c) 2018 ContentBox Authors.\nUse of this source code is governed by a MIT-style\nlicense that can be found in the LICENSE file.",
                "licenser.disableAutoHeaderInsertion": false,
            }

Lint
===

Make sure your code should pass code lint via `make lint` before submit pull request.

Test
===

`make test`