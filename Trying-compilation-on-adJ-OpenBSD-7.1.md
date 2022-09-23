# Environment

* Processor: amd64
* OS: adJ/OpenBSD 7.1
* Shell: zsh

# Building

Following https://github.com/oracle/truffleruby/blob/master/doc/contributor/workflow.md I notice that bash  is required:

        doas pkg_add bash

Improving `bin/jt` is required to use bash. See https://github.com/oracle/truffleruby/pull/2737


Running `bin/jt build` without setting JAVA_HOME tries to download and compile jdk-11, but it produces:
```
$ unset JAVA_HOME; \
  /home/vtamara/comp/truffle/mx/mx \
  -y \
  fetch-jdk \
  --configuration \
  /home/vtamara/comp/truffle/truffleruby/common.json \
  --java-distribution \
  labsjdk-ce-11 \
  --to \
  /home/vtamara/.mx/jdks \
  --alias \
  /home/vtamara/.mx/jdks/labsjdk-ce-11-jvmci-22.3-b04
No such file or directory - /home/vtamara/comp/truffle/mx/mx
FAILED (pid 82558 exit 1): unset JAVA_HOME; \
  /home/vtamara/comp/truffle/mx/mx \
  -y \
  fetch-jdk \
  --configuration \
  /home/vtamara/comp/truffle/truffleruby/common.json \
  --java-distribution \
  labsjdk-ce-11 \
  --to \
  /home/vtamara/.mx/jdks \
  --alias \
  /home/vtamara/.mx/jdks/labsjdk-ce-11-jvmci-22.3-b04
```

Installing the jdk-11 and setting JAVA_HOME produces:

```
 % export JAVA_HOME=/usr/local/jdk-11/
truffleruby jtportable % bin/jt build
Kernel version changed since last build: "" -> "7"
Error during command: build
/home/vtamara/comp/truffle/truffleruby/tool/jt.rb:596:in `find_java_home': $JAVA_HOME does not seem to point to a JVMCI-enabled JDK (`/usr/local/jdk-11/bin/java -version` does not contain 'jvmci') (RuntimeError)
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:607:in `mx'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:877:in `mx'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:2357:in `sforceimports?'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:2430:in `build_graalvm'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:905:in `build'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:3119:in `main'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:3128:in `<main>'
```


Running `/usr/local/jdk-11/bin/java -version` produces
```
openjdk version "11.0.14" 2022-01-18
OpenJDK Runtime Environment (build 11.0.14+9-1)
OpenJDK 64-Bit Server VM (build 11.0.14+9-1, mixed mode)
```


g commit -m "bin/jt more portable" -a
g Error during command: lint fast HEAD
/home/vtamara/comp/truffle/truffleruby/tool/jt.rb:2287:in `install_eclipse': Installing Eclipse is only available on Linux and macOS currently (RuntimeError)
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:2952:in `lint'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:3119:in `main'
        from /home/vtamara/comp/truffle/truffleruby/tool/jt.rb:3128:in `<main>'
