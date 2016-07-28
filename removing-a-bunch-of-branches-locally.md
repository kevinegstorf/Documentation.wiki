
```shell
git branch -l > tmp.txt
vi tmp.txt
cat tmp.txt
cat tmp.txt | xargs git branch -D
git branch -l
git pull
rm tmp.txt
git branch -l
git branch -D tmp.txt
git branch -D develop
git branch -D release/beta
```