### Minecraft map palette harvesting

1. Start the minecraft launcher
1. Choose the version you want to run
1. Create a new world, creative mode
1. Fetch a blank map from the creative menu (or craft one, if your version does not have the creative inventory)
1. Fill the map by far-clicking it in your hot bar
1. Save and Quit
1. Place a copy of the *original* map file in tests/images/<minecraft_version>. We will be overwriting the original map file.
1. Replace the map file using the create_index_map.py script
1. Run minecraft again and rejoin the world
1. Keep readjusting the maximum number of colors to find the largest value that yields a working map
1. Verify the map now has many 8x8 blocks of solid color
1. View the map. Look down a bit so the map is well centered.
1. Make it noon, to get full lighting `/time set 1000`. Or sleep/wait until the sun is high if your version lacks the /time command.
1. Take screenshot
1. Save and quit minecraft
1. Copy the screenshot to tests/images/<minecraft_version>
1. Choose another minecraft version and return to step 1.