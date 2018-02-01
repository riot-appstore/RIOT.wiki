# Title#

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
-->


### List of things

* Modules `USEMODULE_INCLUDES`, sometime with module name with a wildcard

        ifneq (,$(filter dht,$(USEMODULE)))
          USEMODULE_INCLUDES += $(RIOTBASE)/drivers/dht/include
        endif

  * Some modules have `USEMODULE_INCLUDES += $(RIOTBASE)/sys/posix/include`
    * Should not that be a `posix_headers` dependencies somehow ?
    * Is it required for headers or only for source files ?

* Add `INCLUDES`
  * For `BOARD==native sys/libc/include`
  * For `$(RIOTBASE)/sys/posix/include`  (Same as before) in package
  * For packages to:  (Why are packages using `INCLUDES` and not
    `USEMODULE_INCLUDES`)
    * Headers in `pkg/name` or in `builddir/pkg/name/...`

* Setting CFLAGS that must be public
  * `CFLAGS += -fstack-protector`
  * `CFLAGS += -DSOCK_HAS_IPV6`
    * When one module is included
    * when two modules are both included
  * Public config for `embUnit` that sets `CFLAGS` used in its header
  * `CFLAGS` for header `-DHEATSHRINK_DYNAMIC_ALLOC=0`

* Settings CFLAGS that things do not need to be public
  (maybe some are also needed in headers but not all)
  * Disable warnings:
    * Globally if package included
    * When `TOOLCHAIN == llvm`
  * Set private symbol


* Defining linker configuration
  * UNDEF to ensure files are handled by the build system
  * LINKFLAGS
    * using host libraries `sdl-config --libs`
    * Undefine symbol `-u_printf_float` if module `printf_float` and `USE_NANO_SPECS`

* Overwriting values
  * `CFLAGS_FPU` overwritten (force hard float for compat)

* Setting DIRS in pkgs


### Per directory details

#### Drivers

`drivers/Makefile.include` only includes `USEMODULE_INCLUDES` settings.
Most of them are `$(RIOTBASE)/drivers/DRIVER_MODULE_NAME/include`.
Some, have wildcard replaced by one or two `x` in the path.
For example  (ex `si70%` -> `si70xx`.

> Note: for `at86rf23%` and `at86rf21%`, radios are actually implemented by
> `at86rf2xx` module and depend on it.


#### sys

* `USEMODULE_INCLUDES` for headers
* `USEMODULE_INCLUDES += $(RIOTBASE)/sys/posix/include`
* `CFLAGS += -DSOCK_HAS_IPV6` if two modules are included
* Config for embunit (config is for the header).
  It may be movable to a C file by having a function pointer.
  Or at least having namespaced configuration.
* `LINKFLAGS += -u_printf_float` if module `printf_float` and `USE_NANO_SPECS`
* BOARD_native: INCLUDE sys/libc/include
* include other module that does
  * USEMODULE_INCLUDES
  * UNDEF
  * CFLAGS += fstack-protector

* include makefiles/libc/newlib.mk


#### pkgs

* DIRS += depending on MODULE (in Makefile.include, not Makefile).
* Define `PKG_BUILDDIR` for current package and use it  # UNSAFE/BUG
* INCLUDES += -I
    * `$(PKG_BUILDDIR)/`
    * `$(PKGDIRBASE)/name/subdirs`
    * `$(PKGDIRBASE)/name/riotbuild`

    * `$(RIOTBASE)/pkg/name`
    * `$(RIOTPKG)/name`
* INCLUDES += -I$(RIOTBASE)/sys/posix/include

* CFLAGS to disable warnings for TOOLCHAIN == llvm (globally disabled)
* CFLAGS configuration for pkg header (-DHEATSHRINK_DYNAMIC_ALLOC=0)
* Nordic
    * `CFLAGS_FPU` overwritten (force hard floats for compat)
    * Global CFLAGS defines (not checked headers)
    * Global CFLAGS error disable
* CFLAGS to set private only symbol (-DFIXMATH_NO_CACHE)
* CFLAGS += -DSOCK_HAS_IPV6
  * SOCK_HAS_IPV6 enclosed in two nested ifneq($(filter lwip_abcdef $(USEMODULE))
* LINKFLAGS += `sdl-config --libs`
