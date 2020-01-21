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



## January 22 Sorting hat 

---
### beginner version (JR *~* )

```
plist=(1 2 3 4 5)
for i in ${plist[@]}; do
    echo "$i"
done > file.txt
cat file.txt file.txt > file2.txt
cat file2.txt file.txt > file3.txt
Tail -n +2 BCHM-5631-800.csv > class.list.txt
paste -d ' ' file3.txt class.list.txt 
```
---
### advanced version
```
#!/bin/bash

awk -F "," '{print $1}' BCHM-5631.csv | tail -n +2 > last_names.txt

num_students=$(cat last_names.txt | wc -l)

#RANDOM=$$
RANDOM=45208908
echo -n "" > random_list.txt
for i in `seq $num_students`
do
	echo $RANDOM >> random_list.txt
done

paste -d',' random_list.txt last_names.txt > last_w_random.txt

sort -t" " -n -k2 last_w_random.txt > last_sorted.txt

awk ' {print;} NR %3 == 0 { print ""; }' last_sorted.txt
```
---



