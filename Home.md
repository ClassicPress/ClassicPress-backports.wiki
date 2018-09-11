Welcome to the ClassicPress-Bots wiki!

This is a Laravel web application that helps with various tasks related to managing the ClassicPress code.

It requires a copy of the ClassicPress repository to be set up at `storage/app/repos/ClassicPress/ClassicPress` on the server, with some specific configuration:

```
mkdir -p storage/app/repos/ClassicPress/ClassicPress
cd storage/app/repos/ClassicPress/ClassicPress
git clone https://github.com/ClassicPress/ClassicPress.git .
git remote add upstream https://github.com/WordPress/wordpress-develop.git
git fetch upstream
git checkout -b wp-4.9 --track upstream/4.9
git checkout -b wp-trunk --track upstream/master
```

In order to use the app beyond a purely read-only capacity, you'll need to log in using your GitHub account.  Permissions for write operations in the app are based on having write permissions on GitHub.