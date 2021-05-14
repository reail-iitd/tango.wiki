Welcome to the Robot-task-planning wiki!
This implementation contains all the models mentioned in the paper for next-action prediction.

## Introduction

<img src="https://github.com/reail-iitd/Robot-task-planning/blob/master/figures/screenshot.png" width="900" align="middle">

In order to effectively perform activities in realistic environments like a home or a factory, robots often require tools. Determining if a tool could be effective in accomplishing a task can be helpful in scoping the search for feasible plans. This work aims at learning such "commonsense" to generalize and adapt to novel settings where one or more known tools are missing with the presence of unseen tools and world scenes. Towards this objective, we crowd-source a data set of humans instructing a robot in a Physics simulator perform tasks involving multi-step object interactions with symbolic state changes. The data set is used to supervise a learner that predicts the use of an object as a tool in a plan achieving the agent’s goal. The model encodes the agent’s environment, including metric and semantic properties, using gated graph convolutions and incorporates goal- conditioned spatial attention to predict the optimal tool to use. Compared to the baseline Tango performs much better in action prediction and plan execution on the generalization dataset on the home and factory domains respectively.

## Navigating this wiki

This repository consists of the following wiki pages:
1. [Environment Setup](https://github.com/reail-iitd/Robot-task-planning/wiki/Environment-Setup)
2. [Working with the simulator](https://github.com/reail-iitd/Robot-task-planning/wiki/Working-with-the-simulator)
3. [Creating the dataset](https://github.com/reail-iitd/Robot-task-planning/wiki/Creating-the-dataset)
4. [Training your own models](https://github.com/reail-iitd/Robot-task-planning/wiki/Training-your-own-models)
5. [Replicating the results in the paper](https://github.com/reail-iitd/Robot-task-planning/wiki/Replicating-results)


## Directory Structure
| Folder/File                       | Utility 		              
| --------------------------------- | --------------------------- 
| **app.py** 				        | This is the main file to run the data collection platform. This file starts the web server at the default port 5000 on localhost. It starts an instance of PyBullet on the system and exposes the simulator to the user at the appropriate website.
| **train.py**                      | This is the main file used to train and evaluate all the models as mentioned in the paper.
| **husky_ur5.py**                  | This is the main file for the PyBullet simulator. It is responsible for loading the PyBullet simulator, running the appropriate action and sending the appropriate exceptions wherever applicable. It also checks if the goal specified has been completed.
| **src/GNN/CONSTANTS.py**			| This file contains the global constant used by the training pipeline like the number of epochs, hidden size used etc.
| **src/GNN/dataset_utils.py**      | This file contains the Dataset class, which can be used to process the dataset in any form as required by the training pipeline.
| **src/GNN/\*models** 	            | These contain the different PyTorch models that were used for training the system.
| **src/datapoint.py** 				| This contains the datapoint class. All datapoints found in the dataset are an instance of this class.
| **jsons/embeddings**              | These contain the files corresponding to [fasttext](https://fasttext.cc/docs/en/english-vectors.html) and [conceptnet](https://github.com/commonsense/conceptnet-numberbatch) embeddings.
| **jsons/\*\_goals**               | These contain the goals which can be completed by the robot in the factory and the home domain.
| **jsons/\*\_worlds**      	    | These contain the different world instances in the home and factory domain.
| **jsons/\*.json**					| These are configuration files for the simulator and the webapp. These define the different actions possible in the simulator, the different objects present in the simulator, states possible, readable form of actions to show on the webapp etc.
| **models/\***                     | This folder contains the stl and urdf files for all models which are loaded by the physics simulator used i.e Pybullet.
| **templates/\***				    | These are the templates that are used by the webapp to load the different tutorial webpages along with the actual data collection platform.
| **dataset/\***                    | These are files corresponding to training, test and generalization datasets.

## Supplementary video

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/lUWU3rK1Gno/0.jpg)](https://www.youtube.com/watch?v=lUWU3rK1Gno)

## Cite this work
Paper available on <i>arxiv</i>: https://arxiv.org/abs/2105.04556.
```
@article{tuli2021tango,
  title={TANGO: Commonsense Generalization in Predicting Tool Interactions for Mobile Manipulators},
  author={Tuli, Shreshth and Bansal, Rajas and Paul, Rohan and Mausam},
  journal={arXiv preprint arXiv:2105.04556},
  year={2021}
}
```

## License

BSD-2-Clause. 
Copyright (c) 2020, Rajas Basal, Shreshth Tuli, Rohan Paul, Mausam
All rights reserved.

See License file for more details.
