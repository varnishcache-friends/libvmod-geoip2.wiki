## Packages

Third party packages are available for CentOS / RedHat 7.  
Instruction for Varnish 4.1 and 6.0 LTS are provided below.

### Varnish 4.1

```
yum install https://extras.getpagespeed.com/release-el7-latest.rpm
yum install vmod-geoip2
```

### Varnish 6.0

```
yum install https://extras.getpagespeed.com/release-el7-latest.rpm yum-utils
yum-config-manager --enable getpagespeed-extras-varnish60
yum install vmod-geoip2
```
