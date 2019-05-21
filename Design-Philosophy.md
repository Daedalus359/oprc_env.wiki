## The purpose of this page
is to provide information about the design of the oprc_env sim that is not directly relevant to the development of search strategies, but which answers some 'why' questions that I have encountered.

### Discrete Environment
This environment evolves in discrete time steps. This has the benefit of allowing all numeric types in the simulation to be integral. All actions in the environment take some integer number of time steps to complete. These numbers have been selected to allow for representation of states in which one action completes while another is in progress.

