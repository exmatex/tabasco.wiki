http://github.com.exmatex/tabasco.git
* Clone Tabasco
```
git clone --recursive git@github.com:exmatex/tabasco.git
cd tabasco
```
* Build libCM
```
make -C CoEVP/CM/exec
```
* Build charm++, you can use `charm++/scripts/build-charm.sh` for that, it will build and install a charm++ version in `./install`
* Build Tabasco itself
```
make -C charm++ CHARM_ROOT=XXX
```
where `XXX` is root directory of your charm installation - there should be a `$(CHARM_ROOT)/bin/charmc`
* Run Tabasco
```
charm++/charm_bin/TabaSCo
```