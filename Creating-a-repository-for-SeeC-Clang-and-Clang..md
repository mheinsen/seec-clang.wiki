In the llvm/tools directory, clone the upstream Clang repository like so:

`git clone http://llvm.org/git/clang.git`

Change directory into this repository. Next we'll add the seec-clang project as a remote:

`git remote add seec-clang https://github.com/mheinsen/seec-clang.git`

Fetch the branches from seec-clang:

`git fetch seec-clang`

Finally, we'll create a new local branch that tracks the remote seec-clang branch (in the seec-clang project). We're calling the local branch seec-clang as well:

`git checkout -b seec-clang seec-clang/seec-clang`

Now we can use the seec-clang branch for SeeC-Clang, and the master branch for upstream Clang.