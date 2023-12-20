```bash
[root@localhost ~]# cd /etc/xdg/systemd/
[root@localhost systemd]#
[root@localhost systemd]# echo $PWD
/etc/xdg/systemd
[root@localhost systemd]#
```
echo কমান্ড দ্বারা কোনো কিছু প্রিন্ট করতে ব্যবহার করা হয়। 

$ sign দ্বারা কোনো Variable কে কল করতে ব্যবহৃত হয়।

PWD একটি সিস্টেম ডিফাইন্ড Variable  যা দ্বারা current working directory path show করে।
```bash
[root@localhost tmp]# cd           
[root@localhost ~]# mkdir /tmp/parent
[root@localhost ~]# ls /tmp
parent
```
cd ্্এর পরে কোনো কিছু না লিখে Enter Press করলে তা বর্তমান ইউজারের home directory তে চলে যায়।
mkdir দ্বারা একটি empty Folder/directory create করা হয়।
```bash
[root@localhost ~]# ls -l /tmp/parent/
total 0
[root@localhost ~]# ls -l /tmp/
total 0
drwxr-xr-x. 2 root root  6 Nov  7 21:04 parent
[root@localhost ~]# rmdir /tmp/parent/
[root@localhost ~]# ls /tmp/parent
ls: cannot access '/tmp/parent': No such file or directory
```
rmdir  দ্বারা শুধুমাত্র empty Folder/directory delete করা হয়। কোনো ফাইল থাকলে এই কমান্ড কাজ করে না।
```bash
[root@localhost ~]# mkdir -p  /tmp/GrandParent/parent/child
[root@localhost ~]# cd /tmp/GrandParent/
[root@localhost GrandParent]# ls
parent
[root@localhost GrandParent]# cd parent
[root@localhost parent]# ls
child
[root@localhost parent]# cd child
[root@localhost child]# ll
total 0
```
mkdir -p দ্বারা একই সাথে  folder+  এর ভিতরের sub-folder সহ একবারে create করা যায়।
```bash
[root@localhost child]# cd
[root@localhost ~]# rmdir /tmp/GrandParent/
rmdir: failed to remove '/tmp/GrandParent/': Directory not empty
[root@localhost ~]# rm -r  /tmp/GrandParent/
rm: descend into directory '/tmp/GrandParent/'? y
rm: descend into directory '/tmp/GrandParent/parent'? y
rm: remove directory '/tmp/GrandParent/parent/child'? y
rm: remove directory '/tmp/GrandParent/parent'? y
rm: remove directory '/tmp/GrandParent/'? y

***** rmdir কাজ করে না,  তাই এখানে rm -r    (recursive) use করা হয়েছে। এরপর ls দিয়ে চেক করেও GrandParent বা এর Sub-Folder গুলো পাওয়া গেলো না।**

[root@localhost ~]# ls /tmp/GrandParent
ls: cannot access '/tmp/GrandParent': No such file or directory
[root@localhost ~]# mkdir -p  /tmp/GrandParent/parent/child
[root@localhost ~]# ls /tmp/GrandParent/
parent
[root@localhost ~]# rm -rf  /tmp/GrandParent/parent/child
[root@localhost ~]# ls /tmp/GrandParent/
parent
[root@localhost ~]# ls /tmp/GrandParent/parent
child

***** কিন্তু  এক্ষেত্রে সমস্যা হলো যে, প্রতিবারেই Permission চাচ্ছে কারণ, rm = rm -i হিসেবে কাজ করে।  এসমস্যা থেকে উত্তোরণের জন্য   
  rm -rf   (recursive with force) দিলে আর কোনো permission prompt আসে না।**

[root@localhost ~]# rm -rf /tmp/GrandParent
[root@localhost ~]# ls /tmp/GrandParent
ls: cannot access '/tmp/GrandParent': No such file or directory
```

— end of sessoion—-
