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

        cd charm++

  * Specify the number of cores to run on, in this case 16
  * The script is doing the following `./charm_bin/charmrun +p$1 charm_bin/TabaSCo input/test3.json +stacksize 51200`:

          ./scripts/runLocal.sh 16

  * The Tabasco parameters are in `input/test3.json`
  * For now keep the count of `CoarseScaleModels` set to 1 (> 1 will fail)
  * You can set use adaptive sampling, 0 = off, 1 = on
  * You can change the stopTime.

          {"parameter": {
            "header": "TabaSCo Test Input File",
            "CoarseScaleModel": [
              {"id": "type",                 "value": "0"},
              {"id": "count",                "value": "1"},
              {"id": "use adaptive sampling", "value": "0"},
              {"id": "stop time",             "value": "1e-01"}
            ],
          ...
```