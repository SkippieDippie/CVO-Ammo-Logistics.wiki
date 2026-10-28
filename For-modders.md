This page contains all the useful information to make your mods compatible with Ammo Logistics.

#### Configuring magazine data
Magazine data is stored inside of the `CVO_Magazines` class for the whole families of magazines.
This is what configuring magazine data looks like:

```cpp
class CVO_Magazines {
    class My_Magazines_Data {
        ammoSimple = "my_ammo_simple";
        ammoBasic = "my_ammo_basic";
        ammoTracer = "my_ammo_tracer";
        quickloader = "";
        magazines[] = { 
           {"my_magazine_1", "my_ammo_complex_1"},
           {"my_magazine_2", "my_ammo_complex_1"},
           {"my_magazine_3", "my_ammo_complex_2"},
    };
        useBelt = 0;
    };
};
```

`ammoSimple`: STRING - classname of the ammo (belt) used in simple ammo mode.

`ammoBasic`: STRING - classname of the ammo (belt) used in basic ammo mode, if not defined ammoSimple is used.

`ammoTracer`: STRING - classname of the ammo (belt) used in complex ammo mode, if not defined ammoBasic is used.

`quickloader`: STRING - classname of the quickloader, if not defined no quickloader can be used.

`magazines`: ARRAY of ARRAY - data from this array is used in complex ammo mode and converting magazines. The arrays have the following structure:

      0: STRING - classname of the magazine in the magazine family, magazine in the same family can be converted into one another;
      1: STRING - classname of the ammo (belt) used in complex ammo mode for the specified magazine.

`useBelt`: NUMBER - defines whether the magazine uses a belt for loading,