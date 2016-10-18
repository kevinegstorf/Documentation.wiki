Creating new ssh key which you can name yourself

```
ssh-keygen -b 4096
```
It outputs
```
Generating public/private rsa key pair.
Enter file in which to save the key (YOURPATH/.ssh/id_rsa):
```
So now you can name your key like yourname@something

copy key:

```
pbcopy < ~/.ssh/id_dsa.pub
```

adding key to Github

``` 
ssh-add ~/.ssh/id_rsa
```