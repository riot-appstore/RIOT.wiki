This describe what I found in modules/packages `Makefile.include` files.
I ignore boards/cpu and the main Makefile.include.

<!---
Uncomment when finished

#### Summary of features

As its in `Makefile.include` everything is considered public !

* Define the MODULE header (USEMODULE_INCLUDES)
    * Define a MODULE header dependency (posix/include)
* Append to a global variable in a module is included (with wildcard...)
  * Define the module header: USEMODULE_INCLUDES
  * DIRS
  * CFLAGS
  * UNDEF (linker flag)

* Append to a global variable on a 
--->


#### Drivers

`drivers/Makefile.include` only includes contraptions to add include path to `USEMODULES_INCLUDES`. \
Most of them are `$(RIOTBASE)/drivers/DRIVER_MODULE_NAME/include`.
```
ifneq (,$(filter dht,$(USEMODULE)))    
  USEMODULE_INCLUDES += $(RIOTBASE)/drivers/dht/include    
endif 
```

For some, a wildcard is used and the `%` is replace by one or more `x` in the path (found 1 and 2). For example  (ex `si70%` -> `si70xx`.

> Note: for `at86rf23%` and `at86rf21%`, radios are actually implemented by `at86rf2xx` module and have a normal dependency in here.


#### pkgs

* Define PKG_BUILDDIR for current package and use it
* INCLUDES += -I
    * $(PKGDIRBASE)/name/subdirs
    * $(PKG_BUILDDIR)/
    * $(RIOTBASE)/pkg/name
    * $(RIOTPKG)/name
    * $(PKGDIRBASE)/name/riotbuild

* CFLAGS to disable warnings for TOOLCHAIN == llvm (globally disabled)
* CFLAGS configuration for pkg header (-DHEATSHRINK_DYNAMIC_ALLOC=0)
* Nordic
    * CFLAGS_FPU overwritten (force had floats for compat)
    * Global CFLAGS defines (not checked headers)
    * Global CFLAGS error disable
* DIRS += depending on MODULE (in Makefile.include, not Makefile).
* CFLAGS to set private only symbol (-DFIXMATH_NO_CACHE)
* CFLAGS += -DSOCK_HAS_IPV6
* SOCK_HAS_IPV6 enclosed in two nested ifneq($(filter lwip_abcdef $(USEMODULE))
* LINKFLAGS += `sdl-config --libs`
* INCLUDES += -I$(RIOTBASE)/sys/posix/include


#### sys

* Also USEMODULE_INCLUDES
* Some modules add `USEMODULE_INCLUDES += $(RIOTBASE)/sys/posix/include` should not that be a `posix_headers` dependencies somehow ?
* CFLAGS += -DSOCK_HAS_IPV6 if two modules are included
* CFLAGS config for embunit (config is for the header). It may be movable to a C file by having a function pointer.
  Or at least having namespaced configuration.
* LINKFLAGS += -u_printf_float if module printf_float and USE_NANO_SPECS.
* BOARD_native: INCLUDE sys/libc/include
* include other module that does
  * USEMODULE_INCLUDES
  * UNDEF
  * CFLAGS += fstack-protector

* include makefiles/libc/newlib.mk

