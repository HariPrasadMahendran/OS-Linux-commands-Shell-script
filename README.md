# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT
<img width="448" height="183" alt="584615347-9e0c56b3-100d-4456-8b90-a491a89b564d" src="https://github.com/user-attachments/assets/2dc0c969-ddbd-4522-8336-e4cb5d7bf911" />



cat < file2
## OUTPUT
<img width="388" height="130" alt="584615992-9c6424e6-531a-4c7a-b39c-139137f405ba" src="https://github.com/user-attachments/assets/5b53496e-5518-4162-ac5a-553c51d2f420" />


# Comparing Files
cmp file1 file2
## OUTPUT
 <img width="420" height="44" alt="584616242-73155096-22b9-4f30-b667-6d4cc45346b0" src="https://github.com/user-attachments/assets/22d81cd7-1366-4bd3-8c11-2b8706739802" />

comm file1 file2
 ## OUTPUT

 <img width="486" height="283" alt="584616447-082f62cb-ce44-4087-a501-0f0c2a3eb27e" src="https://github.com/user-attachments/assets/a2bdd87f-d788-4ec5-a7f8-8acdc0f6d5b9" />

diff file1 file2
## OUTPUT

<img width="482" height="333" alt="584616617-c0058406-4829-47b9-a162-65767c591927" src="https://github.com/user-attachments/assets/5bb1f49d-652c-472d-9312-36614c9d1eef" />

#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```


cut -c1-3 file11
## OUTPUT

<img width="457" height="130" alt="584617601-ef620557-fe5f-49d2-989d-264f088d947c" src="https://github.com/user-attachments/assets/1b38e6c6-a722-4efa-9bd6-6ff570e302c9" />



cut -d "|" -f 1 file22
## OUTPUT

<img width="462" height="133" alt="584618128-27fea74e-2b2f-4d29-86e1-8bbfa720d718" src="https://github.com/user-attachments/assets/54351e0e-59cb-4ca5-bfb0-b92877cc7858" />


cut -d "|" -f 2 file22
## OUTPUT

<img width="634" height="157" alt="584617942-9b490796-ec03-499e-9e3a-f31d89c9e931" src="https://github.com/user-attachments/assets/eb6ea08a-e93c-4c78-82fc-c01afca12b3e" />

cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
 
grep Hello newfile 
## OUTPUT

<img width="447" height="72" alt="584623461-89d2de1d-8397-4c04-ad48-fe579d30e316" src="https://github.com/user-attachments/assets/c0ca546e-2df8-4e18-87c7-36abcd82ee28" />


grep hello newfile 
## OUTPUT

<img width="441" height="64" alt="584623268-3692d213-ddfd-4604-9b5f-e4fc282751cf" src="https://github.com/user-attachments/assets/2bad90ac-fb82-448e-ba75-ad39bcccedfc" />



grep -v hello newfile 
## OUTPUT


<img width="455" height="68" alt="584623641-7aed9548-c103-4228-98df-9786f880a330" src="https://github.com/user-attachments/assets/7beb33a7-66d5-4ebb-8cd7-31cb4311f387" />


cat newfile | grep -i "hello"
## OUTPUT

<img width="598" height="96" alt="584623773-741a205a-2606-4855-8a0d-e4fc98c47194" src="https://github.com/user-attachments/assets/861dc792-ce0d-480b-8b0c-b4b7161aa62c" />



cat newfile | grep -i -c "hello"
## OUTPUT

<img width="594" height="68" alt="584624015-c59f1a6d-f6a8-42ab-a5f5-327f52e76cdb" src="https://github.com/user-attachments/assets/5294a28f-87d2-4bec-a1c8-fadd3b93bc0e" />



grep -R ubuntu /etc
## OUTPUT

<img width="803" height="591" alt="584624261-6d115507-b661-447c-9483-f4df0e7d8f22" src="https://github.com/user-attachments/assets/05e0bba9-b2c9-4ffc-8d3d-65072eaf5f54" />


grep -w -n world newfile   
## OUTPUT
<img width="577" height="104" alt="584624352-6bd9d740-5afb-46a6-bf40-d35f5a2439f0" src="https://github.com/user-attachments/assets/72036b03-3ab8-418d-98ed-e99ed73d4139" />


cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```
egrep -w 'Hello|hello' newfile 
## OUTPUT
<img width="608" height="92" alt="584625327-237dd3e0-0c93-4157-a579-bef33c889285" src="https://github.com/user-attachments/assets/abb25fb2-bb14-415a-9fe6-db35c2c113fa" />



egrep -w '(H|h)ello' newfile 
## OUTPUT
<img width="540" height="131" alt="584625500-c6bfc372-000c-4a74-8b76-dacfa6f4f40d" src="https://github.com/user-attachments/assets/811bed15-2f3b-4743-9e0a-bd19a3299c22" />



egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT

<img width="591" height="83" alt="584900187-0c56968c-9889-4825-a37d-bf0f1391a944" src="https://github.com/user-attachments/assets/faa7ced7-7839-4468-a70b-cb3e07d28d53" />



egrep '(^hello)' newfile 
## OUTPUT

<img width="526" height="72" alt="584900406-ccb981ef-52a4-4dc5-ad15-23cb49d322a7" src="https://github.com/user-attachments/assets/93b63e70-be56-418d-950c-4424a39ddf67" />


egrep '(world$)' newfile 
## OUTPUT

<img width="572" height="121" alt="584900615-e547a220-127e-43ee-8ae2-aa0c5f71ae6e" src="https://github.com/user-attachments/assets/c534508a-d69e-4fdc-bf40-d7cae013841a" />


egrep '(World$)' newfile 
## OUTPUT
<img width="528" height="68" alt="584901078-d8b0d575-d9a0-44e7-bb6a-757d63221bb9" src="https://github.com/user-attachments/assets/cae6814e-3c92-4883-be72-5344931a5932" />


egrep '((W|w)orld$)' newfile 
## OUTPUT
<img width="624" height="126" alt="584901275-94a8e902-7662-4b6a-be46-31b48eb4ac4f" src="https://github.com/user-attachments/assets/7551ab4d-08d4-4845-badf-20ae0d28d49c" />



egrep '[1-9]' newfile 
## OUTPUT
<img width="480" height="79" alt="584901432-96647f9b-7450-4b64-b486-74650cf7d233" src="https://github.com/user-attachments/assets/16ce5470-ff77-4bed-8173-c3491286a814" />



egrep 'Linux.*world' newfile 
## OUTPUT

<img width="541" height="68" alt="584901667-347aa9a0-825e-40a9-b4e3-225debe55c53" src="https://github.com/user-attachments/assets/d9b6e89a-7566-4333-81b0-3538cc3862ae" />

egrep 'Linux.*World' newfile 
## OUTPUT
<img width="562" height="64" alt="584901879-3b011e95-2c26-4b4b-9333-649e6e693d5d" src="https://github.com/user-attachments/assets/0a63e5d1-8e20-4944-bbc9-12afdbc8e390" />


egrep l{2} newfile
## OUTPUT

<img width="469" height="89" alt="584902072-8e1d179b-e6c9-470c-82d4-12b8b1571a07" src="https://github.com/user-attachments/assets/02beb0f0-955d-42b5-b9f6-210f9787d64a" />


egrep 's{1,2}' newfile
## OUTPUT 

<img width="464" height="101" alt="584902299-10b4956c-6056-4724-bab8-6633005c7d7e" src="https://github.com/user-attachments/assets/d314ecb0-649b-455d-91e7-6e31138961f1" />

cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT

<img width="453" height="71" alt="584902786-6a084526-c363-4d07-81ae-6515ff5a1bd0" src="https://github.com/user-attachments/assets/bc85fc9c-5bed-4e86-ae50-14632f4c752a" />


sed -n -e '$p' file23
## OUTPUT

<img width="456" height="62" alt="584902980-dcae7e42-90d4-4bc3-bf45-bdf65b84c0b3" src="https://github.com/user-attachments/assets/f3597969-1f8e-4bb4-b986-c0eae36b3463" />


sed  -e 's/Ram/Sita/' file23
## OUTPUT

<img width="645" height="234" alt="584903176-582f62ba-4142-4017-9a17-a62b5d5e3c68" src="https://github.com/user-attachments/assets/8a4ae7da-615e-4604-a952-24b7bfaed78f" />


sed  -e '2s/Ram/Sita/' file23
## OUTPUT

<img width="641" height="224" alt="584903517-2e967a69-57e1-4c73-9763-631d1b9a31f7" src="https://github.com/user-attachments/assets/82fe76b3-2413-4a6d-8cfe-f0953ce993c0" />


sed  '/tom/s/5000/6000/' file23
## OUTPUT
<img width="619" height="224" alt="584903894-4b2475ad-ef84-4036-b06f-91f284ea9f7b" src="https://github.com/user-attachments/assets/1be53aef-4027-4978-876b-726228a7fbf1" />



sed -n -e '1,5p' file23
## OUTPUT

<img width="475" height="150" alt="584904135-dfd1af8d-08b4-4998-8b0d-84a2898956bc" src="https://github.com/user-attachments/assets/4ab77883-58d8-4a07-87c7-5914b469c7b5" />


sed -n -e '2,/Joe/p' file23
## OUTPUT

<img width="578" height="71" alt="584904566-ccec16fd-62ac-431a-ab2b-0cb378400121" src="https://github.com/user-attachments/assets/b605490e-117e-4ec8-87dd-e4bc7b9e0085" />



sed -n -e '/tom/,/Joe/p' file23
## OUTPUT
<img width="349" height="283" alt="584904845-e9e6b572-9e33-4efd-8f40-a0c5a8c610a5" src="https://github.com/user-attachments/assets/8938768c-2b2d-4b60-9859-1733b5250a2b" />



seq 10 
## OUTPUT

<img width="349" height="283" alt="584904845-e9e6b572-9e33-4efd-8f40-a0c5a8c610a5" src="https://github.com/user-attachments/assets/7a38d810-5467-449e-8065-8121be8e9168" />



seq 10 | sed -n '4,6p'
## OUTPUT


<img width="506" height="104" alt="584905056-9a81dc49-0731-4254-89ef-556072c318d0" src="https://github.com/user-attachments/assets/1f8fcbf0-f129-4bd8-b4ea-de0e373d9651" />

seq 10 | sed -n '2,~4p'
## OUTPUT

<img width="482" height="47" alt="584905342-79e3cd1c-dc0b-4168-9ddd-0338ec8f72c2" src="https://github.com/user-attachments/assets/64bb1b29-ae49-4edd-95e9-b92d5e712795" />


seq 3 | sed '2a hello'
## OUTPUT

<img width="462" height="136" alt="584905583-be6b07fe-18a9-4af9-9c2e-e2e66f9156ad" src="https://github.com/user-attachments/assets/6b2d2f7b-042c-4797-ba49-60b9e52d0cb3" />


seq 2 | sed '2i hello'
## OUTPUT

<img width="459" height="111" alt="584905917-784e356d-3135-4435-bae6-15b0133a9df7" src="https://github.com/user-attachments/assets/a2f700a9-63f2-4204-be8f-ed3ecfd96827" />

seq 10 | sed '2,9c hello'
## OUTPUT
<img width="485" height="110" alt="584906106-158a6d54-f6b5-40c1-b659-34460220dc97" src="https://github.com/user-attachments/assets/2d982bef-20bc-4d5d-8607-15c86185b8f9" />


sed -n '2,4{s/^/$/;p}' file23
## OUTPUT
<img width="630" height="120" alt="584906275-d5795899-5f90-4f0d-afc7-73a12d055675" src="https://github.com/user-attachments/assets/42981eb2-e512-4ca8-b31f-70de1feea9eb" />



sed -n '2,4{s/$/*/;p}' file23
<img width="518" height="104" alt="584906422-5d49983f-ab5e-490d-833c-67b10c7d8076" src="https://github.com/user-attachments/assets/5648bbdc-8e51-4a20-8585-9245c82a6697" />


#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT
<img width="360" height="133" alt="584906966-d2995e5e-1052-42ad-8003-347ede714ca3" src="https://github.com/user-attachments/assets/425b9b74-b3b6-4b9c-993b-a613d75e53e7" />


cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT

<img width="410" height="141" alt="584907560-a987b37d-aff1-4fd2-b689-e6391424716d" src="https://github.com/user-attachments/assets/f86c85b8-8dce-4414-9efb-90c8821c2c27" />


#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT
<img width="600" height="201" alt="584907742-b4b45bce-ba9c-4ce5-8b7a-c87f1c570e42" src="https://github.com/user-attachments/assets/27ce11ed-768a-4d47-9b76-352a1e374632" />

cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
cat urllist.txt | tr -d ' '
 ## OUTPUT

<img width="536" height="125" alt="584908644-a1aa089a-5478-4df6-b109-74bb0b64163f" src="https://github.com/user-attachments/assets/d7ed3b36-1fd4-4ea2-9336-8cba249a3854" />

 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT

<img width="653" height="102" alt="584908858-6d8b4f49-443c-4f48-aba1-78bdb67addfa" src="https://github.com/user-attachments/assets/c126a552-c2df-461b-92fa-f24516154482" />


#Backup commands
tar -cvf backup.tar *
## OUTPUT

<img width="507" height="198" alt="584909046-e03dcf52-27f2-4166-8053-7c77abd9d4cc" src="https://github.com/user-attachments/assets/8de1621f-5cdc-4c6d-a5b0-55ec73b3ac86" />

mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT
<img width="719" height="200" alt="584909465-dc1c9ef8-bde6-41c9-9677-bec45168a947" src="https://github.com/user-attachments/assets/0227fbb5-770f-47c0-b6a4-a335568d6da9" />


tar -xvf backup.tar
## OUTPUT
<img width="572" height="196" alt="584909631-5718f792-82e2-4f08-a9d2-58383004e1c9" src="https://github.com/user-attachments/assets/728f6897-20e2-40cb-99df-7ed3380db144" />

gzip backup.tar

ls .gz
## OUTPUT
 
gunzip backup.tar.gz
## OUTPUT
<img width="390" height="38" alt="584910042-34063d8b-4eec-44b1-b464-9aa0563f087e" src="https://github.com/user-attachments/assets/ec5963d0-f191-4bce-9a98-3b8857fd66cd" />

 
# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 
cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT
<img width="521" height="118" alt="584911169-546c288a-5a71-4dda-8014-0a35b4ade053" src="https://github.com/user-attachments/assets/bac7a905-f024-4f4a-a978-cd7b4a2319fd" />


cat < scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
 ```

cat scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT
<img width="669" height="640" alt="584912047-54635bc2-972c-4aa1-876e-64de4f26cd13" src="https://github.com/user-attachments/assets/9a3e19cb-4c6c-4fb8-a3a7-765905de602d" />

 
ls file1
## OUTPUT
<img width="691" height="540" alt="584912285-2a12334e-e0be-4e12-9ca8-36a781d4717a" src="https://github.com/user-attachments/assets/164015b3-dbf8-4919-ab48-5a4dfd6a1493" />

echo $?
## OUTPUT 
<img width="418" height="45" alt="584912472-27b0d70e-ac5c-4fba-a319-7abfbf18636a" src="https://github.com/user-attachments/assets/90c5fecc-0738-4bcd-97ba-afd36213041c" />

./one
bash: ./one: Permission denied
 
echo $?
## OUTPUT 
 <img width="420" height="43" alt="584912817-8d6eb55a-e53d-43af-a775-68d6d75af736" src="https://github.com/user-attachments/assets/d6c2b187-2682-4901-9e14-5ebef7e6cc28" />

abcd
 
echo $?
 ## OUTPUT
<img width="420" height="43" alt="584912817-8d6eb55a-e53d-43af-a775-68d6d75af736" src="https://github.com/user-attachments/assets/eeef895d-f95e-4f1a-a20e-3a0cc075827a" />


 
# mis-using string comparisons

cat < strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```

##OUTPUT

<img width="507" height="214" alt="584913997-82afaff1-e0af-4eea-b738-08d01a207aff" src="https://github.com/user-attachments/assets/edddaac4-7ccc-4d14-94bb-0a80d4aee7ca" />


chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT

<img width="462" height="50" alt="584914188-db21d1af-b7fc-4288-a137-ddf52cc9c012" src="https://github.com/user-attachments/assets/db6f5a2f-54fd-4526-87f7-fc5ffc603307" />

# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT
<img width="461" height="58" alt="584916242-e7fb119d-d32a-45c4-9a00-be3d8155771f" src="https://github.com/user-attachments/assets/50757272-9c87-49a7-8dcc-edf22558a518" />

# check if with file location
cat>ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```
cat ifnested.sh 
```
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

./ifnested.sh 
## OUTPUT
<img width="454" height="93" alt="584918980-4344a815-ac14-4823-a663-1c39f223c30e" src="https://github.com/user-attachments/assets/acc8067a-8e6c-48b9-8a9f-25fff9849155" />



# using numeric test comparisons
cat > iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
```


cat iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
##OUTPUT

# check if a file
cat > ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```

cat ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
##OUTPUT

# looking for a possible value using elif
cat elifcheck.sh 
```bash
\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT

# using the case command
cat >casecheck.sh 
```bash
case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 
 
cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh
 
 
cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
 
 
 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh
 
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 
 
cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 
 
cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT
cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh
$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam

## OUTPUT


cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT

cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT

cat fornested1.sh 
```bash
#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT

 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```
## OUTPUT

$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 
 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT
 
cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT


 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT



$ ./exread1.sh 
 
cat funcex.sh
```bash
#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
```
## OUTPUT
 ./funcex.sh 

 
 ./funcex.sh 1 2

 
cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
$ ./argshift.sh 1 2 3
 
 cat argshift1.sh
```bash
 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
```
$ chmod 777 argshift.sh
## OUTPUT
$ ./argshift.sh 1 2 3
 
cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT
 ./argshift.sh 1 2 3
 
 
cat > nc.awk
```bash
BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
 ```
cat>data.dat
```bash
bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
```
awk -f nc.awk data.dat
## OUTPUT 
 
cat > palindrome.sh
```bash
#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
```
## OUTPUT 


# RESULT:
The Commands are executed successfully.
