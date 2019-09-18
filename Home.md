Welcome to the courtengine wiki!


## Tips for running via command line on MacOS

Make sure your Love2D application is in your /Applications/ folder, and add the following line to your `~/.bash_profile` to use the `love` command in the terminal: 

(NOTE: you may have to create `~/.bash_profile` yourself, as it may not already exist. For more information see https://love2d.org/wiki/Getting_Started)

```
alias love="/Applications/love.app/Contents/MacOS/love"
```

Then, run the following to start the game from the beginning (while terminal is in the directory of the main.lua file):

```
love .
```


When running in the command line, there are optional arguments that you can pass in that may be useful for testing the game.

For example, you can pass in a script file as an argument to test it out directly:

```
love . script "scripts/[scriptname].script"
```

You can also run the following to skip a specific number of events:

```
love . skip [number of events to be skipped]
```

You can even combine both at the same time, like this:

```
love . script "scripts/e1s1.script" skip 50
```