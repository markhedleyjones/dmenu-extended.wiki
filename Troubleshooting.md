# Unicode errors when scanning
If cache scanning fails with an error such as:
    
    UnicodeDecodeError: 'ascii' codec can't decode byte 0xb4 in position 1: ordinal not in range(128)

You can workaround this by converting your pathnames to UTF-8 format using the following command

    convmv -f windows-1252 -t utf8 -r ~ --notest

This sets file and foldernames to utf8 recursively from the given directory (~ in the above command)

Credit: [trqx](https://github.com/trqx)