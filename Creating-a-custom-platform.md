- Open `Clockwork\ExportedProject` in Unity
- Look through the platform scenes for a suitable template (`Assets\Scene\Game\Platforms`)
- Create a differently named copy of the scene you want to use (`File` -> `Save As`)
- Assign the scene to an AssetBundle:
  - Click on the scene file in the `Project` tab.
  - Set the AssetBundle at the bottom of the `Inspector` tab.
- Modify the scene:
  - TODO
- Export the AssetBundle:
  - Copy the `*This Repository*\CustomPlatformLoader\Editor` folder into your `Assets` folder
  - In the Unity menu bar, click `Assets` -> `Build AssetBundles`
- Copy your newly created `Assets\AssetBundles\*Your AssetBundle Name*` file to `*Game Root*\Clockwork_Data\StreamingAssets\CustomPlatforms`

Do _**NOT**_ send your AssetBundle to others. It contains textures, meshes and other assets from the base game that you are not allowed to redistribute.