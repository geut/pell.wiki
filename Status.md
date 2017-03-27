# Status log

Project's notes and _movement_ tracking

___

## weekend activity (24/03/2017 - 26/03/2017)

**Changes:**

- Removed unused dep (Package json reference)
- Added new cli option: `starter`
> This option can be used to denote the _current_ node is a dht bootstrap node. Also it can be used to pass a reference to the actual dht bootstrap nodes.

**Direction:**

Discovery is working ok. `starter` option makes thing easier to indicate **who** is the dht bootstrap and this makes discoverability more clear 🆒. 

The current struggle I'm facing is related to what happens after discovery, i.e., I can't get the right `host` and `port`. Actually, `host` is ok, the `port` is wrong, I'm getting the swarm `port` and not the hapi service `port`. For what I saw until now, there are _kind of_ 2 options: 
1. Use just `discovery-channel` module. This is like go one layer down since `discovery-swarm` uses `discovery-channel`.
2. Make use of a protocol. Something like first message after discovery should be the service `host` and `port` data. `discovery-swarm` seems to share a stream on `connection` event so according to a [mafintosh comment](https://github.com/mafintosh/discovery-swarm/issues/10#issuecomment-259878371) it can be used to share this information.

So, option `1` seems to be _easier_. Option 2 feels like the right way to things. 

Anyway I'm going to try 'em, keep pushing. ✊ 
