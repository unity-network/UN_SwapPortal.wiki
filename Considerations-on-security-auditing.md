# When to audit?

Security audits were created to help teams with great financial responsibility protect against known vulnerabilities and apply best practices in their smart contracts that would make them more robust and less error prone. 

The truth is that security audits nowadays are being held as a flag to holders, to imply the whole project is secure and the team is reliable. This is the first myth that needs to be debunked. Many teams are taking advantage of these flags and using them inappropriately, leaving a big part of their projects' codebase unaudited. Others, spend money auditing already audited code just to have that stamp glowing on their marketing pages. 

And this is what needs to be solved before deciding what to audit in this project. 


# The UNT token smart contract

The entire contract code is this:

`// SPDX-License-Identifier: MIT`
`pragma solidity ^0.8.4;`

`import "@openzeppelin/contracts/token/ERC20/ERC20.sol";`

`contract UNT is ERC20 {`
    `constructor() ERC20("UNT", "UNT") {`
        `_mint(msg.sender, 12000000 * 10 ** decimals());`
    `}`
`}`

If you take away compiler instructions, all you're left with is a single statement:

`_mint(msg.sender, 12000000 * 10 ** decimals());`

The rest of the contract's functionality is guaranteed by the ERC20 standard implementation of OpenZeppelin, a contract which has been audited and used countless times. The single statement makes this a fixed supply ERC20 token, since there is no way (in the ERC20 standard used) of calling "mint" from outside the contract. 

