# Linux Practical Playbook

[![Linux](https://img.shields.io/badge/Linux-Fundamentals-2E5B9A?style=flat-square&logo=linux&logoColor=white)](https://www.kernel.org/)
![Bash](https://img.shields.io/badge/Shell-Bash-167A65?style=flat-square&logo=gnubash&logoColor=white)
![Language](https://img.shields.io/badge/Language-Hinglish-8054A8?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-EA7C36?style=flat-square)
![Practice](https://img.shields.io/badge/Focus-Labs%20%26%20CTFs-3268A8?style=flat-square)

Beginner-friendly Hinglish notes for Linux fundamentals, labs and CTF practice.

> **Coverage:** Limited video frames were reviewed; the videos were not watched in full and their narration was not analyzed. Additional foundational and lab material is included.

## Overview

Linux seekhne ke liye ek practical guide: concepts ko Hinglish mein samjho, command ka syntax aur examples dekho, aur phir isolated practice environment mein khud try karo. Notes Ubuntu/Debian aur Bash examples par focus karti hain, saath mein beginner lab aur CTF preparation ke fundamentals bhi cover karti hain.

### What's inside

- Terminal basics, commands, help aur filesystem navigation
- Files, text search, pipes aur shell environment
- Permissions, processes, packages, networking aur storage
- File inspection, archives, HTTP aur lab practice basics
- Command breakdowns, safety notes aur hands-on exercises

## Table of contents

1. [Guide kaise use karein](#start)
2. [Terminal aur commands](#terminal)
3. [Paths aur navigation](#paths)
4. [Files aur folders](#files)
5. [Text searching](#search)
6. [Shell environment](#shell)
7. [Permissions](#permissions)
8. [Processes aur resources](#process)
9. [Packages aur services](#software)
10. [Networking aur SSH](#network)
11. [Storage aur mounts](#storage)
12. [Lab aur CTF toolkit](#ctf)
13. [Practice lab](#practice)

---

<a id="start"></a>

## Is guide ko kaise use karein

Commands ratne se pehle teen sawaal poochho: command kya karti hai, kis target par karti hai, aur output ka matlab kya hai?

**Coverage note:** Yeh guide supplied videos ke limited visual samples aur extra foundational explanations par based hai. Videos full watch nahi hui aur narration analyze nahi hui; isliye yeh complete video-by-video coverage nahi hai.
**Practice setup:** Examples Ubuntu/Debian aur Bash ko dhyan mein rakhte hain. Apni files ke bajaye dedicated practice folder ya disposable virtual machine use karo. Usernames aur paths examples hain.

**Syntax notation:** `[OPTION]` optional part hai; `FILE` placeholder hai. Brackets aur placeholder names literally type mat karo.

<a id="terminal"></a>

## Command kaise padhein?

Terminal input/output dikhata hai. **Shell** tumhari command interpret karta hai. Linux kernel processes, memory aur hardware resources manage karta hai.

```bash
ls -la /home/kunal
```

- **ls**: Command: directory contents list karo.

- **-la**: Options: long details (`-l`) aur hidden entries (`-a`).

- **/home/kunal**: Argument: kis directory ko list karna hai.

Prompt mein jo `$` dikh raha ho, use command ke saath type nahi karna. Linux mein capitalization matter karti hai.

### Apni identity aur system check

```bash
whoami
pwd
uptime
```

`whoami` current effective user, `pwd` current directory aur `uptime` system uptime aur load dikhata hai.

### Help lena seekho

```bash
ls --help
man ls
help cd
```

`--help` quick options dikhata hai; `man ls` manual kholta hai. Manual mein `q` se exit. Bash built-ins jaise `cd` ke liye `help cd` useful hai.

**Try:** `whoami` aur `pwd` run karo. Output mein user aur location ko alag identify karo.

<a id="paths"></a>

## Terminal mein apni location

Linux filesystem ek tree hai jo `/` se start hota hai. Home folder tumhari personal working space hai; `~` uska shortcut hai.

### `pwd` · Main kahan hoon?

```bash
pwd
/home/kunal
```

Output example hai; tumhare computer par username aur path different ho sakte hain.

### `ls` · Yahan kya hai?

```bash
ls [OPTIONS] [DIRECTORY]
```

```bash
ls
ls -la ~/Documents
```

First command current folder list karti hai. Second mein `-l` details, `-a` hidden names aur `~/Documents` target directory hai.

### `cd` · Folder change karo

```bash
cd [DIRECTORY]
```

```bash
cd ~/Documents
cd ..
```

`cd ~/Documents` home ke Documents folder mein jaata hai. `cd ..` parent folder mein. `cd` alone home; `cd -` previous directory.

**Absolute vs relative:** `/home/kunal/Documents` absolute path hai, kyunki root se start hota hai. `Documents` relative hai aur current location ke according resolve hota hai. Spaces ke liye `cd "My Notes"` use karo.
### Useful locations

`/home` users, `/etc` configuration, `/var/log` commonly logs, aur `/tmp` temporary files ke liye hota hai. Actual layout system ke according vary kar sakta hai.

<a id="files"></a>

## Files aur folders ke saath kaam

### `mkdir` aur `touch`

```bash
mkdir [OPTIONS] DIRECTORY
touch FILE
```

```bash
mkdir -p ~/linux-practice/docs
touch ~/linux-practice/docs/notes.txt
```

- **mkdir**: Directory create karta hai.

- **-p**: Missing parent directories bhi banata hai.

- **touch**: Absent file create karta hai; existing file ke timestamps update karta hai.

### `cat`, `echo` aur redirection

```bash
echo "Linux practice" > notes.txt
cat notes.txt
echo "Second line" >> notes.txt
```

`echo` text output karta hai. `>` file mein likhta hai aur existing content replace kar sakta hai; `>>` end mein append karta hai. `cat` file content show karta hai.

### Copy aur rename

```bash
cp [OPTIONS] SOURCE DESTINATION
mv [OPTIONS] SOURCE DESTINATION
```

```bash
cp notes.txt backup.txt
mv backup.txt notes-backup.txt
```

`cp` copy banata hai; `mv` move ya rename karta hai. Folder copy ke liye `cp -r SOURCE DESTINATION`. Existing destination overwrite ho sakta hai; `-i` prompt karta hai.

### Delete: pehle target verify karo

```bash
pwd
ls
rm -i notes-backup.txt
```

`rm` remove karta hai; `-i` confirmation maangta hai. Terminal deletion generally trash mein nahi jaati. Recursive `rm -r` sirf samajhkar aur disposable targets par practice karo.

<a id="search"></a>

## Pehle samjho: file ke andar lines hoti hain

Maan lo `app.log` ek text file hai, jisme application events line by line likhe hain:

```bash
INFO app started
ERROR database unavailable
INFO retrying
```

### `grep` · Matching lines dhoondho

```bash
grep [OPTIONS] PATTERN FILE
```

```bash
grep "ERROR" app.log
```

- **grep**: Text search karne wala command.

- **"ERROR"**: Pattern jise dhoondhna hai.

- **app.log**: File jisme search karna hai.

Example file se output: `ERROR database unavailable`. Default search case-sensitive hai.

```bash
grep -in "error" app.log
```

`-i` capitalization ignore karta hai; `-n` matching line number show karta hai. Pattern regular expression ho sakta hai; exact literal text ke liye `grep -F "a.b" FILE`.

### Pipe: ek output, doosre command ka input

```bash
grep "ERROR" app.log | wc -l
```

- **grep "ERROR" app.log**: Matching lines choose karta hai.

- **|**: Un lines ko next command ke input mein bhejta hai.

- **wc -l**: Lines count karta hai. Ek line mein do matches bhi one line hi count honge.

### `find` · Filename dhoondho

```bash
find . -type f -name "*.log"
```

- **find**: Directory tree search karta hai.

- **.**: Current folder se start.

- **-type f**: Regular files select karo.

- **-name "*.log"**: Naam `.log` se end hone wali files. Quotes pattern ko shell expansion se protect karte hain.

**Difference:** `find` se files dhoondhte ho; `grep` se unke text ke andar matching lines. Security logs mein match investigation ka starting point hai, proof nahi.

<a id="shell"></a>

## Shell variables: naam ke andar value

Variable ek named value hai. Shell us value ko later command mein use kar sakta hai.

```bash
TEAM=billing
echo "$TEAM"
```

- **TEAM=billing**: `TEAM` naam ka shell variable set. Equal sign ke aas-paas spaces nahi.

- **echo**: Value print karne ke liye.

- **"$TEAM"**: `$` se value access hoti hai; quotes value ko ek argument banaye rakhne mein help karti hain.

### `export` · Child processes ko value do

```bash
export NAME=VALUE
```

```bash
export TEAM=billing
echo "$TEAM"
```

`export` variable ko child processes ke environment mein available banata hai. Child process parent shell ki value directly change nahi karta.

### HOME aur PATH

```bash
echo "$HOME"
echo "$PATH"
```

`HOME` tumhara home path; `PATH` woh directories jahan shell executable commands search karta hai. In values ko samjhe bina modify mat karo.

### `alias` · Shortcut

```bash
alias ll='ls -la'
ll
```

Current shell mein `ll` ko `ls -la` ka shortcut banata hai. Nayi shell mein shortcut automatic rehna configuration par depend karta hai. `history` past commands dikha sakta hai; secrets commands mein type mat karo.

<a id="permissions"></a>

## Permissions: kaun kya kar sakta hai?

```bash
ls -l notes.txt
-rw-r----- 1 kunal developers 120 Dec 25 notes.txt
```

Permission string ko `- | rw- | r-- | ---` padho: file type, owner, group, others. `r` read, `w` write aur `x` execute; directory par `x` traverse permission hai.

### `chmod` · Permissions change

```bash
chmod MODE FILE
```

```bash
chmod 600 notes.txt
chmod g+r notes.txt
```

`600` ka breakdown: owner `6 = read 4 + write 2`; group aur others `0 = none`. `g+r` means group ke liye read add karo.

**Security:** `chmod 777` everyone ko write access deta hai. Access ko requirement tak limit rakho. Parent-directory permissions aur ACLs bhi effective access affect kar sakte hain.
### Identity aur privilege

```bash
whoami
id
groups
```

`id` UID aur groups dikhata hai. `sudo COMMAND` configured privileges se command run karta hai; command aur target pehle samjho.

<a id="process"></a>

## Processes, RAM aur disk

Process ek running program instance hai. Har process ka PID hota hai, jise management commands use karti hain.

```bash
ps aux
top
free -h
df -h
du -sh ~/linux-practice
```

- **ps aux**: Processes ka snapshot; user, PID aur resource information.

- **top**: Live process view; `q` se quit.

- **free -h**: Memory/swap readable units mein.

- **df -h**: Filesystem space.

- **du -sh PATH**: `-s` summary, `-h` readable; selected directory ka disk usage.

`kill PID` normal termination request bhejta hai. PID aur process verify karo; `kill -9` forceful hai aur cleanup ka chance nahi deta.

<a id="software"></a>

## Packages aur background services

Ubuntu/Debian mein APT packages manage karta hai. Package ko trusted source se install karo.

```bash
sudo apt update
sudo apt install tree
```

- **sudo**: Configured elevated privileges se command run.

- **apt**: Package management tool.

- **update**: Package indexes refresh; installed packages ko khud upgrade nahi karta.

- **install tree**: `tree` package install karne ka request.

`sudo apt upgrade` available upgrades apply karta hai; prompts review karo.

```bash
systemctl status ssh
sudo systemctl start ssh
```

`systemctl` service manage karta hai; `status` state dekhta hai aur `start` abhi start karta hai. `enable` boot-time activation configure karta hai. Service name tumhare system par different ho sakta hai.

<a id="network"></a>

## Network ko layers mein dekho

```bash
ip addr
ip route
dig example.com
```

`ip addr` interfaces aur addresses, `ip route` routing table aur `dig` DNS query dikhata hai. DNS result milna yeh guarantee nahi ki application bhi accessible hai.

### Remote access

```bash
ssh USER@HOST
scp SOURCE USER@HOST:DESTINATION
```

```bash
ssh user@server-ip
scp photo.jpg user@server-ip:/home/user/
```

`ssh` remote shell aur `scp` file transfer ke liye. User, host aur destination actual authorized system ke values se replace karo. SSH private key secret rakho; host identity verify karo.

<a id="storage"></a>

## Disk aur mount ka basic idea

Disk aur partitions ko inspect karne ke liye `lsblk`. Filesystem ko directory tree mein accessible banane ko mount karna kehte hain.

```bash
lsblk
mount
```

Ye commands information dikhati hain. Mount/unmount, partition edits aur `/etc/fstab` changes system state affect karte hain; pehle disposable VM mein device aur mount point verify karke practice karo.

<a id="ctf"></a>

## Ab lab ke liye ready ho jao

CTF mein frequently ek unknown file, text output, archive ya lab service milti hai. Pehle observe karo, phir smallest useful command run karo. Neeche tools ko basics se build kiya hai.

**Scope:** Network commands sirf apni machine aur explicitly authorized lab targets par run karo. Unknown files ko execute karne se pehle isolated VM mein inspect karo.

### 1. Unknown file ko pehle inspect karo

Filename ya extension se file type assume mat karo. Pehle metadata aur content ka idea lo.

```bash
file FILE
strings FILE
```

```bash
file mystery.bin
strings mystery.bin | head -n 20
```

- **file mystery.bin**: Content ke basis par likely file type identify karta hai; result perfect guarantee nahi.

- **strings mystery.bin**: Binary file mein readable character sequences dhoondhta hai.

- **| head -n 20**: Output next command ko deta hai; `head` first 20 lines show karta hai. Pipe poori file modify nahi karta.

Agar tool missing ho, blindly random source se install mat karo. Distribution ke trusted repository aur package documentation use karo.

### 2. Large text file ko comfortably read karo

```bash
less FILE
head -n NUMBER FILE
tail -n NUMBER FILE
```

```bash
less notes.txt
head -n 10 notes.txt
tail -n 10 notes.txt
```

`less` paged reading ke liye; andar `/word` search aur `q` quit. `head -n 10` first ten lines; `tail -n 10` last ten lines. `tail -f app.log` live additions follow karta hai; exit ke liye Ctrl+C.

### 3. Text ko sort, count aur compare karo

```bash
sort names.txt
sort names.txt | uniq -c
diff original.txt changed.txt
```

- **sort names.txt**: Lines sorted order mein output karta hai; original file change nahi karta.

- **uniq -c**: Adjacent duplicate lines count karta hai. Isliye same lines ko adjacent lane ke liye pehle `sort` use kiya.

- **diff original.txt changed.txt**: Dono text files ke differences dikhata hai. File order output ka interpretation affect karta hai.

### 4. Archives ko samjho

Archive multiple files ko ek package mein collect karta hai; compression size reduce kar sakti hai. Extract se pehle contents dekho.

```bash
tar -tf lab.tar
tar -xzf lab.tar.gz -C ./extracted
```

- **tar**: Archive tool.

- **-tf**: `t` list; `f` next argument archive filename.

- **-xzf**: `x` extract, `z` gzip handle, `f` archive filename.

- **-C ./extracted**: Existing destination directory mein extract karo; pehle `mkdir -p extracted` se banao.

**Archive caution:** Unknown archive entries mein unexpected paths ya links ho sakte hain. Listing inspect karo aur isolated VM ki dedicated empty directory mein extract karo.

### 5. Lab machine ka network aur listening ports

```bash
ip addr
ip route
ss -lnt
```

- **ip addr**: Interfaces aur assigned IP addresses.

- **ip route**: Routing table; default route ka idea milta hai.

- **ss -lnt**: `ss` socket information; `-l` listening, `-n` numeric addresses/ports, `-t` TCP. Yeh local machine ki listening sockets dikhaata hai.

Remote lab service se connect karne ka common format `nc HOST PORT` hai. Example: `nc 127.0.0.1 8080` apni machine ke port 8080 par connect karega, agar service listening ho aur `nc` installed ho. Service response aur exit behaviour vary karte hain.

### 6. HTTP request ko observe karo

```bash
curl [OPTIONS] URL
```

```bash
curl http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/
```

`curl` URL request karta hai; `-I` HTTP headers ke liye HEAD request bhejta hai. Yeh examples tabhi response denge jab tumhari local machine par us port par web service chal rahi ho. HEAD response server ke according GET se differ kar sakta hai.

### 7. Encoding aur hashes: basic distinction

**Encoding** data ko representation mein convert karti hai; Base64 reversible hai aur encryption nahi. **Hash** fixed-size digest deta hai, useful for integrity comparison; hash match ke liye trusted expected value se compare karo.

```bash
printf 'hello' | base64
printf 'aGVsbG8=' | base64 -d
sha256sum notes.txt
```

`printf` exact text output karta hai; pipe next command ko deta hai. `base64 -d` decode karta hai. `sha256sum FILE` file ka SHA-256 digest calculate karta hai; file change hone par digest usually change hota hai.

### 8. Lab workflow: notes aur evidence

**Observe → hypothesize → test → record.** Task scope, target, command, relevant output aur conclusion note karo. Lab ke provided rules follow karo; real systems par unauthorized activity mat karo.
```bash
mkdir -p ~/ctf-practice
cd ~/ctf-practice
pwd
ls -la
```

Har challenge ke liye separate folder rakho. Original files preserve karo aur changes se pehle copies banao. Browser-based labs mein instructions aur reset mechanism pehle padho.

<a id="practice"></a>

## Predict → run → check

Har line ke pehle socho kya hoga. Yeh examples tumhare home ke andar ek practice directory create aur modify karte hain.

```bash
mkdir -p ~/linux-practice/docs
cd ~/linux-practice
pwd
echo "ERROR login failed" > app.log
echo "INFO started" >> app.log
grep -n "ERROR" app.log
grep "ERROR" app.log | wc -l
touch docs/notes.txt
ls -la docs
```

**Expected result kya hai?**
`grep -n` pehli line par ERROR dikhayega; count `1` hoga. `ls -la docs` mein `notes.txt` aur hidden directory entries dikhengi. Actual prompt aur path differ kar sakte hain.

**Next challenge:** Ek aur ERROR line append karo. Count predict karo, phir command repeat karke verify karo.

Yeh learning draft hai. Notes mein basics aur selected useful commands prioritize kiye gaye hain; original video narration ki complete coverage claim nahi ki gayi.
