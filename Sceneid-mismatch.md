Problem: OnPostProcessScene assigned SceneIDs based on the order of FindObjectsOfType<NetworkIdentity>(). The order is not guaranteed, which resulted in different SceneIDs each time the Editor restarts. Reconnecting to a build after restarting the Editor would then cause bugs where UNET tried to serialize the wrong objects, often causing 'ReadString out of range' errors etc.
Solution: FindObjectsOfType is sorted by the sibling index path in the Hierarchy. This doesn't change after restarting, only when manually changing the Hierarchy.
Note: Unity attempt to fix this bug in 2018.1, but they didn't actually fix it.


fixed in https://github.com/vis2k/Mirror/commit/d4eb84182dd97675a2c8c4444b37a35886dde5cc