# LLE documentation

## Main classes
- `World` is the simplest representation of the state of the environment. It is not tailored for any specific purpose and can be adapted to your needs.
- `Action` is an enumeration that encloses the possible actions of the `World`.
- `LLE` is a wrapper around `World` for cooperative multi-agent reinforcement learning. It conforms to the `rlenv` library.
- `ObservationType` is meant to be used alongside the `LLE` class. It allows the user to choose which kind of observation to retrieve at each time step.

## Creating maps
Maps are encoded by simple text files, where
- `.` is a floor tile.
- `@` is a wall.
- `S<n>` is the start tile of agent `n`. For instance `S0` would be the start tile of agent 0.
- `X` is an exit tile.
- `G` is a gem.
- `V` is a void tile that kills any agent that would enter.
- `L<n><d>` is a laser source of colour `n` that beams towards the `d`. For instance, `L3W` is a laser of the colour of agent 3 and is beaming towards the west.