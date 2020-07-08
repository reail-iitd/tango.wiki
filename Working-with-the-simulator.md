Tutorial on how to work with the simulator.

**Prerequisite:** Follow the instructions on the [Environment Setup Page](https://github.com/reail-iitd/Robot-task-planning/wiki/Environment-Setup).

## File Structure

The simulator is all coded in `husky_ur5.py` which then interfaces with the web-app `app.py` to create a crowd-sourcing platform. However, in this wiki we only discuss how to work with the simulator. The goal specifications for $DOMAIN are encoded in `jsons/$DOMAIN_goals/*.json`. The scene specifications for $DOMAIN are encoded in `jsons/$DOMAIN_worlds/*.json`. The goal specifications are declarative and are encoded as a list of constraints that need to be valid. The scene specifications are encoded as a list of objects names with initial position, orientation and possible states (as a list of discrete positions and orientations).

Sample plan inputs for the simulator are encoded in `jsons/input_$DOMAIN.json` which is a list of symbolic actions. Possible symbolic actions and their decomposition to sub-symbolic actions are given in `src/actions.py`. A sample plan file is shown below.
```json
{
	"actions":[
		{
			"name": "changeState",
			"args": ["cupboard", "open"]
		},
		{
			"name": "pickNplaceAonB",
			"args": ["apple", "box"]
		},
		{
			"name": "pickNplaceAonB",
			"args": ["banana", "box"]
		},
		{
			"name": "pickNplaceAonB",
			"args": ["orange", "box"]
		},
		{
			"name": "pickNplaceAonB",
			"args": ["box", "cupboard"]
		}
	]
}
```

## Running the simulator

To run a simulator with a world scene specification $SCENE_PATH, goal specification $GOAL_PATH and input plan $INPUT_PATH, use the following command:
```bash
python3 husky_ur5.py --world $SCENE_PATH --goal $GOAL_PATH --input $INPUT_PATH --display tp
```

For example, if you want to run the simulator with a custom plan specified in `jsons/input_home.json` on world_home0 and goal of transporting fruits to cupboard, use the following command:
```bash
python3 husky_ur5.py --world jsons/home_worlds/world_home0.json --goal jsons/home_goals/goal2-fruits-cupboard.json --input jsons/input_home.json --display tp
```

This command will open an OpenGL simulator window. Click on the window and press **G** to minimize the debugging tabs. Use `mouse scroll` to zoom in or out, use `Ctrl+Scroll click` to pan, and `Ctrl+Left click` to rotate the camera.

Note: Without the `--display tp` option, the simulator will save a sequence of first-person images in the `logs/` directory.

The plan execution, when finished will close the simulator and save the datapoint as `test.datapoint` file.

## Adding a new object in a scene

To add a new object to the scene, follow the steps below:
1. Create or download an object (OBJ) file and save it and corresponding material (MTL) texture file in `models/meshes/$OBJECT_NAME/`. For example, if you want to create an _apple_ object, create two new files `models/meshes/apple/10162_Apple_v01_l3.obj` and `models/meshes/apple/10162_Apple_v01_l3.mtl`. Make sure the linking of MTL file inside the OBJ file is relative and not absolute.
2. Create a Unified Robotic Description Format (URDF) file for the object. For example, if you want to create an _apple_ object, create a new file `models/urdf/apple.urdf`. The URDF file needs to specify contact, visual, geometric and collision details where you need to mention the path of the OBJ file and scale. The URDF file for the _apple_ object is shown below:
```xml
<?xml version="1.0" encoding="utf-8"?>
<robot name="apple">
  <link name="base_link">
    <contact>
      <lateral_friction value="0.5"/>
      <rolling_friction value="0.0"/>
      <contact_cfm value="0.0"/>
      <contact_erp value="1.0"/>
    </contact>
    <inertial>
      <origin rpy="0 0 0" xyz="0 0 0"/>
      <mass value="5"/>
      <inertia ixx="0" ixy="0" ixz="0" iyy="0" iyz="0" izz="0"/>
    </inertial>
    <visual>
      <origin rpy="1.57 0 0" xyz="0 0 0"/>
      <geometry>
        <mesh filename="models/meshes/apple/10162_Apple_v01_l3.obj" scale="0.0007 0.0007 0.0007"/>
      </geometry>
      <material name="tray_material">
        <color rgba="1 0.03 0 1"/>
      </material>
    </visual>
    <collision>
      <origin rpy="1.57 0 0" xyz="0 0 0"/>
      <geometry>
        <mesh filename="models/meshes/apple/10162_Apple_v01_l3.obj" scale="0.0006 0.0007 0.0007"/>
      </geometry>
    </collision>
  </link>
</robot>
```
3. Add the specifications of the object in the `jsons/objects.json` file. Specify the name, URDF file path, list of constraints which might include "noise" if Gaussian noise is to be added to position when placing in the scene and "horizontal" if object needs to be kept horizontal at all times. Add tolerance in distance, constraint link (default is -1), constraint c_pos i.e. relative position from object center when another object is placed on this object. Add constraint pos i.e. the relative position from object center when this object is placed on another. Add distance to be kept from UR5 gripper when constrained to it. Add object properties like "Movable", "Surface", "Printable", "Switchable", etc.  For _apple_ object the specs are given below.
```json
        {
            "name": "apple",
            "urdf": "models/urdf/apple.urdf",
            "constraints": ["noise"],
            "tolerance": 1.2,
            "constraint_link": -1,
            "constraint_cpos": [[0, 0, -0.05]],
            "constraint_pos": [],
            "ur5_dist": [0.3,0,0],
            "properties": ["Movable"],
            "size": [0.2, 0.2, 0.2]
        },
```
4. Add the object in the scene. For example, in world_home0 the description of _apple_ object is given below.
```json
	{
	    "name": "apple",
	    "position": [-1, -4.5, 0.7],
	    "orientation": [],
	    "states": []	
	},
```

## Adding a goal specification

To add a goal specification, create a goal file, say `jsons/home_goals/goal1_milk_fridge.json`. Specify the declarative goal predicates as a list. Example shown below. The implementation of goal checking can be seen in the `checkGoal()` function in `src/utils.py`.
```json
{
	"goals":[
		{
			"object": "milk",
			"target": "fridge",
			"state": "",
			"position": "",
			"tolerance": 0
		},
		{
			"object": "fridge",
			"target": "",
			"state": "close",
			"position": "",
			"tolerance": 0
		}
	],
	"text": "Put the milk carton inside the fridge.",
	"goal-objects": ["milk", "fridge"]
}
```

## Visualizing datapoints