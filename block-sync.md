# Sync protocol
* peers to sync would send these messages

 code | name | description 
 :-- | -- | :--
 0x10 | LocateForkPointRequest  |  
 0x12 | LocateCheckRequest  |  
 0x14 | BlockChunkRequest  |  

* peers received sync request would send these messages

 code | name | description 
 :-- | -- | :--
 0x11 | LocateForkPointResponse  |  
 0x13 | LocateCheckResponse  |  
 0x15 | BlockChunkResponse  |  

# Sync flow


