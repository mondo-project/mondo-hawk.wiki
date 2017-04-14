Initial setup
-------------

Secure storage of VCS credentials
---------------------------------

The server hosts a copy of the Hawk model indexer, which may need to access remote Git and Subversion repositories. To access password-protected repositories, the server will need to store the proper credentials in a secure way that will not expose them to other users in the same machine. To achieve this goal, the MONDO server uses the Eclipse secure storage facilities to save the password in an encrypted form. Users need to prepare the secure storage by following these two steps:

1. The secure store must be placed in a place no other program will try to access concurrently.
   This can be done by editing the `mondo-server.ini` server configuration file and adding this:
   ```
   -eclipse.keyring
   /path/to/keyringfile
   ```
   That path should be only readable by the user running the server, for added security.

2. An encryption password must be set. For Windows and Mac, the available OS integration should
   be enough. For Linux environments, two lines have to be added at the beginning of the
   `mondo-server.ini` file, specifying the path to a password file with:
   ```
   -eclipse.password
   /path/to/passwordfile.
   ```
   On Linux, creating a password file from 100 bytes of random data that is only readable by
   the current user can be done with these commands:
   ```
   $ head -c 100 /dev/random | base64 > /path/to/password
   $ chmod 400 /path/to/password
   ```

The server tests on startup that the secure store has been set properly, warning users if encryption is not available and urging them to revise their setup.

