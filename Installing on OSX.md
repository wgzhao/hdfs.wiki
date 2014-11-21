
1. Install Go, as described [here](https://golang.org/doc/install). Make sure that `$GOPATH/bin` is part of your `$PATH`.

2. In a new shell, run the following command:

```shell
$ go get github.com/colinmarc/hdfs
```

3. Add the following lines to your `~/.profile`, after wherever you set up your $GOPATH:

```shell
source $GOPATH/src/github.com/colinmarc/hdfs/cmd/hdfs/bash_completion
HADOOP_NAMENODE="namenode.address:8020"
```

4. In another new shell, test it out:

```shell
$ hdfs ls /
```