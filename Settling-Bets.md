## Standard Bets
### Reporting The Outcome
After the event which was bet upon has completed, the betting players must input the results of the match using the ```submitVote()``` function found in [WagersController.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/WagersController.sol)
```solidity
function submitVote (      
        bytes32 wagerId,
        uint winnerVote
    ) 
        onlyBettor(wagerId) 
        notPaused 
```
Currently, to trigger settlement before the Oracle period is over, both players must report the outcome. In the future we will look to change it so that if the losing player is the first to report and admits a loss than the winning player need not report. However what is more likely to happen is that the winner reports promptly and the loser never does, this would require the winner to wait until oracles have voted and the event has been finalized before claiming their win.

If because of a withheld report or an outcome dispute the winner is not immediately paid, they will have to wait for the oracle period to end and then trigger payment by calling ```submitVote()``` once more. Once the event has been finalized the second calling of ```submitVote()``` will unlock the winnings in the [Rewards.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/Rewards.sol) contract and allow the winner to withdraw at their leisure by calling ```withdraw()``` in [Mevu.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/Mevu.sol).


## Custom Bets