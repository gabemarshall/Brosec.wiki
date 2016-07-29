### Brosec FTP Auxiliary Module


The Brosec FTP module will create a simple FTP server and can be initiated by running ```bros ftp``` from the command line.

This will start an anonymous ftp server on port 2121.

![](http://imgur.com/WP4XIxv.png)

If you want to change the port, simply enter ```bros ftp <port>```

If you'd like to require credentials, you can do so via the command line ```bros ftp --username=foo --password=bar```

#### Security Notice

######  The Brosec ftp module is not intended to be secure and should be used only in cases when you need a quick and dirty solution. Please use wisely.
