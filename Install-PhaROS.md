1. Install Ubuntu 14.04 64bits
1. Install curl

   ```bash
   sudo apt-get install curl
   ```
1. Install ROS Indigo
1. Install PhaROS

   ```bash
   curl http://car.mines-douai.fr/scripts/PhaROS | bash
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