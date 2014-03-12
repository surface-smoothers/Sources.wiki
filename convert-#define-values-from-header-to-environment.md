
howto convert #define values from factory/config.h to environment variables.

```
BLA2 = $(shell cpp config.h -dD | fgrep -A 1000 "\#define _FACTORY"  | grep -v '^\#define FACTORYCONFIGURATION' |grep "\#define" | sed -e "s/\#define \([a-zA-Z0-9_]*\)  *\(.*\)/ \1='\2'/g"  | tr -d '\n' )
```