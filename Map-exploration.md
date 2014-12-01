## Setup

1. Let's create a ROS package to work with
    ```bash
        pharos create mapexp
    ```

1. We need `robulab` and `kompai` nodelets, so let's install them on our new `mapexp` package

    ```smalltalk
        Gofer it  
            smalltalkhubUser: 'CAR' 
            project: 'Robulab'; 
            configurationOf: 'PureROS'; 
            load.
              (#ConfigurationOfPureROS asClass project
            version: #bleedingEdge) load: {'kompai' . 'robulab' }.
    ```        

3. In the class MapexpPackage create following script by copy and pasting:

    ```smalltalk
    MapexpPackage>>scriptMapExploration
        |mapExplorationPkg robot|
        mapExplorationPkg := 'mapexploration'.
        robot := 'kompai1'.
        
        process:= PhaROSSystemLauncher  instance launch: [: spec | 
            
            "spec package: mapExplorationPkg type: 'headless' named: 'kompaiDriver' args: 'pureroskompai_',robot .
            
            spec package: mapExplorationPkg type: 'headless' named: 'poseOdom' args: 'purerosrobulab_odometry'."
            
            "
                /map origen
                    /odom error entre baselink y map.
                        /base_link posicion del robot (o de la  base movil, para el caso es lo mismo) respecto al origen
                            /laser posicion del laser. respecto a la base movil
                            
                            
            "
        "    spec package: mapExplorationPkg type: 'headless' named: 'poseTf' args: 'purerosrobulab_tf'.
            spec package: mapExplorationPkg type: 'headless' named: 'robulabCompressor' args: 'purerosrobulab_feedback_compressor'."

            "spec velocitySmoother. ???"
            
    "        spec relay: '/raw_command_velocqity' to: '/',robot,'/command_velocity' named: 'smoother_by_pass'."
            
    "        spec staticZeroTFFrom: '/base_link'  to: 'q/laser'.  "
            
            spec relay: '/',robot,'/pose' to: '/pose' named: 'pose_relay'.
            spec relay: '/',robot,'/scan' to: '/scan' named: 'scan_relay'.
            
            spec relay: '/pharos/out/tf' to: '/tf' named: 'tf_out_relay'.
            spec relay: '/tf' to: '/pharos/in/tf' named: 'tf_in_relay'.
        
    "        spec gmapping."
    "        spec moveBase.
            spec exploreNode.    "
            "spec rviz."
        ].
    ```    

## Running
Running exploration master involves running several nodes, then we will provide some methods to verify that each step gives the 


1. Start ROS through `roscore`.

2. Start Kompai's driver node

    ```bash
    rosrun mapexp headless pureroskompai_kompai1
    ```
 you can check that everything is ok by trying the indications in [this tutorial](https://github.com/CARMinesDouai/pharos/wiki/Testing-Kompai-Node).

1. Start Odometry and TF PhaROS' nodes    
  
    ```bash
        rosrun mapexp headless purerosrobulab_odometry    
        rosrun mapexp headless purerosrobulab_tf
    ```
1. Start relays. A relay is a node that simply connect all the publishers of certain topic and provide the messages under a different topic name, losing the change of the node by controlling the sockets of the subscribers. 

    ```bash
        rosrun mapexp headless mapexppackage_map_exploration   
    ```

 now you should see activity on the `/odom` topic. Verify it by doing a topic echo on it and move the robot:

    ```bash
        rostopic echo /odom
    ```

 also, now you should have the frames `odom -> base_link'. Check it running `view_frames` tf command:

    ```bash
        rosrun tf view_frames
    ```

 Is important to note that there is an odom frame and an odom topic which represents different entities but has the same name.   

1. Send static transform from `base_link` to `laser`.

    ```bash
        rosrun tf static_transform_publisher 0 0 0 0 0 0 /base_link /laser 50
    ```
 
 check the frame coordinates again with the `view_frames` command and you should see: `odom -> base_link -> laser`.


1. Start gmapping

    ```bash
        rosrun gmapping slam_gmapping
    ```
 check the frame coordinates one more time and you should complete the structure having: `map -> odom -> base_link -> laser`. Also open RViz, and move the robot to check if the map is being generated while you move the robot 

    ```bash
        rosrun rviz rviz
    ```
[[img/map-robulab.png]]


1. Start explore & movebase
    PENDING.


## Notes

After fixing [ISSUE 7](https://github.com/CARMinesDouai/pharos/issues/7), you should run just the scriptExploration to launch all the nodes and relays instead of having multiples terminals.