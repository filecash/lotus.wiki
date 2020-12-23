### 加锁版lotus分支
https://github.com/filecash/lotus/commits/filecash/v0.9.0-lock

### 加锁版lotus_builder分支
https://github.com/filecash/lotus_builder/tree/filecash/v0.9.0-lock

### 加锁版lotus启动流程
- 1.手动设置初始密码（密码强度：数字+字母组合，如：321423u9y8d2fwfl），成功会生成$LOTUS_PATH/keystore/passwd文件。
```
lotus daemon --setup-passwd
```
- 2.再次启动不需要--setup-passwd
```
lotus daemon
```
- 3.钱包锁定
```
lotus wallet lock
```
- 4.钱包解锁(解锁后会一直处于解锁状态)
```
lotus wallet unlock --passwd <password>
```
- 5.钱包锁定状态查询
```
lotus wallet islock
```
- 6.钱包更改密码
```
lotus wallet changepasswd --passwd <password>
```
- 7.导出私钥需要输入密码
```
lotus wallet export --passwd <password> ...
```
- 8.转账交易需要输入密码
```
lotus send --passwd <password> ...
```

### 加锁版lotus操作说明
- 设置初始密码前存在的钱包，是普通模式，无限制。
- 设置初始密码后导入的钱包，是加密模式，需要处于解锁状态消息才能上链。
- lotus节点处于解锁状态，转账交易和导出私钥也必须输入密码。
- lotus节点处于锁定状态，新建钱包/导出私钥操作会提示 ERROR: Wallet is lock, 钱包解锁后方可正常使用。
