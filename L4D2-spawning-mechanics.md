Spawning with coordinates 
* Uses L4DHooks 
  * // Attempts to find a random valid position to spawn a Special Infected 
native bool L4D_GetRandomPZSpawnPosition(int client, int zombieClass, int attempts, float vecPos[3]);   
  * // Given a vector position, returns the relative NavArea. 
native int L4D_GetNearestNavArea(const float vecPos[3]); 
  * // Given a nav area value, returns a randomly selected position for spawning. 
native void L4D_FindRandomSpot(int NavArea, float vecPos[3]); 

