## Example Environment

This page will walk through the complete exploration of a very small (3x3) environment by two different types of agent.

This environment consists of a 3x3 grid of patches. The patch at the center must be observed in high detail (i.e. from a low altitude), while the surrounding eight patches require low detail, and so these can be fully observed from any altitude.

The configuration file that contains this environment is "/test/environments/4.env". It looks like this:

```
LLL
LHL
LLL
```

When this file is loaded, it creates an environment with x and y values each ranging from 0-2, and a patch at every location. The symmetrical nature of this environment makes the obvious interpretation of which indices correspond to which patches correct, although the y index of a patch is determined by the line number on which it is printed. As a result, the contents of a general *.env file can be thought of as "upside down".

When this environment is loaded, a couple of associated data structures are generated to make a complete world state.

The first of these data structures is an EnvironmentInfo, which represents what the agent knows about the environment. The agent is initially provided with enough information to determine the shape of the environment, but nothing about its contents.

The second data structure is an EnsembleStatus, which represents the current activity of the drone swarm. In this case, the "swarm" is a single drone, located at position (1,1), assigned to Hover for one time step.

## First Policy Performance

Here is a textual representation of the world at its initial state, in which no actions have been taken:

```
WorldState:
  Environment:
    (Position: (0, 0),Patch: Scrutiny Needed: Far)
    (Position: (0, 1),Patch: Scrutiny Needed: Far)
    (Position: (0, 2),Patch: Scrutiny Needed: Far)
    (Position: (1, 0),Patch: Scrutiny Needed: Far)
    (Position: (1, 1),Patch: Scrutiny Needed: Close)
    (Position: (1, 2),Patch: Scrutiny Needed: Far)
    (Position: (2, 0),Patch: Scrutiny Needed: Far)
    (Position: (2, 1),Patch: Scrutiny Needed: Far)
    (Position: (2, 2),Patch: Scrutiny Needed: Far)
  EnvInfo
    (Position: (0, 0),Unseen)
    (Position: (0, 1),Unseen)
    (Position: (0, 2),Unseen)
    (Position: (1, 0),Unseen)
    (Position: (1, 1),Unseen)
    (Position: (1, 2),Unseen)
    (Position: (2, 0),Unseen)
    (Position: (2, 1),Unseen)
    (Position: (2, 2),Unseen)
  Ensemble Status:
    Drone #1
      Low over Position: (0, 0), assigned to Hover
The following drones are Unassigned and will respond to a NextActions instruction
[]
```