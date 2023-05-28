Install latest Heisenbridge in virtualenv (Python 3.8+ required):
```sh
mkdir heisenbridge
cd heisenbridge
virtualenv venv
source venv/bin/activate
pip install heisenbridge
```

Generate the config/registration file for Heisenbridge:
```sh
bbctl config -o heisenbridge.yaml sh-irc
```

This also prints the command to start heisenbridge. Simply execute it to start the bridge, and you should get an invite from Heisenbridge in your Beeper client! If you don't get it or you lose it you can always get back with `/msg @ircbot:beeper.local`.

Happy chatting!