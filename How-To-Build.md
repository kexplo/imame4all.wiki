

# TroubleShooting

## error: 'UINT8' does not name a type

rename `sysroot/usr/include/memory.h` to `sysroot/usr/include/memorys.h`
 
edit `sysroot/usr/include/stdlib.h`. 

\<memory.h\> -> \<memorys.h\>

[issue link](https://github.com/kexplo/imame4all/issues/261)

## cp: prec-build/file2str: No such file or directory

```bash
cd src/build/
gcc file2str.c -o file2str
mkdir ../../prec-build
cp file2str ../../prec-build/
cp file2str ../../obj/droid-ios/mame64/build/
```

[issue link](https://github.com/kexplo/imame4all/issues/242)