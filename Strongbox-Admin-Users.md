Only specified users have access to the the Strongbox security system Reports and Member Management Module, located at http://YOURSITE.example.com/sblogin/report/ .

Admin usernames and passwords are stored in a password file:

    cgi-bin/sblogin/.htpasswd_admin

separate from other users

    adminuserame:$1$cvpG6XT$Exgl8lrP9o2GNEnomtXUl1
    second-admin:$1$XoITj8R$y05Hjrd3JvCgEWZtaAPwG.

This password file has two fields separated by the colon character:
* username
* hashed password, any hash supported by the [crytp() function](https://en.wikipedia.org/wiki/Crypt_(C)) (see: https://perldoc.perl.org/functions/crypt.html)

You can generate your own password hashes by using a terminal in any environment with Perl installed (any Linux or Mac computer):

     perl -le '$r .= sprintf("%x", rand 16) for 1..8; print crypt("password", "\$1\$". $r)'

this will generate MD5-[salted](https://en.wikipedia.org/wiki/Salt_(cryptography)) hashes, just replace the word `password` for your password, example output:

     perl -le '$r .= sprintf("%x", rand 16) for 1..8; print crypt("Super123Secure", "\$1\$". $r)'
     $1$375f993f$lWUdAP.q/PAtbN1cH5A4w1

Alternatively you can add [this script](https://github.com/comglobalit/strongbox/blob/master/extra/cgi-bin/adminpass.cgi) to your /cgi-bin/ folder (don't forget to change permissions to 755) to generate the hashes via web. 

## Remarks
* Do NOT share your admin credentials, Strongbox is designed to STOP password sharing to protect your site, every site administrator has to have its own admin username
* For security reasons, FTP/shell access is needed to edit the admin password file.
* Avoid having repeated usernames in both admin password files and normal user databases/password files.
* Do not “test” your customers’ credentials