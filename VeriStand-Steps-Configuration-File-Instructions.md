Starting in version 8.1.0 the VeriStand Steps for TestStand support using an optional configuration file to override settings. In version 8.1.0 the only setting available for override is VeriStand's application installation directory.

The configuration file is an *.ini* file and must be named **ni-veristand-steps-configuration.conf**. 

Both the *Initialize VeriStand* and *Start VeriStand* step types will search for the **ni-veristand-steps-configuration.conf** INI file when trying to launch VeriStand. If the **veristand_application_path** key is found under the **[paths]** section then this path will be used to launch VeriStand instead of the default installation path.

*Example Configuration INI File*
![](https://user-images.githubusercontent.com/8986632/50183093-b8e84f00-02d6-11e9-8788-7489baae5a7c.png)

**ni-veristand-steps-configuration.conf** must be placed in the TestStand Public Documents directory next to **ni-veristand-steps-runtime-lib.lvlibp**.

*Configuration File Location*
![](https://user-images.githubusercontent.com/8986632/50183380-89861200-02d7-11e9-8207-d2fef09815a7.png)
