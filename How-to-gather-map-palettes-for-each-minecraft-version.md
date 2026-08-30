### Minecraft map palette harvesting

1. Start the minecraft launcher
1. Choose the version you want to run
1. Create a new world, creative mode
1. Teleport far away `/tp @p 5000 100 5000`
1. Fetch a blank map from the creative menu
1. Fill the map by far-clicking it in your hot bar
1. Teleport back to spawn `/tp @p 0 100 0`
1. Save and Quit
1. Replace the map file using the create_index_map.py script
1. Run minecraft again and rejoin the world
1. Verify the map now has many 8x8 blocks of solid color
1. View the map. Look down a bit so the map is well centered.
1. Make it noon, to get full lighting `/time set day`
1. Take screenshot
1. Save and quit minecraft
1. Copy both the screenshot and the map file to tests/images/<minecraft_version>
1. Choose another minecraft version and return to step 1.