If you have other people (e.g. students) which contribute to your private respository via pull requests, you have to be careful not to change your commit history. You should avoid to use `git pull --rebase` to avoid having to use `git push -f`. In general, you should proceed as follows:

* The student should clone your github repository by

  `git clone https://github.com/YOURGITNAME/Sources.git`

* The student should add the main github Singular repository as a remote by

  `git remote add originsingular https://github.com/Singular/Sources.git`

* The student should add his own github repository as

  `git remote add myorigin https://github.com/STUDENTSGITNAME/Sources.git` 

*  The student should update relative to your repository via

  `git pull --rebase origin spielwiese`

*  The student should update relative to the main Singular repository via

   `git pull --rebase originsingular spielwiese`

*  The student should upload his changes to his own repository via

    `git push myorigin spielwiese`

*  The student should send a pull request to your repository. Make sure that when you accept and merge the pull request your repository is up to date relative to the main singular repository (the student repository must not by more recent).

*  You should update your local repository relative to the main Singular repository only via

   `git pull origin spielwiese`

   Do not use rebase.

*  You should update your local repository relative to your github repository only via

   `git pull myorigin spielwiese`

   Do not use rebase.

