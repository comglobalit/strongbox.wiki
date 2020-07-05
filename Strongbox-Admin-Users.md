Only specified users have access to the the Strongbox security system Reports and Member Management Module, located at http://YOURSITE.example.com/sblogin/report/ .

Admin usernames and passwords are stored in a password file:

    cgi-bin/sblogin/.htpasswd_admin

separate from other users

    adminuserame:$1$cvpG6XT$Exgl8lrP9o2GNEnomtXUl1
    second-admin:$1$XoITj8R$y05Hjrd3JvCgEWZtaAPwG.

This password file has two fields separated by the colon character:
* username
* hashed password, any hash supported by the [crytp() function](https://en.wikipedia.org/wiki/Crypt_(C))

You can generate your own password hashes by using a terminal in any environment with Perl installed (any Linux or Mac computer):

     perl -le '$r .= sprintf("%x", rand 16) for 1..8; print crypt("password", "\$1\$". $r)'

just replace the word password for your password, example output:

     $ perl -le '$r .= sprintf("%x", rand 16) for 1..8; print crypt("password", "\$1\$". $r)'
     $1$43e9d00b$wT5Af54p2bHG6SPWEqt9Q.

## Remarks
* Do NOT share your admin credentials, Strongbox is designed to STOP password sharing to protect your site, every site administrator has to have its own admin username
* For security reasons, FTP/shell access is needed to edit the admin password file.
* Avoid having repeated usernames in both admin password files and normal user databases/password files.
* Do not “test” your customers’ credentials