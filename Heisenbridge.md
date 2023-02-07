# Quick start to run Heisenbridge with Beeper

Run the following commands to generate a compatible registration file for Heisenbridge:
```sh
bbctl bridge register -o heisenbridge.yaml irc
cat >> heisenbridge.yaml <<EOF
heisenbridge:
  media_url: https://matrix.beeper.com
  displayname: Heisenbridge
EOF
```
Make a note of your user ID and the homeserver URL, you'll need to supply them separately for now.

Install latest Heisenbridge in virtualenv (Python 3.8+ required):
```sh
mkdir heisenbridge
cd heisenbridge
virtualenv venv
source venv/bin/activate
pip install heisenbridge
```

Start Heisenbridge with generated config and homeserver URL that has been changed to a websocket connection (https -> wss), without trailing slash:
```
python -m heisenbridge -c heisenbridge.yaml -o <user id> wss://<homeserver URL>
```

You should get an invite from Heisenbridge in your Beeper client! If you don't get it or you lose it you can always get back with `/msg @ircbot:beeper.local`.

Happy chatting!