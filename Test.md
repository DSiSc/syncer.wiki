# Abstract
This is the syncer integration test guide.

# Getting started
- ###R unning Statistics Server
    
        $ go run tools/statistics/statistics_server.go -listen [address:port] -refresh [interval(s)]
        
    **-listen**: statistics listen address, default 0.0.0.0:8080
        
    **-refresh**: statistics data refresh interval(s), server will only keep the last {refresh} data
        

- ### Update Justitia BlockChain Config (config.yaml)
    - enable the debug option of the block syncer p2p (*general.p2p.blockSyncer.DebugP2P=true*)
    
    - config the debug server (*general.p2p.blockSyncer.DebugServer={statistics server addr}*)
   
    - config the persistent peers (*general.p2p.blockSyncer.PersistentPeers={any peer address}*)
    
    (**Caution:** you should disbale the block/tx propagator p2p debug option, and not config any persistent peers for block/tx propagator p2p)

- ### Running Justitia BlockChain Main Program
    [Justitia BlockChain Running Guide](https://github.com/DSiSc/justitia )

- ### Check Test Result

    1. running syncer_test_tools
            
            go run test/syncer_test_tools.go -server [address:port] -nodes [nodeCount] -interval [interval]
   
       **-server**: Statistics server address, default localhost:8080
       
       **-nodes**: Number of the peer
        
       **-interval**: Block produce interval
    
    2. check syncer_test_tools return value
    
        **0(test pass)**:
            
            1. Any two peers are reachable
            2. The height deviation between node and there neighbors less than (syncerInterval/blockInterval)
        
        **1(not pass)**:  you should check all statistics data to find the problem
                
            1. Exist two peers are unreachable
            2. The height deviation between node and there neighbors big than (syncerInterval/blockInterval)
            
# Tools Detail

## syncer_test_tools

Analysis the data in statistics_server, and check the correctness of the syncer program.

- ### usage
        go run test/syncer_test_tools.go -server [address:port] -nodes [nodeCount] -interval [interval]

   **-server**: Statistics server address, default localhost:8080
   
   **-nodes**: Number of the peer
    
   **-interval**: Block produce interval

- ### result check
    
    1. check the reachability of the net
    2. check the height deviation between node and there neighbors
    
## syncer main program

Block Syncer Module, used to syncer block from neighbors
    
- ### program action
    Peer will sync block from neighbors periodically(syncerInterval: 60s).
    
    **sync mechanism**
        
    1. local received a new block, syncer will try to sync next block from neighbors;
    2. syncer will try to sync latest block from neighbors if not received a block within (syncerInterval: 60s).