## Welcome to the meVu wiki!
> This will be a work in progress as the project goes on so check back frequently for updates. 

The meVu platform is made up of several smart-contracts containing relevant state as well as a higher level of smart-contracts with the authority to change that state and the logic to determine how the state should be changed. There is some mixing of state and logic throughout the platform but the general design principle has been to separate the two where possible.
To interact with the platform, the front-end will use the functions in the controller contracts which will then save the necessary state in the state container contracts.

***
 
### The main state containers are:
* [Events.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/Events.sol)
* [Oracles.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/Oracles.sol)
* [Wagers.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/Wagers.sol)
* [CustomWagers.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/CustomWagers.sol)
* [Rewards.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/Rewards.sol)

***

### The controller contracts are:
* [EventsController.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/EventsController.sol)
* [OraclesController.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/OraclesController.sol)
* [WagersController.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/WagersController.sol)
* [CustomWagersController.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/CustomWagersController.sol)

