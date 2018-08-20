## git clean
This is the built-in command to clean up the untracked files. Be careful with this one, it deletes files permanently!

Always add -n or --dry-run options to preview the damage you'll do! 
- If you just clean untracked files, run `git clean -f`
- If you want to also remove directories, run `git clean -f -d`
- If you just want to remove ignored files, run `git clean -f -X`
- If you want to remove ignored as well as non-ignored files, run `git clean -f -x`

Note, that there is -f / --force option in each example, this is because of default configuration of git: If the git configuration variable clean.requireForce is not set to false, git clean will refuse to run unless given -f or -n.