Welcome to the ClassicPress-Bots wiki!

This is a Laravel web application that helps with various tasks related to managing the ClassicPress code.

It requires a copy of the ClassicPress repository to be set up at `storage/app/repos/ClassicPress/ClassicPress` on the server, with remotes as follows:

```
mkdir -p storage/app/repos/ClassicPress/ClassicPress
cd storage/app/repos/ClassicPress/ClassicPress
git clone https://github.com/ClassicPress/ClassicPress.git .
git remote add upstream https://github.com/WordPress/wordpress-develop.git
```

In order to use the app beyond a purely read-only capacity, you'll need to log in using your GitHub account.  Permissions for write operations in the app are based on a whitelist of GitHub user IDs.

Updating the commit data the app uses currently needs to be done manually.  Here's how (from within a `ClassicPress/ClassicPress` repo copy):

```
git remote add upstream https://github.com/WordPress/wordpress-develop.git
git fetch upstream
git push origin upstream/master:wp-trunk
git push origin upstream/4.9:wp-4.9
git push origin upstream/5.0:wp-5.0
```