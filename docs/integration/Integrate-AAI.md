# Animal-AI RL Libraries

#### Table of Contents
- [Animal-AI w/ Stable Baselines3](#animal-ai-w-stable-baselines3)
- [Animal-AI w/ DreamerV3](#animal-ai-w-dreamerv3)

## Animal-AI w/ Stable Baselines3

Many existing tools for reinforcement learning (such as StableBaselines3) use specific frameworks to wrap the environment and handle the interactions between the environment and the agent. To help with this we provide a Unity to Gymnasium wrapper `AnimalAIGymnasiumWrapper` which converts the regular animal ai environment into a Gymnasium environment that these tools accept.


```python
# Import the necessary environment wrappers.
import animalai
import animalai.envs.environment
from animalai.wrappers.animalai_gymnasium import AnimalAIGymnasiumWrapper
import stable_baselines3

env = animalai.envs.environment.AnimalAIEnvironment(...)

# Wrap with the gymnasium wrapper
env_wrapped = AnimalAIGymnasiumWrapper(
    env,
    uint8_visual=True,
    flatten_branched=True,  # Necessary if the agent doesn't support MultiDiscrete action space.
)

# Stable Baselines3 A2C model
model = stable_baselines3.A2C(
    "MlpPolicy",
    env_wrapped,  # type: ignore
    device="cpu",
    verbose=1,
)
model.learn(total_timesteps=10_000)
```

See [here](https://github.com/Kinds-of-Intelligence-CFI/animal-ai-stablebaselines3) for a complete example of using Animal-AI with old gym environments using Stable Baselines3.

## Multiple Envs

To scale up the training even further it is possible to create multiple environments in parallel and have agents interact with each of them, yielding significant speedups. For this purpose Gymnasium provides a specific environment class `gymnasium.vector.VectorEnv`, it is possible to create one yourself and fill it with environments however we provide a helper method `make_animalai_vec_env` which we recommend using as there are some edge cases, such as spawning multiple environments in windows needs to be done sequentially, which the helper method handles for you.

For more information see the gymnasium documentation on vectorised environments https://gymnasium.farama.org/api/vector/ .

```python
from animalai.wrappers import make_animalai_vec_env

num_envs = 4
venv = make_animalai_vec_env(
        num_envs,
        vectorization_mode="async",
        base_port=5005,
        worker_id_start=0,
        arenas_configurations="./arenas/benchmark_config.yaml",
    )
for _ in range(10000):
    venv.step(venv.action_space.sample())
venv.close()
```

As a rough guide, on an NVIDIA 3070 Ti laptop GPU, you can run about 8 environments with timescale 20 while training an RL model for a roughly 8x speed up. Different GPUs with different rendering enabled will get faster speedups.

## Multi-agent environments

If you wish to do multi-agent reinforcement learning then we provide wrappers to help with managing that as typical gymnasium environments are designed for single agent environments. To start with we recommend using `AnimalAIAgentStackEnv` as it supports both multi-agent and multi-environment training. To create the environments we suggest using the helper function `make_animalai_multi_agent_vec_env` the same way as using `make_animalai_vec_env` for creating multiple single agent environments. `AnimalAIAgentStackEnv` works the same as a regular animal ai environment except that each action and observation has two additional dimentions, the first selects the environment and the second selects the agent (in the order defined in the arena file). This means that the number of agents must remain constant across all arenas used and the agents must all have the same observation and action space. One limitation of the environment is that it only returns a single value for the reward signal which is the sum of all the rewards, if you require per agent per env rewards then they can be found in the info return value.

```python
from animalai.wrappers import make_animalai_multi_agent_vec_env

venv = make_animalai_multi_agent_vec_env(
    4,
    arenas_configurations="multiAgentArena.yml",
    env_kwargs={"useRayCasts": True},
)

obs, infos = venv.reset()

# One action per agent per instance: shape (4, number_of_agents, 2)
actions = venv.action_space.sample()
# actions.shape == (4, num_agents, action_space)
obs, rewards, terminations, truncations, infos = venv.step(actions)
# obs["rays"].shape == (4, num_agents, obs_space)
# rewards.shape == (4,)
# infos["agent_rewards"].shape == (4, num_agents)
# terminations.shape == (4,)

venv.close()
```
It is also worth noting that because of the extra agents this incurs a performance hit relative to single agent environments due to the limitations of transferring the data between the unity and python processes. However, the performance effect of increasing the batch size for training is often much larger than simply adding the extra agents.

## Animal-AI w/ DreamerV3

There is a template repository for using AnimalAI with DreamerV3 [here](https://github.com/Kinds-of-Intelligence-CFI/dreamerv3-animalai).
