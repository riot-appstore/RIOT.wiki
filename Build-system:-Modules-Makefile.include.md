This describe what I found in modules/packages `Makefile.include` files.

#### Summary of features

As its in `Makefile.include` everything is considered public !

* Define the MODULE header (USEMODULE_INCLUDES)
    * Define a MODULE header dependency (posix/include)
* Append to a global variable on a module inclusion (with wildcard...)
  * Define the module header: USEMODULE_INCLUDES
  * DIRS
  * CFLAGS
  * UNDEF (linker flag)
* Append to a global variable on a 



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

#### sys

* Also USEMODULE_INCLUDES
* Some modules add `USEMODULE_INCLUDES += $(RIOTBASE)/sys/posix/include` should not that be a `posix_headers` dependencies somehow ?
*

#### pkgs




