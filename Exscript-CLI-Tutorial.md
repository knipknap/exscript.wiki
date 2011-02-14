h2. Introduction

This is a step by step introduction to using the Exscript command line tool.

We'll assume that Exscript is already installed. You can confirm that your installation works by typing @exscript --version@ into a terminal; if this prints the version number, your installation is complete.

h2. Getting started

As a first simple test, let's try to connect to a network device via SSH2, and execute the @uname -a@ command on it.

Create a file named @test.exscript@ with the following content:

```uname -a```

To run this Exscript template, just start Exscript using the following command:

```exscript test.exscript ssh://localhost```

bq. Awesome fact: Just replace @ssh://@ by @telnet://@ and it should still work with Telnet devices.

Exscript will prompt you for a username and a password, and connect to @localhost@ using the entered login details. Once logged in, it executes @uname -a@, waits for a prompt, and closes the connection.

h2. Running a script on multiple hosts

In practice, you may want to run this script on multiple hosts, and optimally at the same time, in parallel. Using the @-c@ option, you tell Exscript to open multiple connections at the same time:

```exscript -c 2 test.exscript ssh://localhost ssh://otherhost```

@-c 2@ tells Exscript to open two connections in parallel. So if you run this script, Exscript will again ask for the login details, and run @uname -a@ for both hosts in parallel.

Note that the login details are only asked once and used on both hosts - this may or may not be what you want. The following section explains some of the details of using different login accounts.

h2. Reading login information

Depending on how you would like to provide the login information, there are a few options. The first is by including it in the hostname:

```exscript -c 2 test.exscript ssh://localhost ssh://user:password@otherhost```

In this case, Exscript still prompts the user for his login details, but the entered information is only used on hosts that do not have a user/password combination included in the hostname.
If you do not wish to hard code the login details into the command, you may also list the hosts in an external file and load them using the @--hosts@ option as follows:

```exscript -c 2 --hosts myhosts.txt test.exscript```

But you may not want to ask for any login details at all. The @-i@ switch tells Exscript to not ask for a user and password. You need to make sure that all hosts have a user and password in the hostname if you use it.

You can also pass in a pre-loaded list of accounts from a separate file.

```exscript -c 2 --hosts myhosts.txt --account-pool accounts.cfg test.exscript```

bq. Note that @accounts.cfg@ is a config file with a defined syntax as seen in the API documentation for @Exscript.util.file.get_accounts_from_file()@.

h2. Logging

Exscript has built-in support for logging - just pass the @--logdir@ or @-l@ option with a path to the directory in which logs are stored:

```exscript -l /tmp/logs -c 2 --hosts myhosts.txt --account-pool accounts.cfg test.exscript```

Exscript creates one logfile per device. In the case that an error happened on the remote device, it creates an additional file that contains the error (including Python's traceback).

h2. Interacting with a device

So far we only fired and forgot a command on a device, there was no true interaction. But Exscript does a lot to make interaction with a device easier. The first notable tool is the @extract@ keyword. Let's look at an example:

```uname -a{extract /^(\S+)\s+(\S+)/ as os, hostname}```

h2. The missing section

Please open an issue here on Github if you are missing something from this tutorial.
