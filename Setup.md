## Setting up SunnySpigotBase
1. Create a repository using SunnySpigotBase as a template
2. Clone repository locally (use get from VCS with Github in most IDEs)
3. Setup remote, origin etc.
4. Perform some refactors. Replace all `SunnySpigotBase` with the name of your project
5. Refactor the file names of SunnySpigotBaseCore
6. Go to plugin.yml and change the command to something
7. Go to SLBCommand and change the command static field to this value
8. Refactor names of the classes with command logic

## Setting up run configuration (Windows)
1. Create a copy command `copy target/<plugin>.jar path_to_server/plugins`
2. Set a run before task with `mvn clean package`
3. Run the copy command, and you should see the plugin build before copying it to your plugins folder.