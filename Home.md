Welcome to the TestFirstRepo wiki!
Pushing first commit from command line

F:\>cd ang

F:\ang>git init
Initialized empty Git repository in F:/ang/.git/


F:\ang>git add Script.js

F:\ang>git add HTMLPage.html

F:\ang>git add *.js
warning: LF will be replaced by CRLF in angular.min.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/boot.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/console.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/jasmine-html.j
s.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/jasmine.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/spec/PlayerSpec.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/spec/SpecHelper.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/src/Player.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/src/Song.js.
The file will have its original line endings in your working directory.

F:\ang>git commit -m "firt commit"

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'preeti@preeti-PC.(none)')

F:\ang>git config --global user.email "sekhar.shrivastava@gmail.com"

F:\ang>git config --global user.name "Sekhar Shrivastava"

F:\ang>git commit -m "firt commit"
[master (root-commit) 538a410] firt commit
warning: LF will be replaced by CRLF in angular.min.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/boot.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/console.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/jasmine-html.j
s.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/lib/jasmine-2.4.1/jasmine.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/spec/PlayerSpec.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/spec/SpecHelper.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/src/Player.js.
The file will have its original line endings in your working directory.
warning: LF will be replaced by CRLF in jasmine/src/Song.js.
The file will have its original line endings in your working directory.
 11 files changed, 4702 insertions(+)
 create mode 100644 HTMLPage.html
 create mode 100644 Script.js
 create mode 100644 angular.min.js
 create mode 100644 jasmine/lib/jasmine-2.4.1/boot.js
 create mode 100644 jasmine/lib/jasmine-2.4.1/console.js
 create mode 100644 jasmine/lib/jasmine-2.4.1/jasmine-html.js
 create mode 100644 jasmine/lib/jasmine-2.4.1/jasmine.js
 create mode 100644 jasmine/spec/PlayerSpec.js
 create mode 100644 jasmine/spec/SpecHelper.js
 create mode 100644 jasmine/src/Player.js
 create mode 100644 jasmine/src/Song.js

F:\ang>git remote add origin https://github.com/Sekhar1980/TestFirstRepo.git

F:\ang>git push -u origin master
Username for 'https://github.com': sekhar1980
Password for 'https://sekhar1980@github.com':
Counting objects: 18, done.
Delta compression using up to 2 threads.
Compressing objects: 100% (17/17), done.
Writing objects: 100% (18/18), 82.77 KiB | 0 bytes/s, done.
Total 18 (delta 0), reused 0 (delta 0)
To https://github.com/Sekhar1980/TestFirstRepo.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.

F:\ang>