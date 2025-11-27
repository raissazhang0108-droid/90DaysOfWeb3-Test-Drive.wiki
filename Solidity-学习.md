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


