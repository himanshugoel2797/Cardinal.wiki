This page describes the design principles behind the Cardinal operating system.
The main principle behind the design is that every service is a filesystem. Additionally, each process has its own view of the filesystem, this is to be used to enforce access permissions. 

A service provider is the basic unit for adding functionality to the OS. A service provider is essentially a user space file system driver. Service providers register with the file system server to provide their service.

Finally, directories can be virtually merged (similar to Plan9 union directories), this is to be used instead of environment variables. Union directories are setup by creating an instance of a service provider that performs these computations.

/proc contains process information, each process gets its own filesystem in /proc.  
Each filesystem defines the following:  
/fs - A virtual mapping to the process's view of the filesystem  
/pwd - A file that can be read/written to change the working directory of the process.  
/info - A file that can be read to get information about the process such as its name and memory usage  
/signal - A directory that contains files representing each signal that can be sent, writing to the files raise the related signal  
