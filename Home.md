Welcome to the courtengine wiki!


## Tips for running via command line

Add the following line to your `~/.bash_profile`:

```
alias love="/Applications/love.app/Contents/MacOS/love"
```

Then, run the following to start from the beginning (while cd'ed into the root folder):

```
love .
```

You can also run the following to skip a specific number of events:

```
love . script "scripts/e1s1.script" skip 50 // whatever number you want
```