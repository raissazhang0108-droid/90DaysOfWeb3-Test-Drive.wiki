# 1.使用 Remix进行在线学习
地址：https://remix.ethereum.org/#lang=en&optimize&runs=200&evmVersion&version=soljson-v0.8.30+commit.73712a01.js


# 1.Header
pragma solidity ^0.8.19;

# 2.数据类型解释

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

Remix中测试

步骤一：编译合约
切换到编译标签：点击 Remix 左侧工具栏的第二个图标（看起来像一个 Solidity 标志）。

选择合约：确保在下拉菜单中选中了 CrowdSale 合约。

点击 Compile [合约名].sol：确保编译成功（左侧图标出现绿色的对勾）。

步骤二：部署合约
切换到部署标签：点击 Remix 左侧工具栏的第三个图标（看起来像一个 Ethereum 标志）。

选择环境：

推荐使用 Remix VM (Cancun)，因为它速度最快，并且提供免费的模拟 ETH。

确保在 "Account" 下选择一个账户。

点击 Deploy 按钮：

部署成功后，您的合约将出现在底部 “Deployed Contracts”（已部署合约）列表中。

步骤三：测试 topInvestor
部署的合约面板上会有您合约中所有 public 变量和函数的按钮。

查看 topInvestor Getter：

在已部署合约的面板中，您会看到一个蓝色的按钮，上面写着 topInvestor。

首次调用（读取默认值）：

点击蓝色的 topInvestor 按钮。

此时，您会看到返回一个数组，显示结构体的默认值：

wallet (address): 0x0000000000000000000000000000000000000000

investmentAmount (uint256): 0

isWhitelisted (bool): false

调用设置函数：

找到 橙色 的 recordNewInvestor 函数按钮。

在输入框中填入测试数据，例如：

_addr 填入您想用的账户地址，例如 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4

_amount 填入一个金额，例如 1000

点击 transact 按钮。

再次调用 topInvestor：

再次点击蓝色的 topInvestor 按钮。

这次您会看到返回的值已经被更新为您刚刚输入的数据：

wallet: 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4

investmentAmount: 1000

isWhitelisted: true


结果运行如下：

<img width="250" alt="image" src="https://github.com/user-attachments/assets/e47cfa06-bfe9-46f3-a219-6f8fc5125eb3" />




## indexed 使用

## 定义事件 (Event) 

```
    emit NewMemo(msg.sender, block.timestamp, _name, _message);
```

💡 如何确认事件成功触发？
如果您正确地部署了包含 emit 语句的新合约，当您执行 buyCoffee 函数后，在 Remix 控制台的交易详情中，您将看到 logs 数组不再为空，并且会明确列出 NewMemo 事件的数据。
例如：

<img width="300" alt="image" src="https://github.com/user-attachments/assets/0f32a201-c2cc-4662-a50c-e61d275d3571" />

这个没有emit：
<img width="300" alt="image" src="https://github.com/user-attachments/assets/4f482434-5c92-4c9b-bd54-b310cc0dddb8" />

## 动态数组
### 数组定义
```
    // 2. 使用动态数组存储所有留言
    Memo[] private memos;
```

🛠️ 动态数组的常用操作
动态数组提供了几个内置的成员变量和函数来管理其大小和内容。
操作/函数 | 描述 | 示例 | 作用
-- | -- | -- | --
.length | 返回数组中当前的元素数量。 | memos.length | 读取数组大小。
.push() | 将新元素添加到数组的末尾，并自动增加 .length。 | memos.push(newMemo); | 添加元素。
.pop() | 移除数组中最后一个元素，并自动减少 .length。 | memos.pop(); | 移除最后一个元素。
索引访问 | 通过索引访问特定位置的元素（索引从 $0$ 开始）。 | uint firstValue = myArray[0]; | 读写特定元素。


动态数组实例代码：

### `DynamicArrayExample.sol`

```solidity
pragma solidity ^0.8.0;

contract DynamicArrayExample {
    // 1. 定义动态数组状态变量 (存储在 storage)
    // 数组的长度是可变的，由 [] 表示
    uint256[] public scores; 

    // 2. 添加元素 (使用 .push())
    // 自动将元素添加到数组末尾，并增加 scores.length
    function addScore(uint256 _score) public {
        scores.push(_score);
    }

    // 3. 访问和修改最后一个元素
    function updateLastScore(uint256 _newScore) public {
        require(scores.length > 0, "Array is empty.");
        
        // 访问最后一个元素：索引为 length - 1
        scores[scores.length - 1] = _newScore; 
    }

    // 4. 返回动态数组 (必须指定 memory)
    // 将 storage 中的数据复制到 memory 中返回
    function getScores() public view returns (uint256[] memory) {
        return scores;
    }

    // 5. 移除最后一个元素 (使用 .pop())
    // 自动移除数组末尾的元素，并减少 scores.length
    function removeLastScore() public {
        require(scores.length > 0, "Cannot pop from an empty array.");
        scores.pop();
    }
}
```

⚠️ Gas 消耗和注意事项
* .push() 和 .pop() 的成本： 由于它们涉及修改链上存储（storage），所以会消耗 Gas。
* 删除和插入中间元素： Solidity 不支持内置的 delete 来删除数组中间的元素（它只会将元素重置为默认值，不会减少 .length）。如果您需要删除中间元素，必须手动实现逻辑，通常是通过将最后一个元素移到被删除的位置，然后使用 .pop() 移除末尾元素（这是一种 Gas 优化技术）。
* 遍历数组： **在函数中使用 for 循环遍历大型动态数组可能会消耗大量 Gas，应尽量避免在合约内部进行长数组遍历。**


## 可见性说明符 (Visibility Specifiers)

在 Solidity 中，private、public、internal 和 external 被称为可见性说明符 (Visibility Specifiers)。它们用于定义函数 (Function) 和状态变量 (State Variable) 可以在哪里被访问和调用。

关键词 | 适用对象 | 含义和访问范围 | 默认值
-- | -- | -- | --
public | 函数 & 状态变量 | 任何地方都可以访问：合约内部、继承合约和外部交易。 | 状态变量的默认值
private | 函数 & 状态变量 | 仅在定义它的合约内部可以访问。继承的合约无法访问。 | N/A
internal | 函数 & 状态变量 | 仅在定义它的合约内部和继承自它的合约中可以访问。外部交易无法访问。 | 函数的默认值
external | 函数 | 只能通过外部交易（如交易或来自其他合约的调用）来访问。不能在合约内部直接调用（除非使用 this.functionName() 方式）。 | N/A



1. 状态变量 (State Variables) 的可见性
状态变量（存储在区块链上的变量，如 uint public x; 只有三个可见性选项：

关键词 | 示例 | 访问权限 | 作用
-- | -- | -- | --
public | uint public count; | 任何人 | Solidity 会自动生成一个同名的 Getter 函数，允许外部用户读取该变量的值。
private | uint private secretNum; | 仅本合约 | 只能在定义它的合约的函数中使用。外部和继承合约都无法读取（除非通过本合约提供的公共函数）。
internal | uint internal baseValue; | 本合约和继承合约 | 与 private 类似，但可以被继承该合约的子合约访问。



2. 函数 (Functions) 的可见性
函数有所有四个可见性选项：

A. public (最开放)
访问： 任何地址、任何合约、本合约内部、继承合约内部。

用途： 任何需要对外界开放的交互点，如代币转账、购买咖啡等。
```
function buyCoffee(...) public {
    // 任何人都可以调用
}
```

B. private (最严格)
访问： 仅本合约内部。

用途： 封装合约的内部逻辑或敏感操作。

```
function _calculateFee(uint amount) private returns (uint) {
    // 只能在当前合约的其他函数中被调用
}
```
C. internal (继承友好)
访问： 本合约内部和所有继承合约内部。

用途： 用于在父子合约之间共享逻辑。它不能被外部账户直接调用。

```
function _updateBalance(address user, uint amount) internal {
    // 可被任何继承合约调用，但外部不行
}
```

D. external (外部调用专用)
访问： 仅限外部交易或来自其他合约的调用。

限制： 不能在合约内部直接调用，除非使用 this.functionName()，但这会产生额外的 Gas 费用（因为它创建了一个新的外部调用）。

用途： 用于接收大量数组或结构体作为参数的函数，因为 external 函数的参数数据存储在 calldata 中，通常比 public 函数的 memory 更节省 Gas。
```
function largeDataTransfer(uint[] calldata data) external {
    // 只能被外部调用
}
```

**总结与安全建议**
默认值： 状态变量默认为 internal (如果你不写，但为了清晰，最好写上)。函数默认为 public（在 Solidity 0.6.0+ 版本之前，现在建议显式声明）。

安全原则： 除非确实需要外部访问，否则始终使用最严格的可见性。对于内部逻辑，优先使用 internal 或 private，以减少合约的攻击面。


## constructor

构造函数（Constructor），它只在合约**部署（Deployment）**时执行一次。
这行代码的核心作用是确立合约的所有权。

```
constructor() {
    owner = payable(msg.sender);
}
```

3. msg.sender
含义： 这是一个全局变量，在任何交易或外部函数调用中，它代表发起该操作的地址。

在构造函数中的含义： 当合约正在被部署时，msg.sender 就是发起部署交易的外部账户地址。

这条语句的作用是 将合约的 owner 变量永久设置为部署此合约的地址。


## 存储位置

在 Solidity 中，引用类型（如 string 或数组）必须指定存储位置，它们有三种选择：**storage (永久存储)**、**memory (临时内存) 和 calldata (交易输入数据)**。


### calldata
使用 calldata 确保了当外部用户调用 buyCoffee 函数时，他们传入的名字和消息数据不会被复制到 EVM 的内存中，而是直接从交易输入中读取，使这次函数调用更高效、更便宜。

## function
定义：function name (
    string calldata _name,
    string calldata _message
) public view return（）
name
parameters
public
view
return
returns (Memo[] memory) 

example:
```
    // 6. 读取所有留言的函数
    function getMemos() public view returns (Memo[] memory) {
        return memos;
    }
```

## require

ddd

## 提款
Solidity 中处理 **ETH 提款（Withdrawal）**时最推荐、最安全的方式。

```
    // 5. 提款函数：允许 owner 提取合约中的所有 ETH
    function withdrawTips() public {
        // 确保只有合约的 owner 可以调用
        require(msg.sender == owner, "Only the owner can withdraw.");
        

        // 使用 call 方法发送所有 ETH，这是推荐的提款方式
        (bool success, ) = owner.call{value: address(this).balance}("");
        require(success, "Withdrawal failed.");
    }
```

这段代码的作用是：安全地将合约地址中存储的所有 ETH 转移给合约的 owner。

1. owner.call{...}("")
这是核心的 ETH 转移机制，使用了底层的 call 函数。

owner.call: 这是一个对 owner 地址的**低级（Low-level）**外部调用。它是最灵活、也是最推荐的 ETH 转移方法之一。

{value: address(this).balance}: 这是 call 函数的特殊配置：

address(this): 代表当前智能合约的地址。

.balance: 这是一个全局属性，返回当前合约地址中存储的 ETH 总量。

value: ...: 这告诉 call 函数，这次调用需要附带指定数量的 ETH。这里，它附带了合约中所有的 ETH。

(""): 这是 call 函数的数据负载（Payload）。传入空字符串（或空字节 ""）表示这次调用只是一个简单的 ETH 转移，而不是尝试调用 owner 地址上的任何特定函数。

2. (bool success, ) = ...
call 函数的返回值是一个包含两个元素的元组：

bool success: 表示外部调用是否成功执行。如果调用成功，无论是否发送 ETH，它都返回 true；如果调用失败（例如 Gas 不足或接收方合约 revert），则返回 false。

( , ): 第二个返回值是返回数据（data returned），通常我们不关心简单 ETH 转移的返回数据，因此使用空逗号 ( , ) 来忽略它。

3. require(success, "Withdrawal failed.");
含义： 这是一个关键的安全检查。它检查 call 函数是否返回了 true。

作用： 如果调用失败（success 为 false），交易将立即回滚（revert），并抛出错误信息 "Withdrawal failed."。这确保了如果 ETH 转移因任何原因失败，合约的状态不会被错误地更新，ETH 仍然安全地留在合约中。

🚀 为什么它是推荐的提款方式？
call 方法取代了传统的 transfer() 和 send()，主要因为它能避免一个著名的安全问题：Gas 限制（Gas Limit）。


方法 | 特点 | 安全性/风险
-- | -- | --
transfer() | 简单易用。 | 不安全！ 它限制了接收合约的执行 Gas 为 2300 Gas。如果接收方是一个复杂的合约，它可能需要更多的 Gas 来处理接收到的 ETH（例如，触发 Fallback 函数）。如果 Gas 不足，交易会失败。
send() | 类似于 transfer()，但如果失败不会自动回滚。 | 不安全！ 同样存在 2300 Gas 的限制。
call{value: ...}("") | 低级调用，灵活。 | 推荐！ 它会转发所有剩余的 Gas（或默认 $63$ 分之 $64$），避免了 2300 Gas 的硬性限制。这是防止因 Gas 不足而导致提款失败的最佳实践。

