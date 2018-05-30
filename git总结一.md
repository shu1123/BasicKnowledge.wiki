### 1、下载仓库
     repo init -u ssh://****/platform/manifest.git -b 分支名  --no-repo-verify --repo-branch=stable
### 2、下载单仓
    执行完1之后再执行repo sync 单仓路径
### 3、编译
    1、source build/envsetup.sh
     lunch 选 21  . sp7731g_1h10_hd_native-userdebug

    1/source build/envsetup.sh

     2/lunch

     2/make StartupGuide

     3/mmma build/tools/zipalign

     4/make StartupGuide -j8 

     5/mm -B

     ./build_system.sh generic_a15 buildtype=release variant=user update_api=yes StartupGuide
### 4、git命令
重要文件目录：
.ssh/id_rsa.pub
.gitconfig


查找命令：
grep WizardCallback . -nr
grep magazine_fyuse_service_policy_message . -nr  
find -name "*.xml" | xargs grep "printspooler_services_declaration_title

grep -nr "**"

sgrep "aa"必须在执行source build/envsetup.sh编译之后才能使用

首先更新代码：
git clean -d -f && git reset --hard HEAD && repo sync . -c

git pull .


创建分支
repo start ** --all   **代表分支名
创建分支
repo start ysh .


git add . -A

git commit .提交

注意添加ctrl + o 保存修改

git commit . --amend补充提交

repo upload .上库

git reset --hard HEAD^回到上一版本

git pull  取回远程主机某个分支的更新
git push origin HEAD:refs/for/EMUI5.1   EMUI5代码分支名（.git下面的config文件）
		[branch "EMUI5.0_B200_Release"]   "EMUI5.0_B200_Release"就是代码分支名
		remote = origin
		merge = refs/heads/EMUI5.0_B200_Release

$repo sync . -c 



合并代码：
git merge master BTV


如果上库失败尝试
git push origin HEAD:refs/for/hw/wh/cust/pad/common

refs/for/hw/wh/cust/pad/common代表分支名
分支名路径：
一般情况下在.repo/manifest.xml
<default remote="origin" revision="hw/wh/cust/pad/mirror" />


查找字符串：
sgrep "UserImprovementPlanPage"

repo forall -c "git clean -f -d" && repo forall -c "git reset --hard HEAD" && repo sync -c

1.首先更新代码：
	repo sync .
2.创建分支
	repo start ysh .
	git创建分支：
		git branch 分支名
		git checkout 分支名
3.查看所在分支状态和修改内容
	git branch 
	git status .
	git diff .
4.提交代码
	git add .
	git commit .
5.上库
	repo upload .
	回退：在上库连接中进行abandon回退，然后git reset --hard HEAD^或是git reset --hard HEAD~3（回退三次）并且在之后执行repo sync .更新
	
	git push origin HEAD:refs/for/EMUI5.0_B200_Release   EMUI5.0_B200_Release代码分支名（.git下面的config文件）
		[branch "EMUI5.0_B200_Release"]   "EMUI5.0_B200_Release"就是代码分支名
		remote = origin
		merge = refs/heads/EMUI5.0_B200_Release
	
[huawei@WUH1000085193 common_cust]$repo sync Products/Beethoven更新某一个仓

=================================================================================================================

linux常用命令
vi、vim
:q  退出
:q! 退出不保存
:wq! 退出保存
:nu number   跳转到指定行
/string  搜索string   --->  n  下个匹配  shift+n 上个

=======================================================================================================================
查看版本号：
vmp查找版本号，然后open中查找manifest.xml