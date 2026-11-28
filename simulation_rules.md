# WildSim — Simulation Rules v1.0

## 1. World Configuration

| Property | Rule |
|---|---|
| World dimensions | Fixed 2D space |
| Boundaries | Organisms cannot leave the world |
| Time | Discrete simulation ticks |
| Environment | Initially uniform |
| Food | Renewable resource |
| Organisms | Autonomous entities |

## 2. Organisms

Each organism has six attributes:

| Attribute | Description | Initial Value |
|---|---|---|
| Position | Location inside the world boundaries | Random valid position |
| Energy | Available energy for survival | 100 |
| Age | Number of ticks since birth | 0 |
| Speed | Movement speed | Identical for all organisms |
| Metabolism | Energy consumed over time | 1 per tick |
| Reproduction Threshold | Minimum energy required to reproduce | 150 |

### Survival Rules

1. Organisms lose energy over time through metabolism.
2. Organisms lose additional energy when moving.
3. Organisms die when their energy reaches zero.
4. Organisms die when they exceed their maximum lifespan of 1,000 ticks.
5. Organisms cannot move outside the world boundaries.

### Movement Rules

1. Organisms initially move randomly.
2. Movement speed is identical across the initial population.
3. Every movement action consumes energy.
4. Movement is restricted by the world boundaries.

### Reproduction Rules

1. An organism can reproduce only when its energy reaches at least 150.
2. Reproduction costs 75 energy.
3. Offspring inherit their parent's traits.
4. Inherited traits have a chance of undergoing random mutations.
5. Initially, mutations affect metabolism and reproduction threshold, not movement speed.
6. Offspring begin with age 0 and inherit their parent's other characteristics, subject to mutation rules.

## 3. Food

Each food resource has three attributes:

| Attribute | Description |
|---|---|
| Location | Position inside the world |
| Energy Value | 30 energy units |
| Respawn | Reappears at a random valid location after consumption |

### Food Rules

1. Food remains stationary.
2. Organisms can consume food when they are sufficiently close to it.
3. Consuming food increases the organism's energy by 30.
4. Once consumed, food disappears.
5. Consumed food respawns at a random location.

## 4. Initial Simulation Parameters

| Parameter | Value |
|---|---:|
| Initial Organism Energy | 100 |
| Initial Organism Age | 0 |
| Maximum Lifespan | 1,000 ticks |
| Metabolism | 1 energy/tick |
| Reproduction Threshold | 150 energy |
| Reproduction Cost | 75 energy |
| Food Energy | 30 |
| Initial Movement | Random |
| Initial Speed | Constant |
| Mutation | Enabled |

These values are initial experimental parameters and may be adjusted as the simulation develops.

## 5. Future Observations

The simulation should eventually allow us to investigate:

- Population growth and extinction.
- Average organism lifespan.
- Energy distribution across the population.
- Changes in metabolic rates across generations.
- Changes in reproduction thresholds.
- Effects of food availability.
- Effects of mutation rates.
- Population stability and resource competition.

## 6. Scope of Version 1.0

The initial version deliberately excludes:

- Predators and prey.
- Environmental temperature.
- Terrain variations.
- Intelligent movement.
- Neural networks.
- Complex genetic systems.
- Ecosystem interactions beyond food consumption.

These features may be introduced in future versions.