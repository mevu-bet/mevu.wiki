To actually make or take a bet the mevu front-end app will be used to send a transaction to the [WagersController](https://github.com/mevu-bet/mevu/blob/master/contracts/WagersController.sol) or [CustomWagersController](https://github.com/mevu-bet/mevu/blob/master/contracts/CustomWagersController.sol) contract depending on the bet type.

## Making Standard Bet
Use [WagersController](https://github.com/mevu-bet/mevu/blob/master/contracts/WagersController.sol)
```solidity
makeWager(
        bytes32 wagerId,
        bytes32 eventId,
        uint value,        
        uint odds,
        uint makerChoice,
    )    
    notMade(wagerId)
    eventUnlocked(eventId)   
    checkBalance(value)
    notPaused
    payable
```
***
`wagerId` The sha3 hash of the maker's ethereum address concatenated with the timestamp.  
`value`  The amount of wei the user wants to bet.  
`eventId` The `bytes32` id of the event the user is betting on.  
`odds`  The odds chosen by the bet maker where `100` is **1 : 1** (So `1` would be **1 : 100** and `200` would be **2 : 1**)  
`makerChoice` The team the maker is betting on, either `1` or `2`.  
> Note: The `checkBalance` modifier allows a user to place a bet without sending the corresponding amount of eth if they have enough unlocked eth in the contract system already to make up the difference. It remains to be seen if this will be useful from a front-end perspective.
