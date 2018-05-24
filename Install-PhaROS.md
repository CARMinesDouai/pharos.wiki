1. Install Ubuntu 16.04 64bits
1. Install ROS Kinetic
1. Install PhaROS

   ```bash
   curl http://car.imt-lille-douai.fr/scripts/PhaROSForKinetic | bash
   ```
1. Test the installation

   ```bash
   source ~/.bashrc
   pharos create myfirstpharospackage
   rosrun myfirstpharospackage edit
   ```
1. Enjoy!

1. To uninstall (why would you need that? ;-)):

   ```bash
   ~/PhaROS-bin/pharos_uninstall
   ```