## Getting started

> N.B., for the below example to actually run, your project will also need a data connector, which allows a literal representation (e.g., a filename, URI, UUID, etc.) of a program or module to be resolved to a Clojure map for Flax to use internally. You can also write programs and modules "inline" (i.e., directly as YAML or JSON maps), but that doesn't aid the goal of modularity. The easiest thing to do is install the [flax-file-connector](https://github.com/tjb1982/flax-file-connector), which just takes filenames from the host system, slurps them and parses them as YAML.

### Hello, World

A Hello World in Flax would look something like this:

```clojure
(ns my-project.core
  (:require [flax.core :as flax]))
  
(defn -main
  [& argv]
  (let [articulation {:data-connector "flax-file-connector.core"
                      :program "~/path/to/my/program.yaml"
                      :env {:FOO "World"}}]
    (System/exit (flax/run articulation))))
```

```yaml
# ~/path/to/my/program.yaml <-- a "patch program"

main:
- module: ~/path/to/my/modules/greet.yaml
  in: { NAME: ~@FOO }
```

```yaml
# ~/path/to/my/modules/greet.yaml <-- a "module"

requires:
- key: NAME
- key: FILENAME
  default: ~/greetings.txt
checkpoints:
- - invocation: echo "Hello, ~{NAME}\n" >> ~{FILENAME}
```

Above there are three different components: an _articulation_, a _patch program_, and a _module_. These are terms borrowed from modular synthesis [patches](https://en.wikipedia.org/wiki/Synthesizer#Patch) from the domain of audio signal processing, a high-level analogy for the [Inversion of Control](http://martinfowler.com/bliki/InversionOfControl.html) pattern that Flax employs. Inversion of Control is also known as the Hollywood principle (i.e., "don't call us; we'll call you"), and is useful in encouraging modularity and decoupling.

> In modular synthesis, the analogous components might be a MIDI keyboard (i.e., a controller device capable of making an _articulation_ comprised of various parameters) and a set of _modular_ generators and/or filters, which are _patched_ together to form a _program_. When a player presses a key on the controller (which is often arranged like a piano keyboard), the precise "note", duration, velocity, etc. are encoded and passed to a program (AKA "preset") comprised of one or more modules that generate a signal and/or filter the signal in various ways before outputting that signal to loudspeakers. A program in this sense does not represent music per se, but the ability to synthesize a particular sonic arc that the player can articulate over time to create music. From this perspective, programs are less analogous to the domain of composers, and more to the domain of luthiers.

In the above, an _articulation_ indicated that:

- filenames should be resolved into _programs_ and _modules_ `[:connector "flax-file-connector"]`
- a particular file should be used as the source code for our _patch program_ `[:program "~/path/to/my/program.yaml"]`
- the environment should be initialized to contain a single variable "FOO" `[:env {:FOO "World"}]`

The _patch program_ in this case is comprised of a single property, `main` that consists of a list of branches that will be kicked off in parallel. The single branch we've provided _patches_ the current state into a _module_ at the filename indicated.

The _module_ itself just appends "Hello, " and the given `NAME` to a given `FILENAME` or its default **on the local system**. In this case, the default path is used.

### Node Manager

The previous example modified a file on the host machine, but Flax is also capable of interacting with other nodes in the network. To do this, Flax needs a connector, which is a Clojure record or type that implements the NodeConnector protocol (a four method interface: create, start, invoke, destroy). Nodes that are managed by the node manager need not be _completely_ managed by the node manager, meaning that their entire lifecycle is dependent upon the implementation of the given connector. In the following examples, I'll use the [flax-lxc-connector](https://github.com/tjb1982/flax-lxc-connector) to keep things simple.

```yaml
requires:
- key: NAME
- key: FILENAME
  default: ~/greetings.txt
checkpoints:
- - nodes:
    - name: foo
      connector: flax-lxc-connector.core
      config:
        template: ubuntu
      user: ubuntu
    invocation: echo "Hello, ~{NAME}\n" >> ~{FILENAME}
```

Here, the addition of a node descriptor causes Flax to look for a node in its node manager. If it doesn't find one, it asks the given node connector to create it. A `user` name is also provided to give context to the `~`. All invocations on nodes other than the local host are run as a Java Process executed as `sudo su $user -`. The invocation is evaluated based on the current environment and then streamed into the Process's stdin.

In the above case, evaluation means string interpolation using mustache templates with `~{` and `}` as beginning and ending tags. So let's say we added a `EXCITEMENT_LEVEL` requirement:

```yaml
requires:
- key: NAME
- key: FILENAME
  default: ~/greetings.txt
- key: EXCITEMENT
  default:
    ~(range: [ 0, 1 ]
checkpoints:
- - nodes:
    - name: foo
      connector: flax-lxc-connector.core
      config:
        template: ubuntu
      user: ubuntu
    invocation: |
      echo "Hello, ~{NAME}~{#EXCITEMENT}!~{/EXCITEMENT}\n" >> ~{FILENAME}
```

Here, `EXCITEMENT` is a range from 0 to 1, meaning that only one "!" will be appended. The `~(` syntax is evaluated as Clojure code. In fact, it proxies directly to Clojure as (essentially):

```clojure
(apply (resolve fun) (evaluate argv env))
```

All Clojure functions are supported this way. There is also support for the `if`, `for`, and `fn` special forms and `#`, where you might find yourself wanting to do something like this:

```yaml
requires:
- key: NAME
- key: FILENAME
  default: ~/greetings.txt
- key: EXCITEMENT
  default:
    ~(range: [ 0, 1 ]
checkpoints:
- - nodes:
    - name: foo
      connector: flax-lxc-connector.core
      config:
        template: ubuntu
      user: ubuntu
    invocation:
      ~(if:
      - ~(>:
        - ~(count: ~@EXCITEMENT
        - ~(len: [ ~@NAME ]
      - echo "Hello, ~{NAME}~{#EXCITEMENT}!~{/EXCITEMENT}\n" >> ~{FILENAME}
```




<!-- Here go other examples
1. Append a greeting to a file on a different node (other than localhost).
2. Append a greeting to a file on N nodes concurrently.
3. Create three nodes, install some software, start the service and see that it's running.
-->

## What is it?
This documentation is a work in progress. If you didn't find the above description very satisfying, you might find a more satisfying exposition [here](https://youtu.be/ZG_k5CSYKhg?t=158) for now.