# dht_crawler

My own DHT web crawler

**Principle**

Each BitTorrent seed has a corresponding infohash value. In DHT implemented using the Kademlia algorithm, a BitTorrent client
has four protocols: find_node, get_peers, announce_peer, and ping. It disguises itself as a node in the DHT network and accepts get_peers and announce_peer requests from various regions.
This collects infohashes, which is the most basic approach of a DHT web crawler.

Link: [DHT web crawler for p2p](http://codemacro.com/2013/05/19/crawl-dht/) 
