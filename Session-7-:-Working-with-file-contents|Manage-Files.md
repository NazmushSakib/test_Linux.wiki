head : কোনো ফাইলের প্রথম ১০ লাইন রিড করতে এই কমান্ড ব্যবহার করা হয়। 

```bash
[noob@localhost ~]$ **head /etc/passwd**
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
adm:x:3:4:adm:/var/adm:/sbin/nologin
lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin
sync:x:5:0:sync:/sbin:/bin/sync
shutdown:x:6:0:shutdown:/sbin:/sbin/shutdown
halt:x:7:0:halt:/sbin:/sbin/halt
mail:x:8:12:mail:/var/spool/mail:/sbin/nologin
operator:x:11:0:operator:/root:/sbin/nologin
```

By default এটি ১০ লাইন প্রিন্ট করলেও, নিজের ইচ্ছামত লাইন কম/বেশি করতে $ head -<no. of lines>

```bash
[noob@localhost ~]$ **head -5 /etc/passwd**
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
adm:x:3:4:adm:/var/adm:/sbin/nologin
lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin
```

tail : কোনো ফাইলের শেষের ১০ লাইন রিড করতে এই কমান্ড ব্যবহার করা হয়।

```bash
[noob@localhost ~]$ tail /etc/passwd
rpcuser:x:29:29:RPC Service User:/var/lib/nfs:/sbin/nologin
gnome-initial-setup:x:979:977::/run/gnome-initial-setup/:/sbin/nologin
sshd:x:74:74:Privilege-separated SSH:/var/empty/sshd:/sbin/nologin
avahi:x:70:70:Avahi mDNS/DNS-SD Stack:/var/run/avahi-daemon:/sbin/nologin
tcpdump:x:72:72::/:/sbin/nologin
noob:x:1000:1000:noobMaster:/home/noob:/bin/bash
sakib:x:3000:3000::/home/sakib:/bin/bash
rimi:x:3001:3001::/home/rimi:/bin/bash
ripa:x:3002:3004::/home/ripa:/bin/bash
anna:x:3003:3003::/home/anna:/bin/bash
```

By default এটি ১০ লাইন প্রিন্ট করলেও, নিজের ইচ্ছামত লাইন কম/বেশি করতে $ tail -<no. of lines>

```bash
[noob@localhost ~]$ tail -6 /etc/passwd
tcpdump:x:72:72::/:/sbin/nologin
noob:x:1000:1000:noobMaster:/home/noob:/bin/bash
sakib:x:3000:3000::/home/sakib:/bin/bash
rimi:x:3001:3001::/home/rimi:/bin/bash
ripa:x:3002:3004::/home/ripa:/bin/bash
anna:x:3003:3003::/home/anna:/bin/bash
```

যেকোন ফাইলের সমস্ত লাইন প্রিন্ট করতে হলে $ cat <file>

```bash
[noob@localhost ~]$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
adm:x:3:4:adm:/var/adm:/sbin/nologin
lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin
sync:x:5:0:sync:/sbin:/bin/sync
shutdown:x:6:0:shutdown:/sbin:/sbin/shutdown
halt:x:7:0:halt:/sbin:/sbin/halt
mail:x:8:12:mail:/var/spool/mail:/sbin/nologin
operator:x:11:0:operator:/root:/sbin/nologin
games:x:12:100:games:/usr/games:/sbin/nologin
ftp:x:14:50:FTP User:/var/ftp:/sbin/nologin
nobody:x:65534:65534:Kernel Overflow User:/:/sbin/nologin
dbus:x:81:81:System message bus:/:/sbin/nologin
systemd-coredump:x:999:997:systemd Core Dumper:/:/sbin/nologin
systemd-resolve:x:193:193:systemd Resolver:/:/sbin/nologin
tss:x:59:59:Account used by the trousers package to sandbox the tcsd daemon:/dev/nunologin
polkitd:x:998:996:User for polkitd:/:/sbin/nologin
geoclue:x:997:995:User for geoclue:/var/lib/geoclue:/sbin/nologin
rtkit:x:172:172:RealtimeKit:/proc:/sbin/nologin
pulse:x:171:171:PulseAudio System Daemon:/var/run/pulse:/sbin/nologin
qemu:x:107:107:qemu user:/:/sbin/nologin
usbmuxd:x:113:113:usbmuxd user:/:/sbin/nologin
unbound:x:996:991:Unbound DNS resolver:/etc/unbound:/sbin/nologin
rpc:x:32:32:Rpcbind Daemon:/var/lib/rpcbind:/sbin/nologin
gluster:x:995:990:GlusterFS daemons:/run/gluster:/sbin/nologin
chrony:x:994:989::/var/lib/chrony:/sbin/nologin
libstoragemgmt:x:993:987:daemon account for libstoragemgmt:/var/run/lsm:/sbin/nolog
setroubleshoot:x:992:986::/var/lib/setroubleshoot:/sbin/nologin
pipewire:x:991:985:PipeWire System Daemon:/var/run/pipewire:/sbin/nologin
saslauth:x:990:76:Saslauthd user:/run/saslauthd:/sbin/nologin
dnsmasq:x:984:984:Dnsmasq DHCP and DNS server:/var/lib/dnsmasq:/sbin/nologin
radvd:x:75:75:radvd user:/:/sbin/nologin
clevis:x:983:982:Clevis Decryption Framework unprivileged user:/var/cache/clevis:/sin
cockpit-ws:x:982:980:User for cockpit-ws:/nonexisting:/sbin/nologin
sssd:x:981:979:User for sssd:/:/sbin/nologin
colord:x:980:978:User for colord:/var/lib/colord:/sbin/nologin
gdm:x:42:42::/var/lib/gdm:/sbin/nologin
rpcuser:x:29:29:RPC Service User:/var/lib/nfs:/sbin/nologin
gnome-initial-setup:x:979:977::/run/gnome-initial-setup/:/sbin/nologin
sshd:x:74:74:Privilege-separated SSH:/var/empty/sshd:/sbin/nologin
avahi:x:70:70:Avahi mDNS/DNS-SD Stack:/var/run/avahi-daemon:/sbin/nologin
tcpdump:x:72:72::/:/sbin/nologin
noob:x:1000:1000:noobMaster:/home/noob:/bin/bash
sakib:x:3000:3000::/home/sakib:/bin/bash
rimi:x:3001:3001::/home/rimi:/bin/bash
ripa:x:3002:3004::/home/ripa:/bin/bash
anna:x:3003:3003::/home/anna:/bin/bash
```

cat কমান্ড দ্বারা কোনো ফাইল read করার পাশাপাশি কোনো ফাইল create করতেও ব্যবহৃত হয়।

```bash
[noob@localhost Session_7]$ cat > session_7.txt
ls
A quick brown fox jump over the lazy dog.
^C
[noob@localhost Session_7]$ ls
session_7.txt
[noob@localhost Session_7]$ cat session_7.txt
ls
A quick brown fox jump over the lazy dog.
```

existing file এ নতুন কোনো তথ্য এড করতে হলে নিচের কমান্ড

```bash
[noob@localhost Session_7]$ cat >> session_7.txt
this is a append line.
^C
[noob@localhost Session_7]$ cat session_7.txt
ls
A quick brown fox jump over the lazy dog.
this is a append line.
```

cat কমান্ডের মাধ্যমে কোনো ফাইলে ইনপুট দেওয়ার সময় custom & marker সেট করে দেওয়া যায়। যার মাধ্যমে ctrl+c এর পাশাপাশি নির্দিষ্ট ওয়ার্ড(এখানে stop ব্যবহার করা হয়েছে) লেখার মাধ্যমে উক্ত ফাইল থেকে বের হওয়া যায়।

```bash
[noob@localhost Session_7]$ cat >> session_7.txt <<stop
>this is 2nd append line. Joy Bangla.
>stop
[noob@localhost Session_7]$ cat session_7.txt
ls
A quick brown fox jump over the lazy dog.
this is a append line.
this is 2nd append line. Joy Bangla.
```

echo কমান্ডের মাধ্যমেও ফাইল create ও append করা যায়।

```bash
[noob@localhost Session_7]$ echo hello Bangladesh. This is a beautiful country > any.txt
[noob@localhost Session_7]$ cat any.txt
hello Bangladesh. This is a beautiful country
[noob@localhost Session_7]$ echo This country has the longest sea beach in the world >> any.txt
[noob@localhost Session_7]$ cat any.txt
hello Bangladesh. This is a beautiful country
This country has the longest sea beach in the world
```

কোনো ফাইলের হুবুহু অনুরূপ ফাইল তৈরি বা কপি করতেও cat কমান্ড 

```bash
[noob@localhost Session_7]$ cal > cal.txt
[noob@localhost Session_7]$ ls
any.txt  cal.txt  session_7.txt
[noob@localhost Session_7]$ cat cal.txt > newCal.txt
[noob@localhost Session_7]$ ls
any.txt  cal.txt  newCal.txt  session_7.txt
[noob@localhost Session_7]$ cat newCal.txt
December 2023
Su Mo Tu We Th Fr Sa
1  2
3  4  5  6  7  8  9
10 11 12 13 14 15 16
17 18 19 20 21 22 23
24 25 26 27 28 29 30
31
```

tac কমান্ড দ্বারা কোনো ফাইলকে read করার সময় উল্টো করে(upside down) করা যায়।

```bash
[noob@localhost Session_7]$ cat >> count.txt
one
two
three
fout
five
six
seven
^C
[noob@localhost Session_7]$ tac count.txt
seven
six
five
fout
three
two
one
```

more কমান্ড দিয়ে অনেক লং ফাইলকে রিড করা যায়। এক্ষেত্রে percentage হিসেবে পেজ লোড হবে। প্রতিবার enter press করার মাধ্যমে এক একটা করে line by line পেজ লোড হয়। আর খুব দ্রুত 100% পর্যন্ত লোড করতে হলে space-bar প্রেস করতে হবে। আর 100% পর্যন্ত শেষ হবার আগেই যদি বন্ধ করতে হলে q প্রেস করতে হবে।

```bash
[noob@localhost Session_7]$ sudo more /var/log/messages
```

less কমান্ড দিয়ে অনেক লং ফাইলকে রিড করা যায়। এক্ষেত্রে হিসেবে পেজ লোড হবে। প্রতিবার enter press করার মাধ্যমে এক একটা করে line by line পেজ লোড হয়। আর খুব দ্রুত শেষ লাইন পর্যন্ত লোড করতে হলে space-bar প্রেস করতে হবে। আর যেকোন সময় বন্ধ করতে হলে q প্রেস করতে হবে।

```bash
[noob@localhost Session_7]$ sudo less /var/log/messages
```

strings কমান্ডের মাধ্যমে binary ফাইল রিড করা যায়।

```bash
[noob@localhost Session_7]$ strings /bin/cat
```

— end of sessoion—-