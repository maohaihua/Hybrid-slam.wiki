nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit$ git clone  http://10.15.4.103/robot_software_team/ros_demo.git
Cloning into 'ros_demo'...
Username for 'http://10.15.4.103':  
Password for 'http://maohaihua@10.15.4.103': 
remote: Counting objects: 3, done.
remote: Total 3 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (3/3), done.
Checking connectivity... done.
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit$ cd ros_demo/
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ ls
README
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master

nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git checkout -b dev
Switched to a new branch 'dev'

git status
On branch dev
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   README

no changes added to commit (use "git add" and/or "git commit -a")
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git push origin dev:dev
Username for 'http://10.15.4.103': maohaihua
Password for 'http://maohaihua@10.15.4.103': 
Total 0 (delta 0), reused 0 (delta 0)
remote: 
remote: To create a merge request for dev, visit:
remote:   http://10.15.4.103/robot_software_team/ros_demo/merge_requests/new?merge_request%5Bsource_branch%5D=dev
remote: 
To http://10.15.4.103/robot_software_team/ros_demo.git
 * [new branch]      dev -> dev

nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git checkout master
Switched to branch 'master'
Your branch is up-to-date with 'origin/master'.
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git merge dev
Updating a3131e7..347f51b
Fast-forward
 README | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git push 
warning: push.default is unset; its implicit value has changed in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the traditional behavior, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

When push.default is set to 'matching', git will push local branches
to the remote branches that already exist with the same name.

Since Git 2.0, Git defaults to the more conservative 'simple'
behavior, which only pushes the current branch to the corresponding
remote branch that 'git pull' uses to update the current branch.

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

Username for 'http://10.15.4.103': 
Password for 'http://@10.15.4.103': 
Total 0 (delta 0), reused 0 (delta 0)
remote: GitLab: You are not allowed to push code to protected branches on this project.
To http://10.15.4.103/robot_software_team/ros_demo.git
 ! [remote rejected] master -> master (pre-receive hook declined)
error: failed to push some refs to 'http://10.15.4.103/robot_software_team/ros_demo.git'
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ ls
README
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git branch -a
  dev
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master

nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git branch -a
  dev
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ ls
README
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git pull
Username for 'http://10.15.4.103': maohaihua
Password for 'http://maohaihua@10.15.4.103': 
remote: Counting objects: 1, done.
remote: Total 1 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (1/1), done.
From http://10.15.4.103/robot_software_team/ros_demo
   a3131e7..99ff10d  master     -> origin/master
Updating 347f51b..99ff10d
Fast-forward
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git log
commit 99ff10d4a37caf068a526cffbf677b62cb284966
Merge: a3131e7 347f51b
Author: Administrator <admin@example.com>
Date:   Mon Jun 25 16:36:27 2018 +0800

    Merge branch 'dev' into 'master'
    
    modify README
    
    See merge request robot_software_team/ros_demo!1

commit 347f51bd2bbcf9d281d3adb93bd182e37ed37ced
Author: maohaihua <maohaihua@email.com>
Date:   Mon Jun 25 16:23:32 2018 +0800

    modify README

commit a3131e7a15c3581e4092c43fc4257822a30307d3
Author: Administrator <admin@example.com>
Date:   Mon Jun 25 16:12:20 2018 +0800

    Add new file
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git checkout dev
Switched to branch 'dev'
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git branch -a
* dev
  master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master

nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git branch --set-upstream-to=origin/master dev
Branch dev set up to track remote branch master from origin.
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git pull
Username for 'http://10.15.4.103': maohaihua
Password for 'http://maohaihua@10.15.4.103': 
Updating 347f51b..99ff10d
Fast-forward
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ git log
commit 99ff10d4a37caf068a526cffbf677b62cb284966
Merge: a3131e7 347f51b
Author: Administrator <admin@example.com>
Date:   Mon Jun 25 16:36:27 2018 +0800

    Merge branch 'dev' into 'master'
    
    modify README
    
    See merge request robot_software_team/ros_demo!1

commit 347f51bd2bbcf9d281d3adb93bd182e37ed37ced
Author: maohaihua <maohaihua@email.com>
Date:   Mon Jun 25 16:23:32 2018 +0800

    modify README

commit a3131e7a15c3581e4092c43fc4257822a30307d3
Author: Administrator <admin@example.com>
Date:   Mon Jun 25 16:12:20 2018 +0800

    Add new file
nucrobot@nucrobot-Precision-Tower-3620:~/gitgerrit/ros_demo$ cat README 
a ros app demo 




