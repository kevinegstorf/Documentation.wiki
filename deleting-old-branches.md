#Example
```bash
git branch | egrep -v "(^\*|master|develop|task\/RM-2549)" 
```

```bash
git branch | egrep -v "(^\*|master|develop|task\/RM-2549)" | xargs git branch -D
```