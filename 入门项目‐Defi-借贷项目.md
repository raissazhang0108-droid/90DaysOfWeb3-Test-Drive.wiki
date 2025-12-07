简化版（借贷 + 固定价格 + 前端），核心功能包含：合约、Hardhat 脚本、最简单的测试，以及一个能在浏览器与 Metamask 交互的前端（仅实现 connect / deposit / borrow / repay / withdraw 的最小流程）。合约里使用固定（硬编码）价格，所以不用 oracle，也方便教学与本地运行。

操作步骤：

代码地址

代码部署

部署成功后的结果：
```
DY3034LX9J:lending-demo bytedance$ npx hardhat run scripts/deploy.ts --network localhost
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











