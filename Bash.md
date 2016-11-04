# Current Bash Version

```bash
$ echo $BASH_VERSION
```

See [Stackoverflow.com: How can I get iTerm to use the newer version of bash that brew shows? Change a user's shell on OSX](http://stackoverflow.com/questions/23059662/how-can-i-get-iterm-to-use-the-newer-version-of-bash-that-brew-shows-change-a-u):

> `bash --version` (or `bash -version`) will NOT report the CURRENT shell's version, but the version of the bash executable that comes FIRST IN THE $PATH.

# Double Colons (`::`) in Function Names

See [owigger-snippets.blogspot.com: double colons in Bourne Shell function names](http://owigger-snippets.blogspot.com/2012/05/double-colons-in-bourne-shell-function.html):

> Bourne shell does not like double colons ("::") in identifiers. Other shells, e.g. bash, have no problems with them, and programmers like to use them for generating a pseudo-namespace look.
>
> A problem arises when I want to write an include file that works for both, bash and sh.
>
> Here is a workaround that lets me define function names in Bourne Shell with double colons in their name:
>
> ```bash
> function foo__bar() {
>  ...
> }
>
> alias foo::bar=foo__bar
> ```
