How to build boost:

```
bootstrap.bat
b2 variant=debug,release link=static,shared threading=multi runtime-link=shared address-model=64 install --prefix=<dir>
```