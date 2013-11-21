# Description

This guide will help you get stratum-mining setup including all dependencies and software required.
Please use this as a guide on how get things to work but keep in mind that things change and maybe this Wiki page is outdated and things do not work anymore as expected.


# Coin Daemon
This version of stratum is designed with ease of use and cross compatability in mind. As such it currently works with SHA256 and Scrypt (Both POW/POS and ones like OSC with tx message support) coins. If a coin daemon hant been compiled then follow the below instructions

## Requirements

We need to install the dependencies required:

```
apt-get install build-essential libboost-all-dev libcurl4-openssl-dev libdb5.1-dev libdb5.1++-dev
```

## Download

Download the source code following the below example for litecoin:

```
cd ~
git clone git://github.com/litecoin-project/litecoin.git
```

## Compile

With the source downloaded and all dependencies installed we can now try to compile `litecoind`:
```
# Change to src folder
cd ~
cd litecoin/src
# Compile litecoind
make -f makefile.unix USE_UPNP=-
# Copy to system path
cp litecoind /usr/bin
```
You can now run litecoind getinfo. If you see a response litecoin is now setup and working properly .

# Stratum Mining

## Requirements

First we need to install some packages required to run `stratum-mining`:

```
apt-get install python-mysqldb python-dev  python-simplejson python-crypto
easy_install -U distribute
```

## Downloading

We need to fetch `stratum-mining` and some additional requirements:

```
git clone https://github.com/ahmedbodi/stratum-mining.git
```

That covers the download. Lets go ahead and prepare the software!

## Installation
If you are using stratum with a scrypt based coin we need to install 'litecoin_scrypt' 'stratum-mining-proxy and 'stratum'
If a SHA256 Based coin is being used then just 'stratum' and 'stratum-mining-proxy' is needed:

```
cd stratum-mining
git submodule init
git submodule update

cd externals/litecoin_scrypt
python setup.py install

cd externals/stratum
python setup.py install

cd externals/stratum-mining-proxy
python setup.py install
```

This will compile and install the requirements to run `stratum-mining`.

## Configuration

Now that we have everything installed we can configure `stratum-mining`:

```
cd stratum-mining
cp conf/config_sample.py conf/config.py
nano conf/config.py
```

You will need to adjust some settings for this to work:

```
# ******************** BASIC SETTINGS ***************
# These are the MUST BE SET parameters!

CENTRAL_WALLET = 'set_valid_addresss_in_config!'	# local coin address where money goes

COINDAEMON_TRUSTED_HOST = 'localhost'
COINDAEMON_TRUSTED_PORT = 8332
COINDAEMON_TRUSTED_USER = 'user'
COINDAEMON_TRUSTED_PASSWORD = 'somepassword'

# The available options are scrypt and sha256d.
COINDAEMON_ALGO = 'scrypt'

#Port used for Stratum. 
LISTEN_SOCKET_TRANSPORT = 3313

# ******************** Database  *********************

# MySQL
DB_MYSQL_HOST = 'localhost'
DB_MYSQL_DBNAME = 'pooldb'
DB_MYSQL_USER = 'pooldb'
DB_MYSQL_PASS = '**empty**'

#This is set to 20 to match MPOS and MMCFE's difficulty of 20
POOL_TARGET = 16			# Pool-wide difficulty target int >= 1

# When being used with the MPOS Frontend this helps to ensure that every block gets the correct share assigned to the block
SOLUTION_BLOCK_HASH = True 

# ******************** Getwork Proxy Settings *********************
# This enables a copy of slush's getwork proxy for old clients
# It will also auto-redirect new clients to the stratum interface
# so you can point ALL clients to: http://<yourserver>:<GW_PORT>
GW_ENABLE = True    # Enable the Proxy
GW_PORT = 3333      # Getwork Proxy Port

```

You can fetch your wallet address via litecoind :

```
litecoind getaccountaddress ""
```

Add the settings required above and the stratum is ready to be started

## Starting stratum-mining

This is the easy part. Change to the `stratum-mining` folder and fire up the service:

```
twistd -ny launcher.tac
```

If you want to run it in the background you can remove the `-ny` and replace it with `-y`:

```
twistd -y launcher.tac
```

## Special Notes

When running stratum-mining I noticed that stratum and pushpoold use different settings. @pooler was nice enough to explain it to me in detail:

`pushpoold` uses a target bits terminology and stratum a difficulty setting. These are different. When running `pushpoold` at a target bit of 20 you will match the default setting of 16 in `startum-mining`. This will ensure that hashrates on `MPOS` match up! If you'd think you could set `pushpoold` to 16 and match it with stratum you will be off.

He devised a formula that can be used to change `startum` difficulty and match `pushpoold` and `MPOS` to it:

`(stratum diff) ~= 2^((target bits in pushpool) - 16)`

So if you change your stratum dWhen running stratum-mining I noticed that stratum and pushpoold use different settings. @pooler was nice enough to explain it to me in detail:

pushpoold uses a target bits terminology and stratum a difficulty setting. These are different. When running pushpoold at a target bit of 20 you will match the default setting of 16 in startum-mining. This will ensure that hashrates on MPOS match up! If you'd think you could set pushpoold to 16 and match it with stratum you will be off.

He devised a formula that can be used to adjust `stratum` to match the difficulty used in `MPOS` (and `pushpoold`:

(stratum diff) ~= 2^((target bits in pushpool) - 16)

Example, you are running `MPOS` and `pushpoold` with a setting of `20`:

`16 ~= 2^(20 - 16)`

Add the resulting `16` as the `POOL_TARGET` in the stratum configuration.

