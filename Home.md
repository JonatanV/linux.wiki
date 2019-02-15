# Commands för Linux 
## shutdown
*   --help      Show this help
* -H --halt      Halt the machine
*  -P --poweroff  Power-off the machine
*  -r --reboot    Reboot the machine
*  -h             Equivalent to --poweroff, overridden by --halt
*  -k             Don't halt/power-off/reboot, just send warnings
*     --no-wall   Don't send wall message before halt/power-off/reboot
*  -c             Cancel a pending shutdown
## cd
* Change the current directory to DIR.  The default DIR is the value of the
    HOME shell variable.
    
* The variable CDPATH defines the search path for the directory containing
  DIR.  Alternative directory names in CDPATH are separated by a colon (:).
  A null directory name is the same as the current directory.  If DIR begins
  with a slash (/), then CDPATH is not used.
    
* If the directory is not found, and the shell option `cdable_vars' is set,
  the word is assumed to be  a variable name.  If that variable has a value,
  its value is used for DIR.
    
* Options:
  -L	force symbolic links to be followed: resolve symbolic
    		links in DIR after processing instances of `..'
  -P	use the physical directory structure without following
    		symbolic links: resolve symbolic links in DIR before
    		processing instances of `..'
  -e	if the -P option is supplied, and the current working
    		directory cannot be determined successfully, exit with
    		a non-zero status
  -@	on systems that support it, present a file with extended
    		attributes as a directory containing the file attributes
    
  The default is to follow symbolic links, as if `-L' were specified.
  `..' is processed by removing the immediately previous pathname component
  back to a slash or the beginning of DIR.
## passwd
*  -a, --all                     report password status on all accounts
*  -d, --delete                  delete the password for the named account
*  -e, --expire                  force expire the password for the named account
*  -h, --help                    display this help message and exit
*  -k, --keep-tokens             change password only if expired
*  -i, --inactive INACTIVE       set password inactive after expiration
                                to INACTIVE
*  -l, --lock                    lock the password of the named account
*  -n, --mindays MIN_DAYS        set minimum number of days before password
                                change to MIN_DAYS
*  -q, --quiet                   quiet mode
*  -r, --repository REPOSITORY   change password in REPOSITORY repository
*  -R, --root CHROOT_DIR         directory to chroot into
*  -S, --status                  report password status on the named account
*  -u, --unlock                  unlock the password of the named account
*  -w, --warndays WARN_DAYS      set expiration warning days to WARN_DAYS
*  -x, --maxdays MAX_DAYS        set maximum number of days before password
                                change to MAX_DAYS
## more
* Usage:
  more <file>

* -d          display help instead of ringing bell
* -f          count logical rather than screen lines
* -l          suppress pause after form feed
* -c          do not scroll, display text and clean line ends
* -p          do not scroll, clean screen and display text
* -s          squeeze multiple blank lines into one
* -u          suppress underlining
* -<number>   the number of lines per screenful
* +<number>   display file beginning from line number
* +/<string>  display file beginning from search string match

*  -V, --version  display version
## cat
* Usage: cat [OPTION]... [FILE]...
  Concatenate FILE(s) to standard output.

* With no FILE, or when FILE is -, read standard input.

*  -A, --show-all           equivalent to -vET
*  -b, --number-nonblank    number nonempty output lines, overrides -n
*  -e                       equivalent to -vE
*  -E, --show-ends          display $ at end of each line
*  -n, --number             number all output lines
*  -s, --squeeze-blank      suppress repeated empty output lines
*  -t                       equivalent to -vT
*  -T, --show-tabs          display TAB characters as ^I
*  -u                       (ignored)
*  -v, --show-nonprinting   use ^ and M- notation, except for LFD and TAB
*      --help     display this help and exit
*      --version  output version information and exit

* Examples:
  cat f - g  Output f's contents, then standard input, then g's contents.
  cat        Copy standard input to standard output.

 

  