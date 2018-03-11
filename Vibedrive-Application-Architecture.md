All of this is constantly moving, but here's where I am with the ideas about the Vibedrive architecture.

![A diagram of the relationships between different Vibedrive modules](https://raw.githubusercontent.com/vibedrive/vibedrive/master/vd-apps-diagram-w-colors.png)

## Desktop App

Built using the `electron` runtime. 

In `dev` mode, the `renderer` process loads the bundle using http from a `budo` instance running in a different process. Because it's running the electron environment, it has access to ipcRenderer which it uses to send messages from and to the `main` process. In `production` mode, the interface an html shell linked to a browserify bundle loaded using file://.

The `main` process runs an instance of `vibd`, a daemon that watches a virtual filesystem using `hyperdrive`. 

notable dependencies include:

- nanocomponent
- choo

## Node.js Daemon

`vibd` is a Node library meant to be run as a background process. It runs as a child process in the Vibedrive desktop app and a companion CLI, `vibd-cli`, that communicates with it using websockets.

notable dependencies include:

- hyperdiscovery -> p2p swarm
- hyperdb -> document store
- hypercore -> messaging 
- hyperdrive -> storage
- webtorrent -> data transfer
