## Input Language
The input language of the planner is PPDDL. Depending on the requirements used by the domain file, the planner assumes a different type of probabilistic planning problem:

* If the `:rewards:` requirement is used, it is assumed that the objective is to maximize or minimize a reward. The fluent `reward` is used to specify the rewards. In this setting, it is assumed that the agent may terminate at any time, keeping his current reward. Additionally, a bonus reward can be specified for termination in goal states.
* Otherwise, it is assumed that the problem is a stochastic shortest- or stochastic longest-path problem. The fluent total-cost is used to specify the costs. In this setting, the agent may only terminate in goal states, at no additional cost.

The direction of the optimization can be specified using <code>(:metric _direction_ _objective-fluent_)</code>,
where *direction* is either `maximize` or `minimize` and *objective-fluent* is the respective objective fluent, i.e., `reward` or `total-cost`.

To specify an operator reward / cost, the PPDDL effects <code>(increase (_objective-fluent_) _integer-value_)</code> and
<code>(decrease (_objective-fluent_) _integer-value_)</code>
are used. They can also be used within probabilistic effects. If the problem is reward-based, the bonus reward for terminating in the goal can
be specified via
<code>(:goal-reward _integer-value_)</code>.

## Calling the Planner
Calling the planner with a specific search configuration is mostly analogous to how it is done for Fast Downward (see the documentation for Fast Downward's [option syntax](https://www.fast-downward.org/OptionSyntax) and [usage examples](https://www.fast-downward.org/PlannerUsage#Examples)). An example call could look like this:
```
./fast-downward my_fav_domain.pddl --search "ilao()"
```

Aliases can be added to the file `misc/aliases.py` to make the invocation easier for long search configurations:
```
./fast-downward --alias my_alias my_fav_domain.pddl
```

## State Space Model
Internally, ProbFD uniformly represents every planning problem as a stochastic shortest-path problem (SSP) with termination costs. Formally, this is a tuple $\langle S, A, T, C, C_\dagger, I \rangle$, where

* $S$ is a set of states,
* $A$ is the set of actions,
* $T : S \times A \times D(S)$ is the probabilistic transition function where $D(S)$ is the set of probability distributions over $S$,
* $C : A \to \mathbb{R}$ is an action cost function,
* $C_\dagger : S \to \mathbb{R} \cup \{ \infty \}$ is a state termination cost function and
* $I \in S$ is the initial state.

The objective is to find a proper policy for $I$, i.e., a policy $\pi$ that terminates with certainty, with minimal expected cost by virtue of $C$ and $C_\dagger$. Reward-based problems are translated into this form by first negating all rewards and treating them as costs. The termination cost of a non-goal state is the negated goal reward and the termination cost of a goal state is always zero. For cost-based problems, the termination cost is $\infty$ for non-goal states and $0$ for goal states.