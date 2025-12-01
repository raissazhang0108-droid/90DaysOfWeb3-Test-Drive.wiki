给定一个合约：
```
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.19;

contract SimpleStorage {
    uint public storedData;

    constructor() public {
        storedData = 100;
    }

    function set(uint x) public {
        storedData = x;
    }

    function get() public view returns (uint retVal) {
        return storedData;
    }
}
```
代码解释：
// SPDX-License-Identifier: UNLICENSED
个人使用

Solidity 官方要求（从 0.6.8 起），必须明确声明许可证，否则编译器会给出警告。

定义参数：storedData
构造函数：
constructor，设置storedData=100
function set：设置storedData为x
function get：获得storedData的值




