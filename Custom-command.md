### Support for custom commands
You are allowed to use your own command that will produce diff from the repository. To do so create `command.json` file and
save it in Gipter home folder. Here is the example content:
```
{
    "vcs": "GIT",
    "command": "git log --patch --all --author=\"PreCyz\" --since ${startDate} --until ${endDate}",
    "commandList": ["git", "log"]
}
```
There are few rules to follow:
1. Only the `command` attribute is mandatory. It contains command written as string.
2. You can use `commandList` and split the command into words. It will simplify work for Gipter.
3. If you use both then `command` has higher priority.
4. You can use placeholders as long as they are exactly the same as the [parameters](https://github.com/PreCyz/GitDiffGenerator/wiki/Parameters) supported by Gipter. 
5. Full list of placeholders: 
```
author, gitAuthor, mercurialAuthor, svnAuthor, committerEmail, startDate, endDate
```
6. If you want to use placeholder then surround the placeholder with `${` at the beginning and `}` at the end. You can see the example in attached json file.

Note: If you enter the author with the space inside, make sure that you surrund the value with `"`. Here is an example: `author=\"Obi Wan Kenobi\"`.