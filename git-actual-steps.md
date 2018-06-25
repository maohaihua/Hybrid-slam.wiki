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




