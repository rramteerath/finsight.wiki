In a terminal run

1. apm install atom-ctags  
2. Go to Preferences -> Packages -> atom-ctags -> Settings
3. Add `--exclude=node_modules`
4. Restart atom (sometimes twice)  
5. Open a file in your project  
6. Context menu - rebuild ctags  

Go to declaration should now work for most places.

On OSX...
- Go to declaration: alt-cmd-down
- Return from declaration: alt-cmd-up
