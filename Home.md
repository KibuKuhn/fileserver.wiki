**HwoTo**

Assume, _/var/public _ is the upload folder:

java  -jar fileserver-{build-version}.jar --downloadPaths=/path/to/some/folder,/path/to/some/other/folder --uploadPath=/var/public

To change the default log directory:

java -logDir={my_log_dir} -jar ... see above