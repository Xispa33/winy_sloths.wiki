To run a winy_sloths instance, here is an example command (to run at the root of the repo):
```
SCRIPT_DIR=$PWD/scripts/ CEPS_DIR=$PWD/scripts/ceps/ nohup python3 -u scripts/main.py --mode run --folder strategies/ --history stats/
```