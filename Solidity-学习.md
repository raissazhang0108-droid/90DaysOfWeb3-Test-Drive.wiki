# 1.Header
pragma solidity ^0.8.19;


# 2.数据类型

类型 | 描述 | 示例
-- | -- | --
布尔型 (Booleans) | 只有两个值：true 或 false。 | bool isOwner = true;
整型 (Integers) | 用于存储整数。 |  
无符号整型 (uint) | 仅存储非负整数，从 uint8 到 uint256 (以 $8$ 位递增)。uint 是 uint256 的别名。 | uint256 balance = 100;
有符号整型 (int) | 存储正数和负数，从 int8 到 int256 (以 $8$ 位递增)。int 是 int256 的别名。 | int temperature = -5;
地址类型 (address) | 用于存储一个 $20$ 字节的以太坊地址。 | address owner = 0x...;
address | 只能发送/接收 ETH。 | address payable recipient;
address payable | 除了普通地址的功能，还具有 transfer 和 send 方法，可以接收 ETH。 | owner.transfer(1 ether);
定长字节数组 (bytesN) | 存储固定长度的字节序列，从 bytes1 到 bytes32。 | bytes4 signature = 0xabcd1234;
枚举类型 (enum) | 用户自定义的类型，用于创建一组固定的命名常量。 | enum Status { Pending, Approved, Rejected };

例如：

### 2. 枚举体 (Enum) 正确用法示例

```solidity
contract StateMachine {
    // 1. 定义枚举体
    enum State {
        Idle,
        Working,
        Finished
    }

    // 2. 声明一个公共状态变量
    State public currentState = State.Idle; 

    function startWorking() public {
        currentState = State.Working;
    }
}
```

注意：枚举体在合约内定义，它本身没有 public 关键字修饰。


下面例子介绍 function enum 以及 复制的使用

```
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.19;

contract CrowdSale{
    // 定义结构体 (通常放在合约开头)
    struct Investor {
        address wallet;
        uint256 investmentAmount;
        bool isWhitelisted;
    }

    // 声明一个 Investor 结构体的状态变量
    Investor public topInvestor;

    // 使用映射 (mapping) 存储多个 Investor 记录
    // 将地址映射到其对应的 Investor 结构体
    mapping(address => Investor) public investors;

    
    function  recordNewInvestor(address _addr, uint256 _amount) public {
        require(!investors[_addr].isWhitelisted, "Investor already recorded.");
        // 2. 两种赋值方式:

        // 方式 A: 逐个字段赋值
        investors[_addr].wallet = _addr;
        investors[_addr].investmentAmount = _amount;
        investors[_addr].isWhitelisted = true;


        // 方式 B: 构造函数式赋值 (字段顺序要匹配结构体定义)
        topInvestor = Investor(_addr,_amount,true);

        // 3. 将新实例放入映射
        investors[_addr] = topInvestor;

}

    // 查找并返回投资金额
    function getInvestment(address _addr) public view returns (uint256) {
        return investors[_addr].investmentAmount;
    }

    // 更新结构体中的单个字段
    function updateWhitelisting(address _addr, bool _status) public {
        investors[_addr].isWhitelisted = _status;
    }

}

```

