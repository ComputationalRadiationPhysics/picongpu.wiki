You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU User Documentation]] > ParaView

***

This is a short introduction for the post processing of our data.

## Simulation
Let us assume you created our output with [[libSplash|https://github.com/ComputationalRadiationPhysics/libSplash]] using the `--hdf5.period <N>` output flags.

Afterwards, run our small script that analyses your outputs *meta data* and creates an **xdmf** file for it:
```bash
python pic2xdmf.py -t <PATH-to-your-run>/simOutput/h5
```

## Prepare Tunnels

Assuming your cluster looks more or less like this:
```
  [YOUR-COMPUTER]
       |               ~
*big-bad-internet*     ~ [ClusterNode001] [ClusterNode002]
       |               ~ [ClusterNode003] [ClusterNode004]
       V               ~ [ClusterNode005] [ClusterNodeXYZ]
  [LOGIN-NODE]         ~~~~~~~ some more firewall'n ~~~~~~~~
       |                       ^
~~~~FIREWALL~~~~              /
       |                  *batch system*
       \_->  [HEAD-NODE] ---/
```