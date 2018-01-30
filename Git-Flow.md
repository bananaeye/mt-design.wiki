# workflow

此规范仅针对现行团队状况, 欢迎进行迭代升级

- 采用git flow作为分支管理的标准工作流 
- 使用pull request工具兼顾对话机制



## 日常开发实践

- **master**, 此版本标识线上运行的最稳定版本
- **[yourname]** , 每个dev包含一个对应名字的分支用于推进story ,每完成一个story, 提交一个pull request(简称PR)
- **dev** , 合并经测试的pull request, 此版本标识当前最新的可用版本



## hotfix 实践

### 前

1. 接受需求
2. 将需求反馈给开发,测试的`owner`
3. 风险估算, 判断是否进行`hotfix`
4. 确认当前线上版本是否有对应的发行版`tag`

### 中

1. 将正在开发的分支提交到个人分支, 切换到`master` 

>   [master,youname,dev]


2. 在`master`上新增`hotfix branch`,进行开发 

>   [master,hotfix-xxxx,yourname,dev]

3. 开发完成后提交`PR` 

>   [master,hotfix-xxxx,yourname,dev,PR-xxxx]

4. `PR`测试不通过, 修改代码提交`commit` , 更新`PR `

>   [master,hotfix-xxxx,yourname,dev,PR-xxxx]

5. `PR`测试通过, 通过`PR`请求, 合并到`master`, 

>   [master(new),hotfix-xxxx,yourname,dev]

6. 打好`tag`发布

注:此处默认`hotfix`小改动, 如果需要多人协作的大改动, 需先建立公用的`hotfix`分支,进行各个fix的合并

### 后

1.上线 一段时间(*) , 确认`hotfix`无问题

2.提交`PR`, 将 `hotfix-xxx` 合并到`dev`分支 

>   [master(new),hotfix-xxxx,yourname,dev(new),PR]

3.将 `hotfix`或`dev`分支 合并到`个人分支` 

>   [master(new),hotfix-xxxx,yourname(new),dev(new)]

4.删除临时分支s

>   [master(new),yourname(new),dev(new)]



## 参考

http://www.ruanyifeng.com/blog/2015/12/git-workflow.html

## 关于PR 

Pull Request既是一个通知，让别人注意到你的请求，又是一种对话机制，大家一起评审和讨论你的代码。

对话过程中，你还可以不断提交代码。

我们引入PR, 是由story推动开发\测试的基础, 后续理想QA应只关注PR和Issues