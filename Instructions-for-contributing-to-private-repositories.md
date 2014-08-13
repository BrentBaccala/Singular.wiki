If you have other people (e.g. students) which contribute to your private respository via pull requests, you have to be careful not to change your commit history. You should avoid to use `git pull --rebase` to avoid having to use `git push -f`. In general, you should proceed as follows:

* The student should clone your repository by

  `git clone https://github.com/YOURGITNAME/Sources.git`