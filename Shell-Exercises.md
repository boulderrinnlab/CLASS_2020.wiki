Here are some of the Exercises for [Ch. 3 of Bioinformatics Data Skills](https://github.com/vsbuffalo/bds-files/tree/master/chapter-03-remedial-unix)

If you're totally new to Unix, check out this [page of commands](http://mally.stanford.edu/~sr/computing/basic-unix.html)

Try the following command sequence:
```
cd
pwd
ls -al
cd .
pwd     (where did that get you?)
cd ..
pwd
ls -al
cd ..
pwd
ls -al
cd ..
pwd     (what happens now)
cd /etc
ls -al | more
cat passwd
cd -
pwd
```

###### January 22 Sorting hat 

---
### beginner version (JR *~* )

```
plist=(1 2 3 4 5)
for i in ${plist[@]}; do
    echo "$i"
done > file.txt
cat file.txt file.txt > file2.txt
cat file2.txt file.txt > file3.txt
paste -d ' ' file3.txt bchm.csv 
```
---
### advanced version
```
#!/bin/bash

awk -F "," '{print $1}' bchm_5631_enrollment.csv | tail -n +2 > names.txt

num_students=$(cat names.txt | wc -l)

RANDOM=45208908
echo -n "" > random_list.txt
for i in `seq $num_students`
do
	echo $RANDOM >> random_list.txt
done

paste -d',' random_list.txt names.txt > names_w_random.txt

sort -t" " -n -k2 names_w_random.txt > names_sorted.txt

awk '{print} NR %3 == 0 { print "" }' names_sorted.txt
```
---

## Share data across computers
Goal: connect to another computer and copy a file from it.

```
ssh
scp 
hostname
whoami 
```

## All your data are belong to us
Goal: Make a for loop to grab all TFs with script from todays class


## SSH Key connect for Git
#Generating a shh key to login 
```
cd .ssh
ssh-keygen -t rsa
```

#RSA crypto algo
#id_rsa private key
#id_rsa.pub public key

```
cat id_rsa.pub
```

