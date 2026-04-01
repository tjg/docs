# Intuition for Monte Carlo Tree Search

## Monte Carlo Tree Search

Here's your game tree. You're at the root, considering which move to make:
<img src="mcts/pacman-decision-tree.png" width="50%">

### Searching for good moves

You have a neural net. It's Meta PacmaNN, devourer not of pellets — but game states! Your engine moves him around the tree to find good moves.

<img src="mcts/pacman-mcts-steps.png" width="50%">


### Neural net power: Value

Your NN consumes a game state and estimates its "value" — its long-term desirability after taking into account the states that are likely to follow. 

It's between -100% (total loss) and 100% (total win). So -20% is a somewhat disadvantageous position.

BTW, if the state's end-of-game, then no need to use the NN. Instead, a loss is scored as -100%, a draw's 0, and a win's 100%.

<img src="mcts/pacman-value.png" width="50%">


### Neural net power: Policy

Your NN can also offer a policy — a sort of bias or "prior." It helps define behavior in a given situation — corresponding to what in psychology would be called stimulus–response rules or associations.

<img src="mcts/pacman-policy.png" width="50%">


### Choosing a child node: PUCT

PUCT is about the tradeoff between **exploit** vs **explore**: prefer what so far appeared best to obtain reward, versus trying a variety of actions it hasn't tried before.

The idea:
- At a node, first *explore* your policy's biases, because you don't have evidence about what to *exploit*.
- Then the next times you revisit this node, focus more on researching actions with high values to *exploit*.
- Eventually, be more willing to *explore* nodes you were biased against, especially if they show evidence of surprisingly great outcomes to *exploit*.

I mention figures like `-20%` — but for this formula, use absolute numbers like `-0.2`.

<img src="mcts/PUCT-definition.png" width="100%">

At a node, traverse its action with the highest PUCT score:

<img src="mcts/pacman-PUCT-visit.png" width="50%">


### Nodes

Support the PUCT formula by storing the following info in each node. And whenever you visit a node, update its `# visits` counter. 

<img src="mcts/pacman-node-contents.png" width="50%">


### Backpropagate total value

<img src="mcts/pacman-backpropagation.png" width="50%">


## Training

To train the neural net, you can feed it a game (from playing itself, a champion, or a game with humans). At each game-state, you train it using gradient descent towards these signals:
- value head: +1 if win, -1 if loss, 0 if draw
- policy head: the distribution of how much you visited each action (during the tree search)

<img src="mcts/pacman-training.png" width="50%">


### Policy head

We can imagine the policy head as providing a bias that guides the tree search. The tree searches gave us a new, more refined distribution based on evidence of what the engine and value head actually found valuable during the game.


## More ideas

### Auxiliary heads

There might be other NN heads, not just value & policy heads. Like maybe you could have one for combos, or for econ strategies.

An engine may not necessarily use these new heads directly, but rather for better training — refining the NN's foundational layers, which will presumably affect the value & policy heads.


### Mess with tree search

You could tinker with different tree search strategies. For example, if you detect a terminal (end-of-game) node, just greedily do depth-first search.

And fully searching the tree can even lead to edge cases that may be bad for training. For example, the NN can overtrain on the move that's best in that particular position, maybe overgeneralizing it into a hard rule. And under normal MCTS, you end up picking the action with the highest visit-count (as the move you end up making), so maybe the tree search ends up reflecting just the tree geometry's shape, rather than new evidence of good moves.


### History: Rollouts

Before AlphaZero and the rise of neural nets, there was something called "rollouts" that gave you a janky-looking `value(state)` function. Basically, you just made random (or biased-random-ish) moves until you hit an game-end state. Loss = -1, draw = 0, and win = 1 — that would give you `value(state)`, not some neural net.

Surprisingly, it worked decently, because of the law of large numbers. Sure, maybe any given time it'd give a bad answer. But do it over all your unevaluated nodes, and statistically it might not be so bad.

Maybe this idea might actually be useful again somehow, at least as inspiration?


### Different algorithm

Something called [TD(λ)](https://github.com/Infinite-Orchard/vale-of-eternity-cli/blob/1353d69c7d35148d3e6c53388e071a32b52ad0b7/plans/round_td_lambda.md#L4).
