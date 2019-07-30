This page will walk through the complete exploration of a very small (3x3) environment by two different types of agent.

This environment consists of a 3x3 grid of patches. The patch at the center must be observed in high detail (i.e. from a low altitude), while the surrounding eight patches require low detail, and so these can be fully observed from any altitude.

The configuration file that contains this environment is "/test/environments/4.env". It looks like this:

```
LLL
LHL
LLL
```