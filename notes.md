<!-- clone and status  -->
clone = cloning a respository on our loacal machine
syntax = git clone <!-- https link of github respository -->

local means laptop ya computer pe jo file and folder hai
remote means jo github pe file and folder ya respository hai

<!-- cd = change directory -->
<!-- ls = list file -->
<!-- system me two types ki file hoti hai (1) normal file jo hume dikhati hai (2) hidden file -->

to find hidden file write 
<!-- ls -a -->

status = displays the state of the code
means agar hum koi v changes karte apne local file me use check karne ke liye we write  <!-- git status -->

<!-- agar change kiya to wo local me change hua hai ise github pe v change karne ke liye 2 steps ko follow karna hoga -->
add and commit

<!-- four types of status -->
(1) Untracked files = new files that git doesnot yet track
(2) modified = changed
(3) staged = file is ready to be committed(means add to hai lekin av commit nhi hai then ye unchanged ho jayega)
(4) unmodified = unchanged

<!-- Add and Commit -->
add = add new or changed files in your working directory to the git staging area
<!-- git add filename -->

commit = it is the record of change
<!-- git commit -m "write some meaning full message"  -->

<!-- jo v changes humne apne local system pe kiya usko github pe show karne ke liye use Push command -->
push = upload local repo content to remote repo
sytax = git push origin main