## Emulator configuration

- Get an android emulator. I recommend [Nox](https://www.bignox.com/) (works fine on Windows and on Mac). Obtain the root permission on the emulator. In Nox is easy as that


| *Mac Version* |
|------|
| <img src="https://preview.ibb.co/gn5Q1R/Root_mac.png" height="340" width="650">  |

| *Windows Version* |
|------|
|<img src="https://preview.ibb.co/hG8TMR/Root_win.png" height="340" width="650">  |

- Install the patched ClashRoyale apk . To use the proxy way is needed a "special" version of the Clash Royale apk that you can download from [here](https://www.dropbox.com/s/e46b6psqrmuuasd/gen_signed.apk?dl=0) (Thanks to [Galaxy1036](https://github.com/Galaxy1036) for the apk) . (Important: this method only work with the most updated version of the apk that you can find here).

- Install Host Editor on the emulator. Host editor is an app (works only with root permission) that can redirect the traffic coming from one of your app to whatever you want. We are using Host Editor to redirect traffics from Clash Royale app to our own computer (where the proxy will be running) and then the proxy will be connected to Clash Royale servers.

![Connections graph](https://preview.ibb.co/nPGXy6/connections.png)

- Find the local IP of your computer (e.g. 192.168.0.5). Open Host Editor and click on `Add Host` . Put in the `IP Address:` the local IP of your computer and in the `Hostname:` `game.clashroyaleapp.com`. And then press `Add Hostname`.

![Host Editor](https://preview.ibb.co/fvcNy6/hosteditor.png)

## Proxy configuration
Two proxy are been developed for Clash Royale: one is written in **Python**, the other in **JavaScript**. The functions in both proxy are very similar and the only things that change are the commands

> **Important: the JavaScript version (node-cr-proxy) is now under maintenance break, however there is a simply trick to make it work again. After you have run all the installation commands for node-cr-proxy, delete in the  node_modules/cr-messages/server/ the file LoginFailed.json with: `rm node_modules/cr-messages/server/LoginFailed.json`**

### *Python Proxy*
- Download on your computer [cr-proxy](https://github.com/S1M0N38/cr-proxy). The proxy will intercept all the traffic between Clash Royale app and Clash Royale servers and will also save the packets. You have to download the proxy using the git commands:

`git clone --recursive https://github.com/S1M0N38/cr-proxy`

`cd cr-proxy`

`pip install -r requirements.txt` or `pip install twisted pynacl pyblake2`

- Inside the cr-proxy folder, create a file called `config.json` and inside the file write:
```
{
    "replayDirectory": "replay"
}
```

- Inside the cr-proxy folder, create an empty folder called `replay`. Here will be stored all the packets that will be caught from the proxy.

- Ok, ready to start? To start the proxy type the command:
`python proxy.py`
This command will activate the proxy and also save the packets to replay folder.

- Start Clash Royale app on the android emulator and all should work. You should see the packets intercepted by the proxy print out in the window where proxy is running. You can play Clash Royale as you always do but **a new Clash Royale profile is created**. 

![example python-proxy log](http://preview.ibb.co/kWfzvm/example_proxy_log_python.png)

The packets contain many information about the game status and user data (for more info visit [cr-messages](https://github.com/royale-proxy/cr-messages)) but we are interested in a specific packet: 10101.bin. This packet is sent from the *Client* (Clash Royale app) to *Server* (Clash Royale servers) and contain the information about the login. In particular the accountId (low and high) and the passToken. Here is and example of decode 10101.bin packet 

```
Login: {
  "accountId": 48733533517,
  "passToken": "yywg123jb23p6phncwe9f34ca3de7kd2nzzg2hxj"
...
```
To decode the 10101.bin packet you need to find the last 10101.bin packet in the directory (e. g. 0025-10101.bin) and then from the cr-proxy directory, type the command:
`python replay.py 25`
*In this case I typed `25` because `0025` came before of my last 10101.bin packet. In fact every packet caught by the proxy is save in the replay folder and numerated (lower is the number, older is the packet).*
The accountId and (Id low + Id high) are the same thing, just a different representation.

### *Javascript Proxy*
- Download on your computer [node-cr-proxy](https://github.com/royale-proxy/node-cr-proxy). The proxy will intercept all the traffic between Clash Royale app and Clash Royale servers and will also save the packets. You have to download the proxy using the git commands:

`git clone https://github.com/royale-proxy/node-cr-proxy`

`cd node-cr-proxy`

`npm install`

- Inside the node-cr-proxy folder, create a file called `settings.json` and inside the file write:
```
{
    "serverKey" : "980CF7BB7262B386FEA61034ABA7370613627919666B34E6ECF66307A381DD61"
}
```
*This is the server key, when Clash Royale will be update the key could be changed. Came back here to find the most updated key*

- Inside the node-cr-proxy folder, create an empty folder called `packets`. Here will be stored all the packets that will be caught from the proxy.

- Ok, ready to start? To start the proxy type the command:
`node index --dump ./packets`
This command will activate the proxy and also save the packets to packets folder.
*If you want to know more type command `node index --help`*


- Start Clash Royale app on the android emulator and all should work. You should see the packets intercepted by the proxy print out in the window where proxy is running. You can play Clash Royale as you always do but **a new Clash Royale profile is created**. 

![example node-proxy log](https://preview.ibb.co/cwe2y6/example_proxy_log.png)


The packets contain many information about the game status and user data (for more info visit [cr-messages](https://github.com/royale-proxy/cr-messages)) but we are interested in a specific packet: 10101.bin. This packet is sent from the *Client* (Clash Royale app) to *Server* (Clash Royale servers) and contain the information about the login. In particular the accountId (low and high) and the passToken. Here is and example of decode 10101.bin packet 

```
accountId: {low: 1162291,
            high: 33,
            unsigned: false},
passToken: "ba1cc8k293f2wxssf3rzhyad7a386ghbcazs6s56",
...
```

To access decode the 10101.bin packet, from the node-cr-proxy directory, type the command:
`node index --replay ./packets/10101.bin`
*If you want to decode other packet, substitute 10101.bin with whatever packet you want to decode*.


----------
## How to donate account
When you have completed the tutorial and played at least one match versus a real opponent, you can donate the Clash Royale account just created to [cr-api](https://github.com/cr-api/cr-api) sending the credential to Selfish on [Discord](http://discord.me/cr_api).

If you want to create more Clash Royale accounts, after you save the credential of the account just created (node-cr-proxy: accountId low, accountId high, passToken) (cr-proxy: accountId, passToken) , you can go in the android setting and then delete data for Clash Royale app. Doing this when you open the Clash Royale app again, a new account will be created.