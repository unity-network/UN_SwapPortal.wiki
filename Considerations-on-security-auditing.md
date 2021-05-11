# When to audit?

Security audits were created to help teams with great financial responsibility protect against known vulnerabilities and apply best practices in their smart contracts that would make them more robust and less error prone. 

The truth is that security audits nowadays are being held as a flag to holders, to imply the whole project is secure and the team is reliable. This is the first myth that needs to be debunked. Many teams are taking advantage of these flags and using them inappropriately, leaving a big part of their projects' codebase unaudited. Others, spend money auditing already audited code just to have that stamp glowing on their marketing pages. 

Intention needs to be clear before deciding what to audit in this project. 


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


# The Migration  smart contract

This is a single function contract: 

_// SPDX-License-Identifier: MIT_
_pragma solidity ^0.8.4;_

_import "@openzeppelin/contracts/token/ERC20/ERC20.sol";_
_import "@openzeppelin/contracts/access/Ownable.sol";_
_import "@openzeppelin/contracts/utils/math/SafeMath.sol";_

_contract TokenSwap {_
    _using SafeMath for uint256;_
    _uint256 public _arrayLimit = 250;_
   
    _event MultiSend(uint256 total, address tokenAddress);_
    
    _function multiSendERC20(address[] calldata receivers, uint256[] calldata amounts, address token) external  {_
        _require(receivers.length == amounts.length, "Each receiver address must have exactly one correspondent amount to be sent");_
        _require(receivers.length < _arrayLimit, "The given address list exceeds allowed size");_
        _ERC20 _token = ERC20(token);_
        _uint256 total = 0;_
        
        _for (uint256 i=0; i<receivers.length; i++) {_
            __token.transferFrom(msg.sender, receivers[i], amounts[i]);_
            _total += amounts[i];_
        _}_
        _emit MultiSend(total, token);_
    _}  _
_}_

It is important to note that, once the migration process is over, this contract will never hold funds again. Furthermore, while it is holding UNT tokens, the UNT token will be valueless because there will be no pool on UniSwap yet and the project will be just starting. So, in a way, there isn't a great security concern here as well.  