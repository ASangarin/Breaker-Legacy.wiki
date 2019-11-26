## READ ME!

- **The Breaker System:**  
The breaking system (for blocks that are configured by Breaker) is a custom system written using packets. This means that weird bugs WILL happen from time to time and it is not expected to work 100% as expected.

- **Incompatibilities:**  
Breaker should be compatible with most plugins, however there is one Minecraft feature which does not work well with Breaker.
For Breaker to function properly, it utilizes the Mining Fatigue potion effect, meaning that players can easily get rid of any Mining Fatigue by simply hitting a block with a Breaker configuration. This can't be avoided as Breaker is dependent on the potion effect at all times.
(Small information for the curious, the only place in vanilla where the Mining Fatigue effect is applied is when a player is approaching an Ocean Monument or attacked by an Elder Guardian's default attack.)

- **Unsupported Blocks:**  
Due to the nature of Minecraft, every block with a hardness of 0 can't be changed.
These blocks include: Most Plants, Redstone, Tripwire (Hooks), TNT, etc.

- **Commands and Permissions:**  
There is (by default) only one permission node in Breaker.
`breaker.admin` gives access to all admin related features of Breaker.
All commands are sub-categorized under `/breaker`