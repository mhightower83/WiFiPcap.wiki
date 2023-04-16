## Using `mkbuildoptglobals.py` with Arduino ESP32

`mkbuildoptglobals.py` provides support for storing Global Build Options in a special block comment.
To use `mkbuildoptglobals.py`, you will need to create or update `platform.local.txt`.

Details about how to use the global comment block can be read [here](https://github.com/esp8266/Arduino/blob/master/doc/faq/a06-global-build-options.rst)

To add `mkbuildoptglobals.py`, get a copy of [`mkbuildoptglobals.py`](https://raw.githubusercontent.com/esp8266/Arduino/master/tools/mkbuildoptglobals.py) from the Arduino ESP8266 project. It will be in the `./tools/` folder. Place it in the `./tools/` folder of Arduino ESP32.

Add these updates to your `platform.local.txt` file:
```
# This block adds support for SketchName.ino.globals.h to an ESP32 build
#
# To avoid build confusion when using SketchName.ino.globals.h, avoid using build_opt.h
#
# These would disable build_opt.h
# recipe.hooks.prebuild.5.pattern.windows=
# recipe.hooks.prebuild.5.pattern=
#
# Fully qualified file names for processing sketch global options
globals.h.source.fqfn={build.source.path}/{build.project_name}.globals.h
commonhfile.fqfn={build.core.path}/CommonHFile.h
build.opt.fqfn={build.path}/core/build.opt
build.opt.flags="@{build.opt.fqfn}"
mkbuildoptglobals.extra_flags=
runtime.tools.mkbuildoptglobals={runtime.platform.path}/tools/mkbuildoptglobals.py
#
# "recipe.hooks.prebuild.9.pattern=" should be a new entry
recipe.hooks.prebuild.9.pattern=python3 -I "{runtime.tools.mkbuildoptglobals}" "{runtime.ide.path}" {runtime.ide.version} "{build.path}" "{build.opt.fqfn}" "{globals.h.source.fqfn}" "{commonhfile.fqfn}" {mkbuildoptglobals.extra_flags}
#
# These lines override existing entries in platform.txt. When platform.txt is changed these may need editing.
compiler.c.flags={compiler.c.flags.{build.mcu}} {compiler.warning_flags} {compiler.optimization_flags} {build.opt.flags}
compiler.cpp.flags={compiler.cpp.flags.{build.mcu}} {compiler.warning_flags} {compiler.optimization_flags} {build.opt.flags}
compiler.S.flags={compiler.S.flags.{build.mcu}} {compiler.warning_flags} {compiler.optimization_flags} {build.opt.flags}
```

If you also have a `build_opt.h` file you will see this message.
```
*** Build options file '/home/mhightow/Arduino/ESPs/WiFiPcap/build_opt.h' not supported.
***   Add build option content to '/home/mhightow/Arduino/ESPs/WiFiPcap/WiFiPcap.ino.globals.h'.
***   Embedd compiler command-line options in a block comment starting with '/*@create-file:build.opt@'.
***   Read more at https://arduino-esp8266.readthedocs.io/en/latest/faq/a06-global-build-options.html
```
In the case of the ESP32 having both `build_opt.h` and `SketchName.ino.globals.h` at the same time is very likely to create a confused build at some point. Only use one, _not_ both.