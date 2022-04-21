Git aliases are a great way to speed up your Git productivity by aliasing existing commands or complex commands to shorter ones.

## Aliases to save a few keystrokes
```sh
git config --global alias.br branch
git config --global alias.co checkout
git config --global alias.st status
```

## Aliases for visualizing Git tree

### `git viz`
This alias shows how all the Git commits are related in a graph form.

```sh
git config --global alias.viz 'log --graph --oneline --decorate --all'
```

![image](https://user-images.githubusercontent.com/8023233/138984226-3ff43733-ff8e-4d06-b0d3-be1f99d73aab.png)

### `git xl`
This alias is similar to `git viz` except that:
- The author is displayed.
- The commit message shows up on a separate line (helps with smaller screen widths)
- The commits present in both `main` and your current branch are excluded.

```sh
git config --global alias.xl "log --graph --decorate  --pretty='format:%C(auto)%h %an%d%n%s' --all --ancestry-path main... --boundary"
```
![image](https://user-images.githubusercontent.com/8023233/138984546-23cbe39e-8937-48f1-bc55-078f012e7b2e.png)