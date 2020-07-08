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
python3 husky_ur5.py --world $SCENE_PATH --goal $GOAL_PATH --input $INPUT_PATH --diplay tp
```

For example, if you want to run the simulator with a custom plan specified in `jsons/input_home.json` on world_home0 and goal of transporting fruits to cupboard, use the following command:
```bash
python3 husky_ur5.py --world jsons/home_worlds/world_home0.json --goal jsons/home_goals/goal2-fruits-cupboard.json --input jsons/input_home.json --diaply tp
```

This command will open a OpenGL simulator window. Click on the window and press **G** to minimize the debugging windows. Use `mouse scroll` to zoom in or out, use `Ctrl+Scroll click` to pan and `Ctrl+Left click` to rotate the camera.

Without the `--display tp` option, the simulator will save a sequence of first-person images in the `logs/` directory.


## Creating a datapoint manually

## Adding a new object in a scene

## Adding a goal specification

## Visualizing datapoints