# github link
https://github.com/alchemyplatform/RTW3-Week2-BuyMeACoffee-Website?tab=readme-ov-file


cat > /mnt/user-data/outputs/BuyMeACoffee-Sepolia-Complete-Tutorial.md << 'EOF'
# BuyMeACoffee 合约 + Next.js 前端部署到 Sepolia 测试网完整教程

## 📋 项目概述

本教程涵盖：
- 开发 BuyMeACoffee 智能合约
- 部署合约到 Sepolia 测试网
- 搭建 Next.js 前端应用
- 与合约进行交互

---

## 第一部分：智能合约开发与部署

### 1. 环境准备

#### 1.1 安装必要工具

```bash
# 安装 Node.js (v16+ 推荐)
# 访问 https://nodejs.org/ 下载

# 初始化 Hardhat 项目
mkdir BuyMeACoffee
cd BuyMeACoffee
npm init -y
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox dotenv
npx hardhat --init

# 选择 "Create a JavaScript project" 并接受默认设置
```

#### 1.2 安装依赖

```bash
npm install --save-dev hardhat @nomiclabs/hardhat-waffle ethereum-waffle chai @nomiclabs/hardhat-ethers ethers dotenv @openzeppelin/contracts
```

#### 1.3 配置环境变量

创建 `.env` 文件：
 touch  .env
```env
# Sepolia RPC URL
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_INFURA_KEY

# 你的私钥 (从 MetaMask 导出)
PRIVATE_KEY=your_private_key_here

# Etherscan API Key (用于验证合约)
ETHERSCAN_API_KEY=your_etherscan_key_here
```

**获取这些密钥：**
- Infura: https://infura.io (免费注册获取 API Key)
- MetaMask: 钱包设置 → 导出私钥
- Etherscan: https://etherscan.io (Sepolia 使用 sepolia.etherscan.io)

### 2. 编写智能合约

创建 `contracts/BuyMeACoffee.sol`：

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract BuyMeACoffee {
    // 存储 memo 结构体
    struct Memo {
        address from;
        uint256 timestamp;
        string name;
        string message;
        uint256 amount;
    }

    // 存储所有 memo 的数组
    Memo[] memos;

    // 合约所有者
    address payable owner;

    // 新 memo 事件
    event NewMemo(
        address indexed from,
        uint256 timestamp,
        string name,
        string message,
        uint256 amount
    );

    constructor() {
        owner = payable(msg.sender);
    }

    /**
     * @dev 购买一杯咖啡并留言
     * @param _name 赞助者名字
     * @param _message 赞助者留言
     */
    function buyCoffee(string memory _name, string memory _message) public payable {
        require(msg.value > 0, "Minimum amount required: 0.001 ETH");

        memos.push(Memo(
            msg.sender,
            block.timestamp,
            _name,
            _message,
            msg.value
        ));

        emit NewMemo(msg.sender, block.timestamp, _name, _message, msg.value);
    }

    /**
     * @dev 获取所有 memo
     */
    function getMemos() public view returns (Memo[] memory) {
        return memos;
    }

    /**
     * @dev 获取合约余额
     */
    function getBalance() public view returns (uint256) {
        return address(this).balance;
    }

    /**
     * @dev 提取合约中的资金 (仅所有者)
     */
    function withdrawTips() public {
        require(owner.send(address(this).balance));
    }

    /**
     * @dev 提取指定数量的资金 (仅所有者)
     */
    function withdrawAmount(uint256 amount) public {
        require(msg.sender == owner, "Only owner can withdraw");
        require(amount <= address(this).balance, "Insufficient balance");
        owner.transfer(amount);
    }
}
```

### 3. 编写合约测试

创建 `test/BuyMeACoffee.test.js`：

```javascript
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("BuyMeACoffee", function () {
    let buyMeACoffee;
    let owner;
    let addr1;
    let addr2;

    beforeEach(async function () {
        [owner, addr1, addr2] = await ethers.getSigners();

        const BuyMeACoffee = await ethers.getContractFactory("BuyMeACoffee");
        buyMeACoffee = await BuyMeACoffee.deploy();
        await buyMeACoffee.deployed();
    });

    it("Should allow buying coffee", async function () {
        const amount = ethers.utils.parseEther("0.001");
        
        await buyMeACoffee.connect(addr1).buyCoffee(
            "Alice",
            "Great work!",
            { value: amount }
        );

        const memos = await buyMeACoffee.getMemos();
        expect(memos.length).to.equal(1);
        expect(memos[0].name).to.equal("Alice");
        expect(memos[0].message).to.equal("Great work!");
    });

    it("Should track balance correctly", async function () {
        const amount = ethers.utils.parseEther("0.001");
        
        await buyMeACoffee.connect(addr1).buyCoffee(
            "Alice",
            "Thanks!",
            { value: amount }
        );

        const balance = await buyMeACoffee.getBalance();
        expect(balance).to.equal(amount);
    });

    it("Should only allow owner to withdraw", async function () {
        const amount = ethers.utils.parseEther("0.001");
        
        await buyMeACoffee.connect(addr1).buyCoffee(
            "Bob",
            "Nice!",
            { value: amount }
        );

        await expect(
            buyMeACoffee.connect(addr1).withdrawTips()
        ).to.be.revertedWith("Only owner can withdraw");

        await buyMeACoffee.connect(owner).withdrawTips();
    });

    it("Should reject zero value transactions", async function () {
        await expect(
            buyMeACoffee.buyCoffee("Charlie", "Hello", { value: 0 })
        ).to.be.revertedWith("Minimum amount required: 0.001 ETH");
    });
});
```

### 4. 配置 Hardhat

编辑 `hardhat.config.js`：

```javascript
require("@nomicfoundation/hardhat-toolbox");
require("dotenv").config();

module.exports = {
    solidity: "0.8.0",
    networks: {
        sepolia: {
            url: process.env.SEPOLIA_RPC_URL,
            accounts: [process.env.PRIVATE_KEY]
        },
        localhost: {
            url: "http://127.0.0.1:8545"
        }
    },
    etherscan: {
        apiKey: process.env.ETHERSCAN_API_KEY
    }
};
```

### 5. 运行测试

```bash
npx hardhat test
```

### 6. 部署到 Sepolia 测试网

创建 `scripts/deploy.js`：

```javascript
const hre = require("hardhat");

async function main() {
    console.log("部署 BuyMeACoffee 合约...");

    const BuyMeACoffee = await hre.ethers.getContractFactory("BuyMeACoffee");
    const buyMeACoffee = await BuyMeACoffee.deploy();

    await buyMeACoffee.deployed();

    console.log("合约已部署到:", buyMeACoffee.address);
    console.log("\n✅ 部署成功!");
    console.log("合约地址保存在控制台输出中，请妥善保管");
}

main()
    .then(() => process.exit(0))
    .catch((error) => {
        console.error(error);
        process.exit(1);
    });
```

执行部署：

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

**保存输出的合约地址**，后续需要在前端使用。

### 7. 验证合约 (可选)

```bash
npx hardhat verify --network sepolia CONTRACT_ADDRESS
```

---

## 第二部分：Next.js 前端开发

### 1. 创建 Next.js 项目

```bash
npx create-next-app@latest buymeacoffee-frontend
# 选择推荐配置

cd buymeacoffee-frontend
npm install ethers axios
```

### 2. 配置环境变量

创建 `.env.local`：

```env
NEXT_PUBLIC_CONTRACT_ADDRESS=0x...  # 你的合约地址
NEXT_PUBLIC_SEPOLIA_RPC=https://sepolia.infura.io/v3/YOUR_INFURA_KEY
```

### 3. 创建合约工具文件

创建 `src/utils/contract.js`：

```javascript
export const BUY_ME_A_COFFEE_ABI = [
    {
        inputs: [
            { name: "_name", type: "string" },
            { name: "_message", type: "string" }
        ],
        name: "buyCoffee",
        outputs: [],
        stateMutability: "payable",
        type: "function"
    },
    {
        inputs: [],
        name: "getMemos",
        outputs: [
            {
                components: [
                    { name: "from", type: "address" },
                    { name: "timestamp", type: "uint256" },
                    { name: "name", type: "string" },
                    { name: "message", type: "string" },
                    { name: "amount", type: "uint256" }
                ],
                type: "tuple[]"
            }
        ],
        stateMutability: "view",
        type: "function"
    },
    {
        inputs: [],
        name: "getBalance",
        outputs: [{ name: "", type: "uint256" }],
        stateMutability: "view",
        type: "function"
    },
    {
        inputs: [],
        name: "withdrawTips",
        outputs: [],
        stateMutability: "nonpayable",
        type: "function"
    }
];

export const CONTRACT_ADDRESS = process.env.NEXT_PUBLIC_CONTRACT_ADDRESS;
```

### 4. 创建自定义 Hook

创建 `src/hooks/useContract.js`：

```javascript
'use client';

import { useState, useCallback } from 'react';
import { ethers } from 'ethers';
import { BUY_ME_A_COFFEE_ABI, CONTRACT_ADDRESS } from '@/utils/contract';

export function useContract() {
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState(null);

    const getProvider = useCallback(() => {
        if (typeof window === 'undefined' || !window.ethereum) {
            throw new Error('MetaMask 未安装');
        }
        return new ethers.providers.Web3Provider(window.ethereum);
    }, []);

    const getSigner = useCallback(async () => {
        const provider = getProvider();
        return provider.getSigner();
    }, [getProvider]);

    const getContract = useCallback(async () => {
        const signer = await getSigner();
        return new ethers.Contract(
            CONTRACT_ADDRESS,
            BUY_ME_A_COFFEE_ABI,
            signer
        );
    }, [getSigner]);

    const buyCoffee = useCallback(async (name, message, amount) => {
        try {
            setLoading(true);
            setError(null);

            const contract = await getContract();
            const amountEth = ethers.utils.parseEther(amount);

            const tx = await contract.buyCoffee(name, message, {
                value: amountEth
            });

            const receipt = await tx.wait();
            return receipt.transactionHash;
        } catch (err) {
            setError(err.message);
            throw err;
        } finally {
            setLoading(false);
        }
    }, [getContract]);

    const getMemos = useCallback(async () => {
        try {
            setError(null);
            const provider = getProvider();
            const contract = new ethers.Contract(
                CONTRACT_ADDRESS,
                BUY_ME_A_COFFEE_ABI,
                provider
            );
            return await contract.getMemos();
        } catch (err) {
            setError(err.message);
            throw err;
        }
    }, [getProvider]);

    const getBalance = useCallback(async () => {
        try {
            setError(null);
            const provider = getProvider();
            const contract = new ethers.Contract(
                CONTRACT_ADDRESS,
                BUY_ME_A_COFFEE_ABI,
                provider
            );
            const balance = await contract.getBalance();
            return ethers.utils.formatEther(balance);
        } catch (err) {
            setError(err.message);
            throw err;
        }
    }, [getProvider]);

    return {
        buyCoffee,
        getMemos,
        getBalance,
        loading,
        error
    };
}
```

### 5. 主页面

编辑 `src/app/page.js`：

```javascript
'use client';

import { useEffect, useState } from 'react';
import { useContract } from '@/hooks/useContract';
import styles from './page.module.css';

export default function Home() {
    const { buyCoffee, getMemos, getBalance, loading, error } = useContract();
    const [memos, setMemos] = useState([]);
    const [balance, setBalance] = useState('0');
    const [isConnected, setIsConnected] = useState(false);
    const [formData, setFormData] = useState({
        name: '',
        message: '',
        amount: '0.001'
    });
    const [txHash, setTxHash] = useState('');

    useEffect(() => {
        checkWalletConnection();
        
        if (typeof window !== 'undefined' && window.ethereum) {
            window.ethereum.on('accountsChanged', checkWalletConnection);
            return () => window.ethereum.removeListener('accountsChanged', checkWalletConnection);
        }
    }, []);

    useEffect(() => {
        if (isConnected) {
            loadData();
            const interval = setInterval(loadData, 5000);
            return () => clearInterval(interval);
        }
    }, [isConnected]);

    const checkWalletConnection = async () => {
        if (typeof window !== 'undefined' && window.ethereum) {
            try {
                const accounts = await window.ethereum.request({ 
                    method: 'eth_accounts' 
                });
                setIsConnected(accounts.length > 0);
            } catch (err) {
                setIsConnected(false);
            }
        }
    };

    const connectWallet = async () => {
        try {
            await window.ethereum.request({
                method: 'eth_requestAccounts'
            });
            setIsConnected(true);
        } catch (err) {
            console.error('连接失败:', err);
        }
    };

    const loadData = async () => {
        try {
            const fetchedMemos = await getMemos();
            setMemos(fetchedMemos);

            const fetchedBalance = await getBalance();
            setBalance(fetchedBalance);
        } catch (err) {
            console.error('加载数据失败:', err);
        }
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        
        if (!formData.name || !formData.message) {
            alert('请填写所有字段');
            return;
        }

        try {
            const hash = await buyCoffee(
                formData.name,
                formData.message,
                formData.amount
            );
            setTxHash(hash);
            setFormData({ name: '', message: '', amount: '0.001' });
            
            setTimeout(loadData, 2000);
        } catch (err) {
            console.error('购买失败:', err);
        }
    };

    const handleChange = (e) => {
        const { name, value } = e.target;
        setFormData(prev => ({
            ...prev,
            [name]: value
        }));
    };

    if (!isConnected) {
        return (
            <div className={styles.connectContainer}>
                <h1>🔐 需要连接钱包</h1>
                <p>请先连接你的 MetaMask 钱包</p>
                <button onClick={connectWallet} className={styles.connectBtn}>
                    连接 MetaMask
                </button>
                <p className={styles.note}>
                    💡 确保你的 MetaMask 已切换到 Sepolia 测试网
                </p>
            </div>
        );
    }

    return (
        <div className={styles.container}>
            <div className={styles.header}>
                <h1>☕ Buy Me A Coffee</h1>
                <p>支持我继续创作</p>
            </div>

            <div className={styles.stats}>
                <div className={styles.statCard}>
                    <h3>合约余额</h3>
                    <p className={styles.balance}>{balance} ETH</p>
                </div>
                <div className={styles.statCard}>
                    <h3>赞助总数</h3>
                    <p className={styles.count}>{memos.length}</p>
                </div>
            </div>

            <form onSubmit={handleSubmit} className={styles.form}>
                <h2>购买一杯咖啡 ☕</h2>

                <div className={styles.formGroup}>
                    <label htmlFor="name">你的名字</label>
                    <input
                        id="name"
                        type="text"
                        name="name"
                        value={formData.name}
                        onChange={handleChange}
                        placeholder="请输入你的名字"
                        required
                    />
                </div>

                <div className={styles.formGroup}>
                    <label htmlFor="message">留言</label>
                    <textarea
                        id="message"
                        name="message"
                        value={formData.message}
                        onChange={handleChange}
                        placeholder="请输入你的留言"
                        rows="4"
                        required
                    />
                </div>

                <div className={styles.formGroup}>
                    <label htmlFor="amount">金额 (ETH)</label>
                    <input
                        id="amount"
                        type="number"
                        name="amount"
                        value={formData.amount}
                        onChange={handleChange}
                        step="0.001"
                        min="0.001"
                        required
                    />
                </div>

                <button
                    type="submit"
                    disabled={loading}
                    className={styles.submitBtn}
                >
                    {loading ? '处理中...' : '支付 & 留言'}
                </button>

                {error && <div className={styles.error}>错误: {error}</div>}
                {txHash && (
                    <div className={styles.success}>
                        ✅ 交易成功!
                        <a
                            href={`https://sepolia.etherscan.io/tx/${txHash}`}
                            target="_blank"
                            rel="noopener noreferrer"
                        >
                            查看交易
                        </a>
                    </div>
                )}
            </form>

            <div className={styles.memosList}>
                <h2>最近的赞助 💝</h2>
                {memos.length === 0 ? (
                    <p className={styles.empty}>暂无赞助，成为第一个吧!</p>
                ) : (
                    <div className={styles.memos}>
                        {memos.map((memo, index) => (
                            <div key={index} className={styles.memo}>
                                <div className={styles.memoHeader}>
                                    <strong>{memo.name}</strong>
                                    <span className={styles.amount}>
                                        {(memo.amount / 1e18).toFixed(3)} ETH
                                    </span>
                                </div>
                                <p>{memo.message}</p>
                                <small>
                                    {memo.from.substring(0, 6)}...{memo.from.substring(38)}
                                    {' • '}
                                    {new Date(memo.timestamp * 1000).toLocaleString()}
                                </small>
                            </div>
                        ))}
                    </div>
                )}
            </div>
        </div>
    );
}
```

### 6. 样式文件

创建 `src/app/page.module.css`：

```css
.connectContainer {
    max-width: 500px;
    margin: 5rem auto;
    padding: 2rem;
    background: white;
    border-radius: 15px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
    text-align: center;
}

.connectContainer h1 {
    color: #2c3e50;
    margin-bottom: 1rem;
}

.connectContainer p {
    color: #7f8c8d;
    margin-bottom: 1.5rem;
}

.connectBtn {
    padding: 1rem 2rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    margin-bottom: 1rem;
}

.connectBtn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
}

.note {
    color: #e74c3c;
}

.container {
    max-width: 900px;
    margin: 0 auto;
    padding: 2rem;
}

.header {
    text-align: center;
    margin-bottom: 2rem;
}

.header h1 {
    font-size: 2.5rem;
    color: white;
}

.header p {
    color: rgba(255, 255, 255, 0.9);
}

.stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1.5rem;
    margin-bottom: 2rem;
}

.statCard {
    background: white;
    padding: 1.5rem;
    border-radius: 10px;
    text-align: center;
}

.statCard h3 {
    color: #7f8c8d;
}

.balance, .count {
    font-size: 2rem;
    font-weight: bold;
    color: #667eea;
}

.form {
    background: white;
    padding: 2rem;
    border-radius: 10px;
    margin-bottom: 2rem;
}

.form h2 {
    color: #2c3e50;
}

.formGroup {
    margin-bottom: 1.5rem;
}

.formGroup label {
    display: block;
    margin-bottom: 0.5rem;
    color: #2c3e50;
    font-weight: 500;
}

.formGroup input,
.formGroup textarea {
    width: 100%;
    padding: 0.75rem;
    border: 1px solid #bdc3c7;
    border-radius: 5px;
    font-size: 1rem;
}

.formGroup input:focus,
.formGroup textarea:focus {
    outline: none;
    border-color: #667eea;
}

.submitBtn {
    width: 100%;
    padding: 0.75rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 5px;
    font-weight: 600;
    cursor: pointer;
}

.submitBtn:disabled {
    opacity: 0.6;
}

.error {
    padding: 1rem;
    background-color: #fadbd8;
    color: #c0392b;
    border-radius: 5px;
    margin-top: 1rem;
}

.success {
    padding: 1rem;
    background-color: #d5f4e6;
    color: #27ae60;
    border-radius: 5px;
    margin-top: 1rem;
}

.success a {
    color: #27ae60;
    text-decoration: underline;
    margin-left: 0.5rem;
}

.memosList {
    background: white;
    padding: 2rem;
    border-radius: 10px;
}

.memosList h2 {
    color: #2c3e50;
}

.empty {
    color: #7f8c8d;
    text-align: center;
    padding: 2rem;
}

.memos {
    display: grid;
    gap: 1rem;
}

.memo {
    padding: 1.5rem;
    background: #f8f9fa;
    border-left: 4px solid #667eea;
    border-radius: 5px;
}

.memoHeader {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.5rem;
}

.memoHeader strong {
    color: #2c3e50;
}

.amount {
    background: #667eea;
    color: white;
    padding: 0.25rem 0.75rem;
    border-radius: 20px;
    font-size: 0.9rem;
}

.memo p {
    color: #555;
    margin: 0.5rem 0 1rem 0;
}

.memo small {
    color: #7f8c8d;
}

@media (max-width: 600px) {
    .header h1 {
        font-size: 1.8rem;
    }

    .memoHeader {
        flex-direction: column;
        align-items: flex-start;
    }
}
```

### 7. 部署到 Vercel

```bash
git init
git add .
git commit -m "Initial commit"
npm i -g vercel
vercel
```

---

## 第三部分：测试网络准备

### 获取 Sepolia 测试网 ETH

访问以下水龙头之一：
- https://www.infura.io/faucet/sepolia
- https://sepolia-faucet.pk910.de/
- https://www.alchemy.com/faucets/ethereum-sepolia

### 配置 MetaMask

1. 打开 MetaMask
2. 点击网络选择器
3. 添加自定义网络：
   - 网络名称: Sepolia
   - RPC URL: https://sepolia.infura.io/v3/YOUR_INFURA_KEY
   - 链 ID: 11155111
   - 货币: ETH
   - 浏览器: https://sepolia.etherscan.io

---

## 常见问题

**Q: 交易失败 - 余额不足**
A: 从水龙头获取更多测试网 ETH

**Q: MetaMask 不连接**
A: 确保已安装浏览器扩展，刷新页面

**Q: 合约函数调用错误**
A: 检查 ABI、合约地址、网络设置

**Q: CORS 错误**
A: 使用 localhost 而不是 file://

---

希望这个教程对你有帮助！祝你部署成功！☕ 🚀
EOF
Output
exit code 0

