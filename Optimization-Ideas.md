## Ideas for optimization

[Please read this in its entirety!](https://blog.polymath.network/solidity-tips-and-tricks-to-save-gas-and-reduce-bytecode-size-c44580b218e6)

1. Turn strings into constants and re-use them

2. Remove unnecessary storage as much as possible, such as __gap variables ([here is the rationale for them](https://forum.openzeppelin.com/t/what-exactly-is-the-reason-for-uint256-50-private-gap/798))

3. Turn modifiers into function calls sometimes

4. Stop using SafeMath, there is no need after compiler version 0.8