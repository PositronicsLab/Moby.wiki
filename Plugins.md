### Writing a simple plugin
* Proposed example:  swing-up task for pendulum

### Building the plugin
* The plugin can be built by simply compiling with

```$ g++ -shared <plugin-name>.cpp -o <plugin-name>.so```

### Having _Moby_ load and use the plugin
* The plugin can be used with

```$ moby-driver -r -p=<plugin-name>.so test.xml```

[[Wiki home|https://github.com/PositronicsLab/Moby/wiki/Home]]