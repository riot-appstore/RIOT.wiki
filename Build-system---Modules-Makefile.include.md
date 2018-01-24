This describe what I found in modules/packages `Makefile.include` files.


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




