## Before `asdf install`

Install the build tools (dpkg-dev g++ gcc libc6-dev make)  
`apt-get -y install build-essential`

Automatic configure script builder (debianutils m4 perl)  
`apt-get -y install autoconf`

Needed for HiPE (native code) support, but already installed by autoconf  
`apt-get -y install m4`

Needed for terminal handling (libc-dev libncurses5 libtinfo-dev libtinfo5 ncurses-bin)  
`apt-get -y install libncurses5-dev`

For building with wxWidgets (start observer or debugger!)  
`apt-get -y install libwxgtk2.8-dev libgl1-mesa-dev libglu1-mesa-dev libpng3`

For building ssl (libssh-4 libssl-dev zlib1g-dev)  
`apt-get -y install libssh-dev`

ODBC support (libltdl3-dev odbcinst1debian2 unixodbc)  
`apt-get -y install unixodbc-dev`
1. Install ASDF: https://asdf-vm.com/guide/getting-started.html

2. Delete your current Erlang installation:
  * If you installed it with apt, do "sudo apt purge erlang*"
  * If you installed with kerl, open ~/.bashrc and comment out the line "source /opt/erlang/25.3.2.2/activate"

3. Install erlang in asdf with these command:
   ```
      asdf plugin add erlang https://github.com/asdf-vm/asdf-erlang.git
      asdf install erlang latest
   ```
   If an error like this pops up:

 ``` erlang/kerl-home/builds/asdf_26.1.1/otp_build_26.1.1.log)
 * jinterface     : No Java compiler found
 * odbc           : ODBC library - link check failed

APPLICATIONS INFORMATION (See: /home/morgan/.asdf/plugins/erlang/kerl-home/builds/asdf_26.1.1/otp_build_26.1.1.log)
  wx             : No OpenGL headers found, wx will NOT be usable
  No GLU headers found, wx will NOT be usable
  wxWidgets was not compiled with --enable-webview or wxWebView developer package is not installed, wxWebView will NOT be available
          wxWidgets must be installed on your system.
          Please check that wx-config is in path, the directory
          where wxWidgets libraries are installed (returned by
          'wx-config --libs' or 'wx-config --static --libs' command)
          is in LD_LIBRARY_PATH or equivalent variable and
          wxWidgets version is 3.0.2 or above.

DOCUMENTATION INFORMATION (See: /home/morgan/.asdf/plugins/erlang/kerl-home/builds/asdf_26.1.1/otp_build_26.1.1.log)
  documentation  : 
                   xsltproc is missing.
                   fop is missing.
                   xmllint is missing.
                   The documentation cannot be built.
```
If using fish:
Add these lines to config.fish:

``` export JAVAC="/usr/bin/javac"
export WX_CONFIG="/usr/local/bin/wx-config"
export KERL_CONFIGURE_OPTIONS="--with-javac=$JAVAC --with-wx-config=$WX_CONFIG"
```

4. Activate the latest installed Erlang version:
```
asdf global erlang latest
```

5. Install elixir in asdf with these commands: 
```
asdf plugin add elixir https://github.com/asdf-vm/asdf-elixir.git
asdf install elixir latest
asdf global elixir latest
```
Also install rebar to use with the new Erlang installation:
```
asdf plugin add rebar
asdf install rebar latest
asdf global rebar latest
```

6. Install PostreSQL in your system:
```
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql.service
```

7. Create a user with a new database in PortgreSQL:
```
sudo -i -u postgres
psql
```
Create a new user:
```
createuser --interactive 
```

or you can run this command in the terminal
```
sudo -u postgres createuser --interactive
```
Out should look like this:
Output
Enter name of role to add: myusername
Shall the new role be a superuser? (y/n) y

Create new database
```
sudo -u postgres createdb mydb
```
Access the new database with the new user
```
sudo -u myusername psql mydb
```
Then update the user/role
```
ALTER USER myusername WITH PASSWORD 'password';
```

Replace your_name, your_password and your_db with the names and password you want.

8. Now run these two commands to install Phoenix and create the project: 

```
mix archive.install hex phx_new

mix phx.new my_app --live

```
9. Edit the dev.exs file in your new project "config" folder. Change these lines to contain your data:
```
username: "...",
password: "...",
database: "...",
```

10. Now run:

```
mix ecto.create
```
If there is an error saying no user/role exist then repeat these step

Access the new database with the new user
```
sudo -u myusername psql mydb
```
Then update the user/role
```
ALTER USER myusername WITH PASSWORD 'password';
```

11. Once that is done you can run this command to start the server: 

```
 mix phx.server
```

(Optional)
12. You can install inotify-tools for live code updates:

```
apt-get install inotify-tools
```
