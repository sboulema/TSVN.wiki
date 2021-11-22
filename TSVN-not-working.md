### Problem:
* When click anything on TSVN menu it does nothing, no error, no action, nothing, "Missing Solution Directory Location" or "Missing Working Copy Root Path" error. 
* The Pending Changes window does not show any pending changes even when there are pending changes

### Solution:

### TSVN

- Verify the 'Working Copy Root Path' is correctly set
- Verify the path set is local and absolute

### TortoiseSVN

Did you install TortoiseSVN with the client tools?

![Client tools](https://i.stack.imgur.com/31I6E.jpg)

If not, reinstall/modify TortoiseSVN and restart Visual Studio

### SVN

Check that 'svn info' returns the correct 'Working Copy Root Path'

### Documentation:

In order for TSVN to work it needs to know the 'Working Copy Root Path' from which all svn command will be executed. The TSVN will try to automatically determine the path or you can set it manually.

Automatic:

- Get the path of the current opened file or solution
- Call 'svn info' from that directory
- Parse the value of the 'Working Copy Root Path' line

Manual:

- Set the path via TSVN -> Windows -> Options
- Manually set value will override any automatically determined path

![Options](https://i.imgur.com/tJDmfHp.png)