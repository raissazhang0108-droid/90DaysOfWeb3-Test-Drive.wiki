# 简化版（借贷 + 固定价格 + 前端）
核心功能包含：合约、Hardhat 脚本、最简单的测试，以及一个能在浏览器与 Metamask 交互的前端（仅实现 connect / deposit / borrow / repay / withdraw 的最小流程）。合约里使用固定（硬编码）价格，所以不用 oracle，方便本地运行。

操作步骤：

代码地址

代码部署

clone代码到本地
创建目录
```
mkdir lending-demo
cd lending-demo
```
创建 hardhat项目
```
npm init -y
npx hardhat —init
npx hardhat compile
```


在一个终端启动本地节点：
```
NODE_TLS_REJECT_UNAUTHORIZED=0 npx hardhat compile
NODE_TLS_REJECT_UNAUTHORIZED=0 npx hardhat node
```

会生成20个测试账户

在另一个终端用 deploy 脚本部署到本地 node：
```
npx hardhat run scripts/deploy.ts --network localhost
```

部署成功后的结果：
```
DY3034LX9J:lending-demo aaa$ npx hardhat run scripts/deploy.ts --network localhost
Deploying by: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
Collateral mock: 0x5FbDB2315678afecb367f032d93F642f64180aa3
Loan mock: 0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512
Pool (SimpleLending): 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0

--- Minting tokens ---
✅ Minted 10,000 COLL to 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
✅ Minted 10,000 LOAN to 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
✅ Minted 1,000,000 LOAN to Pool (for borrowing)

--- Balances ---
User Collateral: 10000.0 COLL
User Loan: 10000.0 LOAN
Pool Loan: 1000000.0 LOAN

--- Price Info ---
Collateral Price: $2000.0
Loan Price: $1.0
Collateral Factor: 75%

✅ Done! Ready to use.
```

保存我们的部署信息到 文件，
Collateral mock
Loan mock
Pool 
会自动在前端进行加载（否则需要人工填写）




## 核心测试流程：
### Deposit
1.连接钱包
2.输入金额，比如10
3.点击“Deposit”
4.查看测试结果
期望结果：
1.测试用户的账户中Collateral (COLL)少了10
2.Pool账户中Collateral (COLL)多了10
截图：
<img width="300" alt="image" src="https://github.com/user-attachments/assets/319243a3-4f87-4dad-9fb1-aaca1613f757" />

# 功能测试
### Borrow
1.连接钱包
2.输入金额，比如100
3.点击“Borrow”
4.查看测试结果
期望结果：
1.测试用户的账户中Loan Token (LOAN)多了100
2.Pool账户中Loan Token (LOAN)少了100
截图：
<img width="300"  alt="image" src="https://github.com/user-attachments/assets/69e27a7d-d859-44e5-b200-34ef9086d14b" />


### Repay
1.连接钱包
2.输入金额，比如100
3.点击“Replay”
4.查看测试结果
期望结果：
1.测试用户的账户中Loan Token (LOAN)少了100
2.Pool账户中Loan Token (LOAN)多了100

<img width="300" alt="image" src="https://github.com/user-attachments/assets/107d1b94-f8c2-4127-b13e-003016e69103" />


### Withdrawn
1.连接钱包
2.输入金额，比如1
3.点击“Withdrawn”
4.查看测试结果

期望结果：
1.测试用户的账户中Collateral (COLL)多了1
2.Pool账户中Collateral (COLL)少了1
<img width="300" alt="image" src="https://github.com/user-attachments/assets/14547b99-bdbf-4cd6-9c54-3f96db30b698" />



前端调用链路：
index.html--->src/main.tsx--->src/App.tsx--->components/LendingUI











