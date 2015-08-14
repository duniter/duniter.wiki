If you would like to dive into the code, I would suggest you look at unit/integration tests.

First, two examples of a complete launching of ucoin instances, operations on them, and assertions about expected results:

* https://github.com/ucoin-io/ucoin/blob/master/test/integration/branches.js
* https://github.com/ucoin-io/ucoin/blob/master/test/integration/branches2.js

Also, you can explore the [Protocol rules](https://github.com/ucoin-io/ucoin/blob/master/test/integration/branches.js) through [test/fast/block/](https://github.com/ucoin-io/ucoin/tree/master/test/fast/block) folder, which contains 3 files testing respectively: format, local and global rules of incoming data.

Finally, you can study [bin/ucoind](https://github.com/ucoin-io/ucoin/blob/master/bin/ucoind) which is the entry point to launch ucoin software.

Please always keep a critical mind while looking at ucoin code since it is still under development phase.

Feel free to make any suggestion about code/tools improvements. I know we still have many things that can be enhanced!