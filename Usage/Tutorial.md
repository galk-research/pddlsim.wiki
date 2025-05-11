Welcome! PDDLSIM is a library for simulating PDDL problems, and interacting with them via agents. In this short tutorial, we will cover the basics of using PDDLSIM.

> [!TIP]
> Looking for the API reference? Its [here](https://galk-research.github.io/pddlsim).

## Installation

To begin, we will install PDDLSIM using pip:

```bash
pip install pddlsim
```

Make sure you are using Python 3.12 or later, as this is required by PDDLSIM. To make sure installation was successful, you can run:

```bash
pip show pddlsim
```

And make sure an output like the following is shown:

```
Name: pddlsim
Version: 0.2.0
Location: *redacted*
Requires: cbor2, clingo, koda-validate, lark
Required-by:
```

## A first program: local simulation of a PDDL problem

With PDDLSIM installed, let's get going, with an example to demonstrate PDDLSIM's namesake: simulating the classic "Gripper" planning problem. Gripper is a simple problem involving a set of rooms, a set of balls which are in the rooms, and a robot that can use its grippers to hold the balls, and then move them from room to room. The goal of Gripper is to move the balls into specific, pre-specified rooms, satisfying a specific problem's goal condition.

The domain we are going to be using is below:

```pddl
(define (domain gripper)
  (:requirements :equality :typing)
  (:types room ball gripper)
  (:predicates (at-robby ?r - room)
               (at ?o - ball ?r - room)
               (free ?g - gripper)
               (carry ?o - ball ?g - gripper))
  (:action move
   :parameters (?from ?to - room)
   :precondition (and (at-robby ?from)
                      (not (= ?from ?to)))
   :effect (and (at-robby ?to)
                (not (at-robby ?from))))
  (:action pick
   :parameters (?obj - ball ?room - room ?gripper - gripper)
   :precondition (and (at ?obj ?room)
                      (at-robby ?room)
                      (free ?gripper))
   :effect (and (carry ?obj ?gripper)
                (not (at ?obj ?room))
                (not (free ?gripper))))
  (:action drop
   :parameters (?obj - ball ?room - room ?gripper - gripper)
   :precondition (and (carry ?obj ?gripper)
                      (at-robby ?room))
   :effect (and (at ?obj ?room)
                (free ?gripper)
                (not (carry ?obj ?gripper)))))
```

In particular, make note how we use some special PDDL features for terseness (`:typing`), and `:equality` for correctness (in `move`). With this domain, we will be running the following PDDL problem:

```pddl
(define (problem two-rooms)
    (:domain gripper)
    (:objects rooma roomb - room ball1 ball2 - ball left right - gripper)
    (:init (at-robby rooma)
           (free left)
           (free right)
           (at ball1 rooma)
           (at ball2 rooma))
    (:goal (at ball1 roomb)))
```

which is a simple instance consisting of a world with two rooms, `rooma` and `roomb`.

With a PDDL domain-problem pair chosen, we can now get to actually using PDDLSIM.

> [!NOTE]
> The code in the following sections may not be runnable by simply copy-and-pasting it into your editor, as it skips things like making an `asyncio` entry point. Full, runnable code, is placed at the end of each section. 

To start, we will need to convert the text-based PDDL problems into a data structure PDDLSIM understands, i.e., parse them. Assuming our domain lives in `./domain.pddl`, and our problem in `.problem.pddl`, we can write:

```python
from pddlsim.parser import parse_domain, parse_problem

with open("domain.pddl") as domain_file, open("problem.pddl") as problem_file:
    domain = parse_domain(domain_file.read())             # Returns a `Domain` object
    problem = parse_problem(problem_file.read(), domain)  # Returns a `Problem` object
```

Already, one interesting thing we can see, is that to parse a PDDL problem, PDDLSIM requires a parsed PDDL domain. This is for data validation concerns. PDDLSIM will make sure the PDDL data it gets is correct, e.g., that every predicate mentioned in the problem's goal condition exists, that features like equality predicates, meaning `(= ?x ?y)`, are used only when their corresponding requirement is active (`:equality` in this case), etc.

So why does PDDLSIM require a domain to parse a problem? Because certain validation checks, such that every predicate in the problem is well-formed, depend on knowing the structure of the domain used.

Now that we have a parsed domain-problem pair, we can move on to simulation. Because we only want to simulate a PDDL problem, we will use `LocalSimulator`, which allows for precisely this. We can create a `LocalSimulator` from our domain and problem like so:

```python
from pddlsim.local import LocalSimulator

local_simulator = await LocalSimulator.from_domain_problem_pair(
    domain, problem
)
```

Finally, we need to use `LocalSimulator`'s `simulate` method to simulate this problem. For this however, we need the code for an agent. At the most basic level, for PDDLSIM, an agent is something that picks actions to perform in the simulated problem sequentially, based on its state. Therefore, if we want to create a simple agent, it suffices to create a function from a set of possible actions, to a chosen one. We will call this function `pick_grounded_action`:

```python
import random
from collections.abc import Sequence

from pddlsim.ast import GroundedAction


def pick_grounded_action(
    actions: Sequence[GroundedAction],
) -> GroundedAction:
    return random.choice(actions)
```

As one can see, for now, our function isn't particularly sophisticated, picking actions at random. PDDLSIM's action class is called `GroundedAction`, as in PDDL, action definitions (or schemas), from which grounded actions are made, are sometimes also referred to as "actions". This resolves the ambiguity.

Now that we have a simple agent "core", we will need to wrap it through several layers before we can pass it to the `simulate` method, as that method expects an `AgentInitializer`, which would allow us to run some initialization code for the agent. As we aim to keep this example simple, instead of creating an `AgentInitializer`, we will use the function `with_no_initializer` to create a dummy one for us, as we won't do initialization. `with_no_initializer` takes a `Callable[[SimulationClient], Awaitable[SimulationAction]]` as input. In other words, an async function that uses a `SimulationClient` to return a `SimulationAction`. This is different from the way our `pick_grounded_action` works: for each time step, we are given access to a simulation proxy (`SimulationClient`), allowing us to gather information on the current environment state, and return a `SimulationAction`, which is a supertype of `GroundedAction`, allowing to express other actions, such as the agent giving up.

With this in mind, let's see the implementation of this function:

```python
from pddlsim.remote.client import (
    GiveUpAction,
    SimulationAction,
    SimulationClient,
)

async def get_next_action(simulation: SimulationClient) -> SimulationAction:
    options = await simulation.get_grounded_actions()

    match len(options):
        case 0:
            return GiveUpAction.from_dead_end()
        case 1:
            return options[0]
        case _:
            return pick_grounded_action(options)
```

As one can see, we use the simulation client to get all possible grounded actions for this time step, which we will then supply into `pick_grounded_action`. Before this however, we split into three cases:

- If there are no valid actions, we give up with a `GiveUpAction` (a `SimulationAction` but not a `GroundedAction`)
- In case we have no need for choice (only 1 possible action), we return that action
- Otherwise, we supply the options we got from the simulation into `pick_grounded_action`

By wrapping this function with `with_no_intializer`, we can get a valid input to the `LocalSimulator`'s `simulate` method. Speaking of which, let's now do that:

```python
termination = await local_simulator.simulate(
    with_no_initializer(get_next_action)
)

if termination.is_goals_reached():
    print("Success!")
else:
    print(f"Failure!: {termination}")
```

After finishing the simulation, the local simulator returns us an object of type `SessionTermination`, representing how the simulation ended: this can be by a success from the agent, i.e., with the goal being reached, by encountering some internal error, etc. Here, we just check to see if we solved the problem, and show a message accordingly.

Running this program, eventually, we will see an output like:

```
Success!
```

As the problem we are simulating has no dead ends, eventually, our random agent will solve the problem.

### Full code

```python
import asyncio
import random
from collections.abc import Sequence

from pddlsim.parser import parse_domain, parse_problem
from pddlsim.remote.client import (
    GiveUpAction,
    SimulationAction,
    SimulationClient,
    with_no_initializer,
)
from pddlsim.local import LocalSimulator
from pddlsim.ast import GroundedAction


def pick_grounded_action(
    actions: Sequence[GroundedAction],
) -> GroundedAction:
    return random.choice(actions)


async def get_next_action(simulation: SimulationClient) -> SimulationAction:
    options = await simulation.get_grounded_actions()

    match len(options):
        case 0:
            return GiveUpAction.from_dead_end()
        case 1:
            return options[0]
        case _:
            return pick_grounded_action(options)


async def main() -> None:
    with open("domain.pddl") as domain_file, open("problem.pddl") as problem_file:
        domain = parse_domain(domain_file.read())
        problem = parse_problem(problem_file.read(), domain)

    local_simulator = await LocalSimulator.from_domain_problem_pair(
        domain, problem
    )

    termination = await local_simulator.simulate(
        with_no_initializer(get_next_action)
    )

    if termination.is_goals_reached():
        print("Success!")
    else:
        print(f"Failure!: {termination}")


if __name__ == "__main__":
    asyncio.run(main())
```

### Some improvements to the program

#### Parsing

One useful addition to the PDDLSIM parsing code, are specialized functions for parsing PDDL files directly, and functions for parsing domains and problems at the same time (avoiding the awkward sharing of the parsed domain). In particular, we could rewrite the IO section of our code:

```python
from pddlsim.parser import parse_domain, parse_problem

with open("domain.pddl") as domain_file, open("problem.pddl") as problem_file:
    domain = parse_domain(domain_file.read())
    problem = parse_problem(problem_file.read(), domain)
```

To instead look like:

```python
from pddlsim.parser import parse_domain_from_file, parse_problem_from_file

domain = parse_domain_from_file("domain.pddl")
problem = parse_problem_from_file("problem.pddl", domain)
```

Or even more tersely, as:

```python
from pddlsim.parser import parse_domain_problem_pair_from_files

domain, problem = parse_domain_problem_pair_from_files("domain.pddl", "problem.pddl")
```

This particular function also has a more flexible alternative that doesn't assume you want to parse files, but instead allows you to parse arbitrary strings: `parse_domain_problem_pair`.

Finally however, `LocalSimulator` itself actually has one more shortcut to allow us to shorten this code even further:

```python
from pddlsim.local import LocalSimulator

local_simulator = await LocalSimulator.from_domain_problem_pair_files(
    "domain.pddl", "problem.pddl"
)
```

#### Direct simulation

Of course, even with the code as it stands from the last section, we have one more inefficiency: we store a local simulator variable, only to use to just once. In this case, we could instead directly run a simulation from a domain and problem, like so:

```python
from pddlsim.local import simulate_domain_problem_pair

termination = await simulate_domain_problem_pair(
    domain,
    problem,
    with_no_initializer(get_next_action)
)
```

Or with the same idea from the previous section:

```python
from pddlsim.local import simulate_domain_problem_pair_from_files

termination = await simulate_domain_problem_pair_from_files(
    "domain.pddl",
    "problem.pddl",
    with_no_initializer(get_next_action)
)
```

## Going beyond local with remote simulation

Local PDDL simulation is nice, but we can take this a step further. PDDLSIM is designed to allow for full separation between the agent code and the simulation code, by having them interacting over the network. In fact, this is how local simulation is implemented! Using the loopback interface (`127.0.0.1`). For this example, we are going to create a simple agent that can interact with any remote simulation. We will assume the availability of two values: `HOST`, being a string IP address of the simulation network interface, and `PORT`, being the listening port on that interface.

Because we have already implemented an agent in the last section (See [A first program: local simulation of a PDDL problem](#a-first-program-local-simulation-of-a-pddl-problem)), we can reuse that code here. Specifically, we assume we have access to the `get_next_action` function, which we can turn into an agent initializer at any time via `with_no_initializer` from `pddlsim.remote.client`. With this in mind, we can connect to our remote simulation like so:

```python
from pddlsim.remote.client import act_in_simulation, with_no_initializer


termination = await act_in_simulation(
    HOST,
    PORT,
    with_no_initializer(get_next_action),
)
```

where `termination` is again, a `SessionTermination` object. Like previously, we can branch on its value, and print an output accordingly:

```python
if termination.is_goals_reached():
    print("Success!")
else:
    print(f"Failure!: {termination}")
```

As one can see, there aren't many differences in terms of approach, between local and remote simulation. The APIs are mostly the same, and use the same constructs.

### Implementing a more interesting agent

After having connected a very simple agent to a remote simulation, a natural next step is to attempt the same with a more complicated agent. Specifically, we are going to add state to our agent, so that it can do two things:

- Avoid returning to the previous state
- Give up after reaching a maximum number of actions

First, because we need to define the maximum number of actions, we will need to define how the agent can be configured. To do this, we will make an `AgentConfiguration` class to store such information:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class AgentConfiguration:
    max_steps: int
```

With a way to configure an agent, let's now define its state:

```python
from pddlsim.ast import Domain, Problem
from pddlsim.remote.client import SimulationClient
from pddlsim.state import SimulationState


@dataclass
class Agent:
    configuration: "AgentConfiguration"
    client: SimulationClient
    domain: Domain
    problem: Problem
    previous_state: SimulationState | None
    steps: int = 0
```

we need the `configuration` to give up once we reach `max_steps`, the `client` because PDDLSIM's `NextActionGetter` takes no parameters as input, so we must store our client, and `previous_state` and `steps` for obvious reasons. `domain` and `problem` are part of the state, as in order to figure out if an action will lead us back to the previous state, we need to know how that action is defined.

With our agent's state defined, let's now use it to define the core subroutine in our agent's operation: determining if a given grounded action will take us to the previous state:

```python
from pddlsim.ast import GroundedAction
from pddlsim.simulation import Simulation


async def _is_action_backtracking(
    self, grounded_action: GroundedAction
) -> bool:
    simulation = Simulation.from_domain_and_problem(
        self.domain, self.problem, await self.client.get_perceived_state()
    )
    simulation.apply_grounded_action(grounded_action)

    return simulation.state == self.previous_state
```

First, we construct a `Simulation` object using the simulated domain-problem pair and the current environment state. This will then allow us to apply the action to that simulation, with `apply_grounded_action`. After this, we simply compare the states, and return a value accordingly.

With this subroutine created, we can now define our "`NextActionGetter`":

```python
from pddlsim.remote.client import SimulationAction


async def get_next_action(self) -> SimulationAction:
    if self.steps >= self.configuration.max_steps:
        return GiveUpAction("max steps reached")

    grounded_actions = await self.client.get_grounded_actions()
    non_backtracking_actions = [
        grounded_action
        for grounded_action in grounded_actions
        if not await self._is_action_backtracking(grounded_action)
    ]

    # Only backtrack if possible
    possibilities = (
        non_backtracking_actions
        if non_backtracking_actions
        else grounded_actions
    )

    # Pick the action
    picked_action = random.choice(possibilities)

    # Update state accordingly
    self.steps += 1
    self.previous_state = await self.client.get_perceived_state()

    return picked_action
```

With this, our agent is complete. Despite this, our `AgentInitializer` is not. For this, we will need a way to go from an `AgentConfiguration` to our `NextActionGetter`. For this, let's add a new method to `AgentConfiguration`, to do this:

```python
async def initialize(self, client: SimulationClient) -> NextActionGetter:
    domain = await client.get_domain()
    problem = await client.get_problem()

    return Agent(self, client, domain, problem, None).get_next_action
```

And with that, we have a full agent, that can initialize itself, and provides a next-action-getter. To create an `AgentInitializer` from our `AgentConfiguration`, one can just run `AgentConfiguration(max_steps=300).initialize`, replacing `300` with a suitable `max_steps` value.

### Full code

```python
import asyncio
import random
from dataclasses import dataclass

from pddlsim.ast import Domain, Problem
from pddlsim.remote.client import (
    GiveUpAction,
    NextActionGetter,
    SimulationAction,
    SimulationClient,
    act_in_simulation,
)
from pddlsim.ast import GroundedAction
from pddlsim.simulation import Simulation
from pddlsim.state import SimulationState


@dataclass
class Agent:
    configuration: "AgentConfiguration"
    client: SimulationClient
    domain: Domain
    problem: Problem
    previous_state: SimulationState | None
    steps: int = 0

    async def _is_action_backtracking(
        self, grounded_action: GroundedAction
    ) -> bool:
        simulation = Simulation.from_domain_and_problem(
            self.domain, self.problem, await self.client.get_perceived_state()
        )
        simulation.apply_grounded_action(grounded_action)

        return simulation.state == self.previous_state

    async def get_next_action(self) -> SimulationAction:
        if self.steps >= self.configuration.max_steps:
            return GiveUpAction("max steps reached")

        grounded_actions = await self.client.get_grounded_actions()
        non_backtracking_actions = [
            grounded_action
            for grounded_action in grounded_actions
            if not await self._is_action_backtracking(grounded_action)
        ]

        possibilities = (
            non_backtracking_actions
            if non_backtracking_actions
            else grounded_actions
        )

        picked_action = random.choice(possibilities)

        self.steps += 1
        self.previous_state = await self.client.get_perceived_state()

        return picked_action


@dataclass(frozen=True)
class AgentConfiguration:
    max_steps: int

    async def initialize(self, client: SimulationClient) -> NextActionGetter:
        domain = await client.get_domain()
        problem = await client.get_problem()

        return Agent(self, client, domain, problem, None).get_next_action


async def main() -> None:
    port = int(input("What port to connect to? (0-65535): "))
    termination = await act_in_simulation(
        "127.0.0.1",
        port,
        AgentConfiguration(300).initialize,
    )

    print(f"Finished with: {termination}")


if __name__ == "__main__":
    asyncio.run(main())
```

## Creating a simulation server with PDDLSIM

We've already seen how to use PDDLSIM for creating a simulation client. Creating the other side of this pair, a simulation serverr, is also fairly simple to do in PDDLSIM. Generally, creating a server is done using the `start_simulation_server` function, or its deriatives. Here is a simple usage example:

```python
from pddlsim.remote.server import start_simulation_server


await start_simulation_server(domain, problem, host)  # Server is up to serve incoming clients
```

`domain` and `problem` can be obtained by using `pddlsim.parser`. What about `host` however? `host` is the address of the network interface to host the server on. For example, `127.0.0.1` is the loopback interface, which only allows programs on the actual machine to connect through it. You can make your server usable by others on your local network by supplying your computer's private IP address.

On Linux, one way to get the IP address is via:

```bash
ip a show
```

And looking for an interface like `eno1`: specifically, `BROADCAST` and `MULTICAST` interface. Generally, the private IP address will start with `192.168`, like in the following example output excerpt:

```
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether XX:XX:XX:XX:XX:XX brd ff:ff:ff:ff:ff:ff
    altname XXXXXXXXX
    altname XXXXXXXXXXXXXXX
--> inet 192.168.1.12/24 brd 192.168.1.255 scope global dynamic noprefixroute eno1
       valid_lft XXXXXsec preferred_lft XXXXXsec
```

Here, the IP address is pointed to with the arrow (`-->`). If you wish to expose your server to computers on other networks, you will have to port-forward the connection, for which there are many guides online. Once you finish port-forwarding, you will need to specify the IP address and port used on your router. Luckily, `start_simulation_server` also let's you specify a port, like so:

```python
from pddlsim.remote.server import start_simulation_server


await start_simulation_server(domain, problem, host, port)  # Server is up to serve incoming clients
```

Finally, like other interfaces in PDDLSIM, we also have a version of `start_simulation_server` that takes in PDDL file paths directly:


```python
from pddlsim.remote.server import start_simulation_server_from_files


await start_simulation_server_from_files("domain.pddl", "problem.pddl", host)  # Server is up to serve incoming clients
```

Once we create a server, one useful thing to do, is activate logging for it, so that we can tell what it is doing at any point in time. PDDLSIM has support for Python's `logging` library, and so logging is as simple as running:

```python
import logging

logging.basicConfig(level=logging.DEBUG)  # Shows messages of severity `DEBUG`, or higher
```

or a similar invocation.

### Full code

```python
import asyncio
import logging

from pddlsim.remote.server import start_simulation_server_from_files


HOST = "127.0.0.1
PORT = None


async def main() -> None:
    await start_simulation_server_from_files(
        "domain.pddl",
        "instance.pddl",
        HOST,
        PORT,
    )


if __name__ == "__main__":
    logging.basicConfig(level=logging.DEBUG)

    asyncio.run(main(), debug=True)
```

## What's next?

Following this tutorial, you should now have a good understanding of the core capabilities of PDDLSIM, and how using it actually looks like. If interested however, you may wish to learn about more specific parts of using PDDLSIM, such as:

- Interacting with problems containing multiple goals (see [Multiple Goals](Multiple-Goals))
- Interacting with `Domain` and `Problem` objects defined in `pddlsim.ast` to query/generate/modify domains and problems (see the [API reference](https://galk-research.github.io/pddlsim/ast.html))
- Understanding probabilistic effects (see [Probabilistic Effects](Probabilistic-Effects))
- Dealing with problems containing hidden information, and defining such problems (see [Revealables](Revealables) and [Fallible Actions](Fallible-Actions))
- Using off-the-shelf planners in your agents (see [Using Planners](Using-Planners))

If you prefer just learning by example, do also make sure to check [the examples folder](../blob/main/examples), which contains example agents, simulation code, etc. Finally, an API reference for PDDLSIM is [available online](https://galk-research.github.io/pddlsim).