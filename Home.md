Welcome to the olaFlow wiki!

# FAQs

## How can I install olaFlow for all users?
By default *olaFlow* is installed in the local user directories (`$FOAM_USER_LIBBIN`, `$FOAM_USER_APPBIN`).

If you need to make olaFlow available for all users, you can change the directories above for `$FOAM_LIBBIN` and `$FOAM_APPBIN` in all the files named *files* inside the *Make* folders. You can do this automatically running the following lines from the *olaFlow* installation folder:

```bash
find . -name "files" -print -exec sed -i 's/FOAM_USER_LIBBIN/FOAM_LIBBIN/g' {} \;
find . -name "files" -print -exec sed -i 's/FOAM_USER_APPBIN/FOAM_APPBIN/g' {} \;
```

Please note that this might require sudo access, depending on how OpenFOAM was installed.