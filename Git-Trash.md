The soft alternative to git clean. Moves all unstaged files to the .trash directory for later review.

First to have this command work you need to add the .trash directory to the local or global .gitignore. If you don't do that git trash will try to remove the .trash folder as well.

```
echo ".trash" >> .gitignore
```
Now add the trash git shortcut to your global aliases list:

```
git config --global alias.trash '!mkdir -p .trash && git ls-files --others --exclude-standard | xargs mv -f -t .trash'
```
And you're done. Now you can run git trash in your root of git repository and all unstaged files will be moved to the .trash subdirectory.