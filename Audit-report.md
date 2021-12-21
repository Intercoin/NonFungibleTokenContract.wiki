# Factory:
The Factory contract has been audited. It does not contain many external functions, and as a consequence, not many possible attack vectors.
Some vulnerabilities were found:
- If the implementation self-destructs, all copies stop working
- It is possible to create your own factory and duplicate name and symbol, and we cannot control it

# NFTSafeHooks:
An audit of the NFTSafeHooks contract was performed. Vulnerabilities of various levels were identified, including critical vulnerabilities. All of the vulnerabilities were fixed and the tests were adapted.

## The contract was tested for the following vulnerabilities:
- Front-run by the contract owner (e.g., change in token price, currency, commission, or any other terms of sale). 
- Initiation by the contract holder of such a contract state, in which already purchased user tokens were limited in their functionality (inability to sell, transfer, burn, etc.).
- Considered the cases when the author of the series changes the conditions of token sale in order to affect the current sales of his series or the state of tokens already purchased from this series
- We considered an attempt by a user to steal a token, buy it back at an unfair price, take advantage of Reentrancy when sending a refund, an attempt to deliver his "hacker" token, etc.

## Concluded that:
- Front-run of hooks, terms of sale (excluding commissions) by an owner is impossible
- Front-run of terms of sale by the author is impossible
- Front-run of the commission is POSSIBLE. Immediately before putting a token up for sale, the owner can make an arbitrary commission and it will immediately apply to that sale. However, if the token already has a commission (and the token is put up for sale), new commission values that are higher than the previous value will not apply to it, but the owner can lower the commission and it will be applied to it.

## Detected vulnerabilities:
- A critical vulnerability has been found in the contract. Attack vector: Alice puts up a token for sale on our marketplace for a small value. On another marketplace, she sells (the marketplace calls transferFrom) the token to Bob for a significant amount of tokens. Immediately she calls the buy function and redeems the token back for unfair price. The problem was that the token was removed from the sale on the secondary purchase, but not on the transfer. This vulnerability has been fixed.
- The token operator could, in addition to token transactions, change information about all the series that the token owner owns, change the commission and other terms of token sales. Fixed
- Series author could call setSeriesInfo, put onSaleUntil > current, but less than block.timestamp. In this case, an event was emitted even though the token was not actually available for sale. Fixed
- Owner could put invalid commission, so that at least for some of the series the sum of commissions of author and owner was > 100%. Additional check added.

