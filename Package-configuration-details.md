Each package need a folder in etc/ (not /etc/) 
The folder needs to contain at least a package.conf (example versionCheck.conf)
Plus each of the required source script
* depcheck
* preconfig
* config
* compile
* check
* preinstall
* install
* preimplement (To be used for post install code)
Implementation is not ran when building temp toolchain

versionCheck.conf has the following:
tf:Tar file (Compressed source package)
sdn:source directory name (Name of the uncompressed base directory for the package.)
hasBuildDir:1 (0=true, 1=false)
tasks:depcheck,preconfig,config, .... (All required task. This is used to listtask and autoinstall)
 