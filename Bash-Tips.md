Tips for being more productive on the terminal

1. Use `&&` to execute two commands sequentially where the second command depends on the first one succeeding.
   
   E.g. to commit and then push but push only if commit succeeds:

       git commit -m "foo" && git push # only push if commit succeeds

2. Use `Ctrl` `R` to search through terminal history. See [this video](https://www.youtube.com/watch?v=H0tUtzx2xX8) for more information.