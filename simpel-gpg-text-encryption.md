create a file
```
secret.txt
```

encrypt it to be openend by recipient

```
 gpg --output secret.text.gpg --encrypt --recipient test@test.com secret.txt
```

opening file by recipient

```
gpg --output secret.text --decrypt secret.text.gpg
```
