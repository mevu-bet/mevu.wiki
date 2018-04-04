In the event that you would like a third party to have final say over a disputed bet a user may appoint a judge after the original bet is created but before it is taken.

```solidity
function addJudge (bytes32 wagerId, address judge) onlyMaker(wagerId) notTaken(wagerId) external
```