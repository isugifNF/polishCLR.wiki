Welcome to the polishCLR wiki!

## Temporary Notes

Building Merfin on Ceres

```
alloc -N 1 -n 8 -p scavenger -t 04:00:00
module load git
module load gcc/8.1.0
git clone https://github.com/arangrhie/merfin.git
cd merfin/src
make -j 8
```

Built binary is in `merfin/build/bin`, which will need to be passed in as a full path... and `module load merfin` doesn't exist on Ceres.