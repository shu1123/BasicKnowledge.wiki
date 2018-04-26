## 1.git --version  获取git版本
## 2.find . 查找该目录下文件
    find 文件目录  查找目录下的文件
## 3.git提交概念
   git的一次提交包括两个过程：暂存变更和提交变更

   方便起见：添加和删除文件时，git允许把两步合成一步
   
   git commit  index.html
  
   移动和删除文件，至少需要两步：
 
   git rm index.html

   git commit
## 4.添加内容

    echo "NEW DATA" >data  添加NEW DATA字符串到data文件，如果data文件不存在就创建一个data文件
## 5. git ls-files --stage
100755 774ad7694d59561775d250c04be2668ff25de1e2 0       data
100755 e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 0       .gitignore

774ad7694d59561775d250c04be2668ff25de1e2是.git/objects文件下的文件，前两个字符用来当做文件夹名（举例：77），里面存储的是变化的文件

## 5..git/objects

  查看一个文件在对象库中的索引：git hash-object 文件名

举例：
对data文件进行修改，并且不进行git add操作，然后执行

git hash-object data

774ad7694d59561775d250c04be2668ff25d0000

发现生成了一个新的hash数列，这个数列与上一个索引objects中的并不一样，如果才能将索引objects的数列更新到版本呢（即是774ad7694d59561775d250c04be2668ff25d0000）

方法：执行git add 之后就会更新索引了

git add data

git ls-files --stage

结果更新到最新版本

## 6.使用git rm
删除是同是从索引目录和工作目录中删除一个文件

举例：

echo "ERROR DATA" > oops   错误添加一个文件

git rm oops  直接删除（会失败，因为还没有添加到索引目录中，此时只能使用linux命令rm oops）

fatal :pathspec 'oops' did not match any files

git add oops  添加oops到暂存区

git rm --cached oops  删除oops文件  （rm对于没有添加到版本库和索引库中的文件是不起作用的）

这里只是将索引中的文件进行了删除，没有删除工作目录中的文件，只是将文件放入了为追踪的状态

huawei@WUH1000059703:~/gitDirTest/tmp$ git status
 
         On branch master

         Initial commit

         Changes to be committed:
        (use "git rm --cached <file>..." to unstage)

     new file:   data

     Untracked files:
    (use "git add <file>..." to include in what will be committed)

       oops

git commit -m "Add some files"   此时执行commit命令就只是添加了data文件

要想添加oops，重新执行git add 和git commit就行了

如果发现添加错误，在commit之后还可以执行git rm oops来删除oops

git rm oops  删除了索引和工作目录中的oops

可以通过git status查看删除日志

### 如果在删除了之后仍旧想保留oops

git checkout HEAD -- oops   版本控制恢复旧版本   -- 和oops之间有空格

## 7.重命名
将oops重命名为newOops
mv oops newOops




