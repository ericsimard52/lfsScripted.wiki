Welcome to the lfsScripted wiki!
This bash scripted framework will make it much easier to compile LFS.
This is still in development. I appreciate any tester and feedbacks but not recommended for new LFS builders.
To use it, first define and prepare your Lfs partitions and create the file system on them.
The script does not handle this yet.
Once the above is completed, clone this repo in your home directory.
Edit etc/pkm.conf to suit the needs of you system. pkm.conf should have enough comments in it to guide you.
Then proceed to edit pkm.sh There is 2 line at the top that needs adjusting. devBase & configFile

After the edits are done, run pkm.sh as normal user, you will be asked for you password.
Partition will be mounted, checks will be done lfs user and environment will be created, source files will be downloaded and md5sum done.
After startup is completed, quit
I recommend setting lfs in sudoers with NOPASSWD.
Remove it after, I have not tested with without NOPASSWD yet, if you do let me know how it works.
Now: su - lfs
You have to adjust pkm.conf and pkm.sh again. Sorry will get that fixed soon.
you can then run pkm.sh
First loadpkg versionCheck and run depcheck. Your host system will be check to see if it meets requirement.
NOTE: Perl is problematic to check proper version. Issue is known.
I then recommend following the book, and build away.
To load a package, type loadpkg then enter pkg name.
type listtask to see the list of task needed to be run in order.