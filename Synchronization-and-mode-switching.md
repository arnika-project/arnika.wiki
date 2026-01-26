# Arnika internals – synchronization and mode switching


<img width="60%" alt="Arnika-functions-20251211-function-vert" src="https://github.com/user-attachments/assets/6cf69224-8196-44ff-abab-127a1005f4f5" />



### Arnika Master mode:
The first action that is happening when starting Arnika is requesting a key from
the KMS (1), (2).
After Arnika receives a key and the related key_id from the KMS, Arnika is sending
the key_id to its peer (3) and the key to the pre-shared key function (4) to inject the key (depending
on the configuration QKD or QKD+PQC HKDF) into WireGuard (5)

### Arnika Backup mode:
The Arnika peer that receives a key_id (6) is becoming immediately a backup
instance (7) for the next period of the configured interval.
In Backup mode Arnika is using the received
key_id to request the related key from the KMS (8)(9).
The received key will be sent to the pre-shared
key function (10) to inject the key (depending on the configuration QKD or QKD+PQC HKDF) into
WireGuard (11).
