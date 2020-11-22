* Tired of running tests on `git push` when you're sure you didn't touch relevant files? Run `git push --no-verify` instead to skip the tests.
* Create Git aliases for things you do often, e.g. `git co` instead of `git checkout`:
  ```sh
  git config alias.br branch
  git config alias.co checkout
  git config alias.pushhh 'push --no-verify'
  git config alias.st status
  git config alias.viz 'log --graph --oneline --decorate --all'
  ```