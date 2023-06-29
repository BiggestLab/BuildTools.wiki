# Erlang/OTP Build Standards for Biggest Lab.

Download kerl from https://github.com/kerl/kerl

## Pre-requisite packages for Erlang Build
https://blog.differentpla.net/blog/2019/01/30/erlang-build-prerequisites/

```
sudo apt-get -y install build-essential
sudo apt-get -y install autoconf m4      
sudo apt-get -y install libssl-dev          
sudo apt-get -y install libncurses5-dev

sudo apt-get -y install libwxgtk3.0-gtk3-dev
sudo apt-get -y install libwxgtk-webview3.0-gtk3-dev

sudo apt-get -y install default-jdk
sudo apt-get -y install unixodbc-dev

sudo apt-get -y install xsltproc fop libxml2-utils
```


Kick off the build:

`./kerl build 25.3.2.2`

You can watch progress of the build by:

`tail -f ~/.kerl/builds/25.3.2.2/otp_build_25.3.2.2.log`

If successful install as follows:
```
sudo mkdir -p /opt/erlang/25.3.2.2
sudo chown -R scherrey:scherrey /opt/erlang # Replace scherrey:scherrey with your username:username.

./kerl install 25.3.2.2 /opt/erlang/25.3.2.2
```

Activate your version - there's a space after the dot!:

`. /opt/erlang/25.3.2.2/activate`
 
Confirm:

`which erl`

should display: /opt/erlang/25.3.2.2/bin/erl


Edit your ~/.bashrc and add the following lines near the bottom.
```
# Activate Erlang
source /opt/erlang/25.3.2.2/activate
```

## rebar3 install

Download rebar3 from https://github.com/erlang/rebar3/releases/tag/3.16.1
to /opt/erlang/25.3.2.2/bin

`chmod +x /opt/erlang/25.3.2.2/bin/rebar3`

## rebar3 cowboy plugin
```
mkdir -p ~/.config/rebar3/templates
cd ~/.config/rebar3/templates
git clone https://github.com/sfinnie/rebar3_cowboy.git
```

rebar3 new should list cowboy_app and cowboy_handler as new available templates