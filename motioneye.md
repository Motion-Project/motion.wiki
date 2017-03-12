If you are using `motioneye` or `motioneyeos` and having some issues that you think are realted to `motion`, please run motion standalone and provide the log:
```
/etc/init.d/S85motioneye stop
cd /data/etc
motion -c motion.conf -d 6 -n
```