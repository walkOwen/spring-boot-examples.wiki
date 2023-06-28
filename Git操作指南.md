一、Git安装

二、Git初始化配置
1、配置用户名（ywx1133676）
git config --global user.name "域名"

2、配置邮箱（yuangchangwen@h-partners.com）
配置邮件：    git config --global user.email "邮箱@huawei.com"

3、检查配置
git config -l

4、生成公钥：    
ssh-keygen -t rsa -C "[邮箱@huawei.com](mailto:%E9%82%AE%E7%AE%B1@huawei.com)"，如 ssh-keygen -t rsa -C yuangchangwen@h-partners.com

注意：

    输入命令的“C”要大写；

    响应的第二行为输入密钥保存位置，不输可以直接回车（按括号里的位置默认保存）；

    第三、四行为输入密码与确认密码，此密码为提交与克隆代码使用，可不输直接回车；





三、CodeHub平台日常使用
1、添加Git公钥
（1）打开上一个步骤生成的公钥
    公钥路径C:\Users\个人域帐号\.ssh ， id_rsa.pub文件

（2）添加SSH公钥
    复制公钥内容添加到CodeHub平台如下图设置



2、Fork个人仓库


3、从 个人Fork仓 发起合入到 远程仓（Fork模式本地操作）
CodeHub不支持代码直接提交到远程仓，首先需要将本地项目提交更新到个人fork仓，再从fork仓发起合入请求到远程仓；
•1、git clone fork库代码
•2+3、本地修改代码
•4+5+6、同步主库代码（为了减少代码冲突）
  git remote add main “……”
  git fetch main -v
  git pull main master --rebase
•7+8+9+10、提交代码并推送到fork库
  git status
  git add . 

  git commit -m ‘提交信息’

  git push origin 开发分支

•11、在网页中新建合并请求发MR（从fork库分支->主库分支）


（1）新建合并请求

（2）选择发起的Fork仓源分支，以及需合并到的目标分支

（3）输入合入信息
        标题（必填）
        描述（必填）
        合并人、评审人、关联E2E单号等（选填，本人合并人默认：赵献炜，关联E2E单号默认：US-20211012214945-756145202）


4、更新个人Fork仓库（停用，可直接用命令更新）
（1）打开[个人Fork项目源码库](https://codehub-y.huawei.com/yWX1133676/TestCase/files?ref=master)——》合并请求——》新建

（2）选择 远程仓库（源分支）与 个人Fork仓库（目标分支）

（3）填写必填内容： 标题、描述（自动带出的）

四、Fork个人仓要更新master代码
可以用命令行或可视化界面实现：
1、命令行方式
Ø  打开git命令行工具，进入项目本地路径；

Ø  添加原项目地址，使用命令：git remote add masterbm git@rnd-isourceb.huawei.com:Mobile-Money/Business.git 可以添加远端仓库地址，其中masterbm为新的远端仓库的别名

Ø  执行git fetch masterbm 命令，检出 masterbm以及各自的更新；

Ø  切换fork分支到主干：git checkout master；

Ø  合并fork分支与原项目保持同步，命令：git merge masterbm/master；

Ø  合并后，如果有冲突，解决后执行命令：git push 将本地分支的修改推送到远端fork的项目；



1、添加设置远程master目标（microloanmaster\）
    git remote add upstream “远程源Master项目链接”
2、执行更新
    git fetch upstream
            git merge upstream/master
     git push
2、界面方式
Ø  在个人分支代码目录鼠标右键-> TortoiseGit -> Pull




Ø  在新窗口选择’Arbitrary URL，输入远端主仓库的git地址，Remote Branch 输入是master基线或分支名称（默认是master），点击OK就可以更新相应的代码，更新完成先本地提交，再push到个人仓库，最后发起MR合入；更新时如果报错，请查看具体要求报错信息，一般都是本地文件修改有冲突，解决冲突后再重新更新



五、Git常用命令
1、配置 git config
git config --global user.name "域名"
git config --global user.email "邮箱@huawei.com"
git config -l

2、复制 git clone 
（1）SSH协议（需配置SSHkey）
git clone [ssh://git@codehub-dg-y.huawei.com:2222/test_1209/project_111.git](http://ssh//git@codehub-dg-y.huawei.com:2222/test_1209/project_111.git)


（2）HTTPS协议（用域账户名密码）
git clone https://codehub-dg-y.huawei.com/test_1209/project_111.git

3、添加 git add
可反复多次使用，添加多个文件；
$ git add file1.txt 
4、提交 git commit 
-m参数是输入提交信息的；
-a 参数是可以把还没有执行add命令的修改一起提交；
-s参数是在git log 的时候会多展示 signed-off-by行。
git commit -s -m “add demo file”
git commit -a -m ‘提交信息’

5、查看状态 git status
要随时掌握工作区的状态
$ git status
6、查看修改 git diff
如果git status告诉你有文件被修改过，用git diff可以查看修改内容。
$ git diff readme.txt 
7、查看日志 git log
命令显示从最近到最远的提交日志

如果嫌输出信息太多，看得眼花缭乱的，可以试试加上--pretty=oneline参数：

$ git log --pretty=oneline
8、版本回退 git reset
用HEAD表示当前版本，上一个版本就是HEAD^，上上一个版本就是HEAD^^，往上100个版本写成HEAD~100。
--hard参数

$ git reset --hard HEAD^ 回退到上一个版本
$ git reset --hard commit_id 回退到指定版本号
9、查看文件内容 cat
$ cat readme.txt
10、查看历史命令 git reflog
查看命令历史，以便确定要回到未来的哪个版本
$ git reflog
11、撤销修改 git checkout
（1）只修改了工作区某个文件的内容，想直接丢弃工作区的修改时，用命令git checkout -- file。

（2）不但改乱了工作区某个文件的内容还添加到了暂存区时，想丢弃修改分两步，第一步用命令git reset HEAD <file>回到（1），第二步（1）操作。

12、提取更新 git fetch
git fetch origin -v -a

git reset  origin/master

git rebase origin/master

git merge orgin/master


14、合并代码 git merge 

git restore

git pull

git pull origin master



8、本地提交代码git commit 
git add src/java/demo.java

git commit -s -m “add demo file”

git push origin 分支名（origin是本地默认远端，可以设置remote实现向不同远端库推送）


9、git push



10、一些Git常用命令：
git clone
git status
git fetch --all
git reset --hard origin/master
git pull
git remote add upstream
git remote -v


六、常见问题：
1、MR相关
  （1） [合并](http://12345.huawei.com/unidesk/portal/)[请求流水线门禁未](http://12345.huawei.com/unidesk/portal/)[通过](http://12345.huawei.com/unidesk/portal/)

  （2） [MR](http://12345.huawei.com/unidesk/portal/)[提示：未关联](http://12345.huawei.com/unidesk/portal/)[E2E](http://12345.huawei.com/unidesk/portal/)[单号](http://12345.huawei.com/unidesk/portal/)

  （3） [关联](http://12345.huawei.com/unidesk/portal/)[E2E](http://12345.huawei.com/unidesk/portal/)[单号时报错](http://12345.huawei.com/unidesk/portal/)

  （4） [E2E](http://12345.huawei.com/unidesk/portal/)[关联单号有问题，想删除却又删除不掉](http://12345.huawei.com/unidesk/portal/)

2、提交相关
 （1） [代码冲突解决](http://12345.huawei.com/unidesk/portal/)

 （2） [回退](http://12345.huawei.com/unidesk/portal/)[某次提交后的所有提交](http://12345.huawei.com/unidesk/portal/)[记录](http://12345.huawei.com/unidesk/portal/)

 （3） [如何](http://12345.huawei.com/unidesk/portal/)[从主库同步代码到个人](http://12345.huawei.com/unidesk/portal/)[fork](http://12345.huawei.com/unidesk/portal/)[出来的派生库](http://12345.huawei.com/unidesk/portal/)

 （4） [主](http://12345.huawei.com/unidesk/portal/)[库上创建了新分支，如何同步到](http://12345.huawei.com/unidesk/portal/)[fork](http://12345.huawei.com/unidesk/portal/)[库上](http://12345.huawei.com/unidesk/portal/)

 （5） [如何](http://12345.huawei.com/unidesk/portal/)[修改历史提交信息](http://12345.huawei.com/unidesk/portal/)

3、其他
 （1） [获取](http://12345.huawei.com/unidesk/portal/)[用户信息失败或](http://12345.huawei.com/unidesk/portal/)[F12](http://12345.huawei.com/unidesk/portal/)[报错](http://12345.huawei.com/unidesk/portal/)[account has been blocked](http://12345.huawei.com/unidesk/portal/) 





Q：输入git add readme.txt，得到错误：fatal: not a git repository (or any of the parent directories)。

A：Git命令必须在Git仓库目录内执行（git init除外），在仓库目录外执行是没有意义的。

Q：输入git add readme.txt，得到错误fatal: pathspec 'readme.txt' did not match any files。

A：添加某个文件时，该文件必须在当前目录下存在，用ls或者dir命令查看当前目录的文件，看看文件是否存在，或者是否写错了文件名。