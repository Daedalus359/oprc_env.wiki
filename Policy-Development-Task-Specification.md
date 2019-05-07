### Introduction

oprc_env provides a reinforcement learning environment for the task of multi agent coverage by a swarm of UAVs. It does not include an agent to perform the reinforcement learning on this task (Note, however, that the [oprc](https://github.com/Daedalus359/oprc) repository aims to supply such an agent).

The purpose of this document is to provide a specification of the interface exposed by the oprc_env modules, and the interface required of a reinforcement learning agent which is compatible with this environment. At this point, all code for the project is in Haskell, and all interfaces are defined in terms of Haskell modules. In the future, there are plans to support other popular frameworks for reinforcement learning. In particular, this environment may eventually be compatible with the popular OpenAI Gym.

### The Policy Typeclass
The most important piece of the environment-agent interface is the [**policy**](https://github.com/Daedalus359/oprc_env/blob/ddfc5125ee879d9430ccd1acdaa4566570055ad9/src/Policy.hs#L10-L11) typeclass:

```
class Policy p where
  nextMove :: p -> WorldView -> NextActions
```

See: [WorldView](https://github.com/Daedalus359/oprc_env/blob/ddfc5125ee879d9430ccd1acdaa4566570055ad9/src/EnvView.hs#L22-L28), [NextActions](https://github.com/Daedalus359/oprc_env/blob/ddfc5125ee879d9430ccd1acdaa4566570055ad9/src/WorldState.hs#L23)

_Note that the term 'policy' may refer either to an instance of the above typeclass or to the general reinforcement learning notion of a policy._

At minimum, an agent must have an instance of policy to interact with oprc_env. To understand what a reasonable instance of **policy** looks like, it will help to describe the task - and the data structures used to represent it's many parts - in more detail.

### Task Specification

