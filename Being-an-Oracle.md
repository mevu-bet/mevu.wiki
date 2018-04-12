## Being Verified
In order to become an Oracle a user must first have their ethereum address added to the mapping of verified Oracles in [OracleVerifier.sol](https://github.com/mevu-bet/mevu/blob/master/contracts/OracleVerifier.sol). Currently only an address authorized by the owner can verify a new address.

## MVU Allowance
The process of oraclizing an event involves staking some amount of MVU tokens, which entails sending these tokens to the Mevu platform of smart-contracts. By establishing an allowance of your tokens that the Mevu platform can spend (with a one-time transaction), this allows users to become an oracle for an event with one transaction instead of two every time. This allowance is automatically depleted as users become Oracles and stake MVU and so must be periodically reset if it is not set high enough initially. The allowance can be set on the front end by clicking the button indicating so or by calling `approve` on the MVU token contract. 

## Registering as an Oracle for an Event


## Claiming Reward

## Claiming Refund

## Withdrawing