### Problem:
When click anything on TSVN menu it does nothing, no error, no action, nothing. If I click TSVN and then click the sub TSVN menu I can get some of those operations to work. 

### Solution:

**TortoiseSVN**

Did you install TortoiseSVN with the client tools?

![Client tools](https://i.stack.imgur.com/31I6E.jpg)

If not, reinstall/modify TortoiseSVN and restart Visual Studio

**Debug build**

If the above solution does not solve the problem, please install a debug build of TSVN: [Download](https://github.com/sboulema/TSVN/releases/tag/v3.8-beta.1)

This build will show more logging:

![debug](https://camo.githubusercontent.com/53ec95a331cfcfa064b0d284128b177b502c782c/687474703a2f2f692e696d6775722e636f6d2f387149515532742e706e67)

Please create an issue with this logging info, so I can better debug your issue.
