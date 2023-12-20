Linux is a Case Sensitive Operating system. এর মানে বড় হাতের অক্ষর আর ছোট হাতের অক্ষরকে আলাদা আলাদা অক্ষর হিসেবে ধরা হয়।

```bash
[noob@localhost ~]$ mkdir Session_6
[noob@localhost ~]$ cd Session_6/
[noob@localhost Session_6]$ ls
[noob@localhost Session_6]$ touch new.txt
[noob@localhost Session_6]$ touch New.txt
[noob@localhost Session_6]$ ls
new.txt  New.txt
```

Linux System এ সবকিছুই(নরমাল ফাইল/ফোল্ডার/লিংক/ব্লক ইত্যাদি) ফাইল হিসেবে বিবেচিত হয়। যেমন :  lsblk (list block file) কমান্ডের মাধ্যমে ডিস্কগুলোকে লিস্ট করা হয়। এখানে হার্ডডিস্ক (nvme0n1) এর দুটি পার্টিশন রয়েছে। এটা লিনাক্স সিস্টেমে as  a file হিসেবে প্রদর্শিত হয় /dev/nvme0n1 কমান্ডের মাধ্যমে।

```bash
[noob@localhost Session_6]$ lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sr0          11:0    1 1024M  0 rom
nvme0n1     259:0    0   60G  0 disk
├─nvme0n1p1 259:1    0  3.7G  0 part [SWAP]
└─nvme0n1p2 259:2    0 18.6G  0 part /
[noob@localhost Session_6]$ ll /dev/nvme0n1
**b**rw-rw----. 1 root disk 259, 0 Dec  6 00:29 /dev/nvme0n1
```

এখানে nvme0n1 ডিস্ককে Block Special file হিসেবে দেখাচ্ছে। Block file দ্বারা স্টোরেজ ডিভাইসকে বুঝায়।

যেকোনো ফাইল , সেটি কি টাইপ ফাইল তা বের করতে কমান্ড—

```bash
[noob@localhost dev]$ file loop-control
loop-control: **character special** (10/237)
[noob@localhost dev]$ file cdrom
cdrom: **symbolic link** to sr0
[noob@localhost dev]$ file log
log: symbolic link to /run/systemd/journal/dev-log
[noob@localhost dev]$ file mqueue
mqueue: **sticky, directory**
[noob@localhost dev]$ file log
log: symbolic link to /run/systemd/journal/dev-log
```

Linux System এ ফাইল extension যাইহোক না কেন, file কমান্ডের মাধ্যমে উক্ত ফাইলের আসল পরিচয় খুঁজে পাওয়া যায়। এখানে touch কমান্ডের মাধ্যমে একটা empty ফাইল- file.jpg তৈরি করে এর মধ্যে কিছু টেক্সট cat > কমান্ডের মাধ্যমে ইনপুট করা হয় যদিও ফাইল extension হলো .jpg। তারপরও  file কমান্ড এই ফাইলকে file.jpg: ASCII text হিসেবে ডিটেক্ট করেছে।

```bash
[noob@localhost dev]$ cd ~/Session_6/
[noob@localhost Session_6]$ touch file.jpg
[noob@localhost Session_6]$ cat > file.jpg
Hey, today is 6th December, 2023, 01:03am
fdfk
^C
[noob@localhost Session_6]$ cat file.jpg
Hey, today is 6th December, 2023, 01:03am
fdfk
[noob@localhost Session_6]$ file file.jpg
**file.jpg: ASCII text**
[noob@localhost Session_6]$ file /dev/nvme0n1
**/dev/nvme0n1: block special (259/0)**
```

touch কমান্ডের মাধ্যমে নতুন ফাইল তৈরি , পুরাতন ফাইল মডিফাই করা এবং timestamp পরিবর্তন করা যায়।

```bash
[noob@localhost Session_6]$ ll
total 3
-rw-rw-r--. 1 noob noob 47 Dec  6 01:04 file.jpg
-rw-rw-r--. 1 noob noob  0 Dec  6 **00:35** new.txt
-rw-rw-r--. 1 noob noob  0 Dec  6 00:34 New.txt

[noob@localhost Session_6]$ **touch new.txt**
[noob@localhost Session_6]$ ll
total 3
-rw-rw-r--. 1 noob noob 47 Dec  6 01:04 file.jpg
-rw-rw-r--. 1 noob noob  0 Dec  6 **19:22** new.txt
-rw-rw-r--. 1 noob noob  0 **Dec  6 00:34 New.txt**
এখানে, touch কমান্ডের মাধ্যমে new.txt ্এর timestamp টা পরিবর্তন করে বর্তমান
সময় অনুযায়ী পরিবর্তন করা হয়েছে।
```

timestamp পরিবর্তন করে যদি অতীতের কোনো নির্দিষ্ট সময়ে পরিবর্তন করতে চাইলে #touch -t yyyymmddhhmm file_name <enter>

```bash
[noob@localhost Session_6]$ **touch -t 202311302037 New.txt**
[noob@localhost Session_6]$ ll
total 3
-rw-rw-r--. 1 noob noob 47 Dec  6 01:04 file.jpg
-rw-rw-r--. 1 noob noob  0 Dec  6 19:22 new.txt
-rw-rw-r--. 1 noob noob  0 **Nov 30 20:37 New.txt**
```

একবারেই একাধিক ফাইল তৈরি করতে touch কমান্ডের পর বিভিন্ন ফাইলনেম স্পেস দিয়ে পরপর লিখতে হবে। $ touch  f1 f2 f3

```bash
[noob@localhost Session_6]$ mkdir multiple_Files
[noob@localhost Session_6]$ cd multiple_Files/
[noob@localhost multiple_Files]$ **touch f1 f2 f3**
[noob@localhost multiple_Files]$ ls
f1  f2  f3
```

আর যদি সিরিয়ালি অনেক গুলো ফাইল তৈরির প্রয়োজন হলে $ touch newfile{1..100}.txt

```bash
[noob@localhost multiple_Files]$ **touch newfile{1..100}.txt**
[noob@localhost multiple_Files]$ ls
f1              newfile23.txt  newfile3.txt   newfile56.txt  newfile72.txt  newfile89.txt
f2              newfile24.txt  newfile40.txt  newfile57.txt  newfile73.txt  newfile8.txt
f3              newfile25.txt  newfile41.txt  newfile58.txt  newfile74.txt  newfile90.txt
newfile100.txt  newfile26.txt  newfile42.txt  newfile59.txt  newfile75.txt  newfile91.txt
newfile10.txt   newfile27.txt  newfile43.txt  newfile5.txt   newfile76.txt  newfile92.txt
newfile11.txt   newfile28.txt  newfile44.txt  newfile60.txt  newfile77.txt  newfile93.txt
newfile12.txt   newfile29.txt  newfile45.txt  newfile61.txt  newfile78.txt  newfile94.txt
newfile13.txt   newfile2.txt   newfile46.txt  newfile62.txt  newfile79.txt  newfile95.txt
newfile14.txt   newfile30.txt  newfile47.txt  newfile63.txt  newfile7.txt   newfile96.txt
newfile15.txt   newfile31.txt  newfile48.txt  newfile64.txt  newfile80.txt  newfile97.txt
newfile16.txt   newfile32.txt  newfile49.txt  newfile65.txt  newfile81.txt  newfile98.txt
newfile17.txt   newfile33.txt  newfile4.txt   newfile66.txt  newfile82.txt  newfile99.txt
newfile18.txt   newfile34.txt  newfile50.txt  newfile67.txt  newfile83.txt  newfile9.txt
newfile19.txt   newfile35.txt  newfile51.txt  newfile68.txt  newfile84.txt
newfile1.txt    newfile36.txt  newfile52.txt  newfile69.txt  newfile85.txt
newfile20.txt   newfile37.txt  newfile53.txt  newfile6.txt   newfile86.txt
newfile21.txt   newfile38.txt  newfile54.txt  newfile70.txt  newfile87.txt
newfile22.txt   newfile39.txt  newfile55.txt  newfile71.txt  newfile88.txt
```

কোনো ফাইল কপি করতে হলে $ cp সোর্স-ফাইল path ও নেম  এবং ডেস্টিনেশন-path এবং ফাইল-নেম <enter>

```bash
[root@localhost multiple_Files]# su - noob
[noob@localhost ~]$ ls
akash   Desktop    Downloads  feb.mp3  Pictures  roy        Templates  test1.txt
backup  Documents  etcfiles   Music    Public    Session_6  test1      Videos
[noob@localhost ~]$ cd Pictures/
[noob@localhost Pictures]$ cp -r /home/noob/etcfiles /home/noob/Session_6/multiple_Files/
[noob@localhost Pictures]$ cd ~/Session_6/multiple_Files/
[noob@localhost multiple_Files]$ ls -l e*
-rw-rw-r--. 1 noob noob 0 Dec  6 20:40 etcfiles
```

এক্ষেত্রে চাইলে কপি করার সময় ফাইলের নামও পরিবর্তন করা যায়। আর কপি করা ফাইলটি একদম identical হয় (same size, same permission except timeStamp)।

```bash
[noob@localhost Session_6]$ **cal >  calender.txt**
[noob@localhost Session_6]$ **cp calender.txt calenderDec.txt**
[noob@localhost Session_6]$ ll
total 24
**-rw-rw-r--. 1 noob noob  168 Dec  6 20:05 calenderDec.txt
-rw-rw-r--. 1 noob noob  168 Dec  6 20:04 calender.txt**
-rw-rw-r--. 1 noob noob   47 Dec  6 01:04 file.jpg
drwxrwxr-x. 2 noob noob 4096 Dec  6 19:49 multiple_Files
-rw-rw-r--. 1 noob noob    0 Dec  6 19:22 new.txt
-rw-rw-r--. 1 noob noob    0 Nov 30 20:37 New.txt
```

যদি অন্য user এর home directory থেকে কোনো কিছু কপি করে নিজের  home directory তে আনতে হলে sudo দিয়ে root permission নিতে হবে অথবা su - দিয়ে root login করতে হবে। এখানে ripa ইউজারের **.bashrc** ফাইলটি কপি করে noob ইউজারের home directory তে rename করে profile নামে আনতে নিচের কমান্ড লিখতে হবে।

**cp -r /home/ripa/.bashrc /home/noob/Session_6/multiple_Files/profile**

```bash
[noob@localhost Session_6]$ su -
Password:
[root@localhost ~]# cd /home/noob
[root@localhost noob]# cd Session_6/
[root@localhost Session_6]# **cp -r /home/ripa/.bashrc /home/noob/Session_6/multiple_Files/profile**
[root@localhost Session_6]# cd multiple_Files/
**[root@localhost multiple_Files]# ls -l p*
-rw-r--r--. 1 root root 312 Dec  6 20:22 profile**
[root@localhost multiple_Files]# **cat profile**
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

# User specific environment
PATH="$HOME/.local/bin:$HOME/bin:$PATH"
export PATH

# Uncomment the following line if you don't like systemctl's auto-paging feature:
# export SYSTEMD_PAGER=

# User specific aliases and functions

[root@localhost multiple_Files]# **cat /home/ripa/.bashrc**
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

# User specific environment
PATH="$HOME/.local/bin:$HOME/bin:$PATH"
export PATH

# Uncomment the following line if you don't like systemctl's auto-paging feature:
# export SYSTEMD_PAGER=

# User specific aliases and functions
[root@localhost multiple_Files]#
```

একই নামের সবগুলো ফাইল কপি করতে হলে, এখানে f দিয়ে শুরু এমন ফাইলকে /home/noob/roy এ কপি করা হয়েছে।

```bash
[noob@localhost multiple_Files]$ **cp f* ~/roy/**
[noob@localhost multiple_Files]$ **ll ~/roy/**
total 4
-rw-r--r--. 1 root root    0 Aug 13 23:10 20july
-rw-r--r--. 1 root root    0 Aug 13 23:10 20jun
drwxrwxr-x. 2 noob noob 4096 Sep  1 14:40 abc_files
-rw-r--r--. 1 root root    0 Aug 13 23:10 apr20
**-rw-rw-r--. 1 noob noob    0 Dec  6 20:54 f1
-rw-rw-r--. 1 noob noob    0 Dec  6 20:54 f2
-rw-rw-r--. 1 noob noob    0 Dec  6 20:54 f3**
```

একই নামের একাধিক ফাইল কপি করতে হলে, উক্ত ফাইলগুলোর নাম পরপর স্পেস দিয়ে লিখতে হবে এরপর destination path. 

```bash
[noob@localhost multiple_Files]$ **cp -r newfile100.txt newfile12.txt newfile7.txt ~/Pictures/**
[noob@localhost multiple_Files]$ **ll ~/Pictures/**
total 0
**-rw-rw-r--. 1 noob noob 0 Dec  6 21:01 newfile100.txt
-rw-rw-r--. 1 noob noob 0 Dec  6 21:01 newfile12.txt
-rw-rw-r--. 1 noob noob 0 Dec  6 21:01 newfile7.txt**
```

cut এবং rename করতে mv কমান্ড ব্যবহৃত হয়। 

```bash
[noob@localhost multiple_Files]$ cd ..
[noob@localhost Session_6]$ ls
**calenderDec.txt**  calender.txt  cal.txt  file.jpg  multiple_Files  new.txt  New.txt
[noob@localhost Session_6]$ **mv calenderDec.txt December.txt**
[noob@localhost Session_6]$ ls
calender.txt  cal.txt  **December.txt**  file.jpg  multiple_Files  new.txt  New.txt
এখানে রিনেম করা হলো
```

রিনেমকৃত ফাইলকে **/home/noob/Pictures/** ফোল্ডারে কাট-পেস্ট করা হলো। এরপরে **Pictures** ফোল্ডার থেকে **Session_6**  ফোল্ডারে কাট-পেস্ট ও রিনেম (**lastMonth.txt**) একসাথে করা হলো।

```bash

[noob@localhost Session_6]$ **mv December.txt /home/noob/Pictures/**
[noob@localhost Session_6]$ ls
calender.txt  cal.txt  file.jpg  multiple_Files  new.txt  New.txt
[noob@localhost Session_6]$ ls /home/noob/Pictures/
**December.txt**  newfile100.txt  newfile12.txt  newfile7.txt
[noob@localhost Session_6]$ **mv /home/noob/Pictures/December.txt /home/noob/Session_6/lastMonth.txt**
[noob@localhost Session_6]$ ls /home/noob/Pictures/                                  
newfile100.txt  newfile12.txt  newfile7.txt
[noob@localhost Session_6]$ ls
calender.txt  cal.txt  file.jpg  **lastMonth.txt**  multiple_Files  new.txt  New.txt
[noob@localhost Session_6]$
```

কোনো কমান্ডের alias add ্বা change করতে হলে নিচের কমান্ড

```bash
[noob@localhost Session_6]$ **alias dog=cat**
[noob@localhost Session_6]$ alias   //alias list দেখতে কমান্ড
alias **dog='cat'**
alias egrep='egrep --color=auto'
alias fgrep='fgrep --color=auto'
alias grep='grep --color=auto'
[noob@localhost Session_6]$ **dog lastMonth.txt**
    December 2023
Su Mo Tu We Th Fr Sa
                1  2
 3  4  5  6  7  8  9
10 11 12 13 14 15 16
17 18 19 20 21 22 23
24 25 26 27 28 29 30
31
```

add করা  alias remove করতে,

```bash
[noob@localhost Session_6]$ **unalias dog**
[noob@localhost Session_6]$ alias
alias egrep='egrep --color=auto'
alias fgrep='fgrep --color=auto'
alias grep='grep --color=auto'
```

— end of sessoion—-
