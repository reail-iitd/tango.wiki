This page explains how to replicate results in the Tango paper.

**Prerequisite:** Follow the instructions on the [Environment Setup Page](https://github.com/reail-iitd/Robot-task-planning/wiki/Environment-Setup). You should also have all trained models stored in `./trained_models/home/` for home domain and `./trained_models/factory/` for factory domains. You may train your own models by following [this wiki](https://github.com/reail-iitd/Robot-task-planning/wiki/Training-your-own-models) or download pre-trained models from [here](https://drive.google.com/file/d/1nhhvoJqhktsoDnvgI0vO0kQizs-yV1tO/view?usp=sharing).

## Sample Commands

To find the action prediction accuracy of trained **"- GGCN"** model:
```
python3 train.py home action Final_GGCN_Action accuracy
```

To find the plan execution accuracy on Test Set of trained **"- GGCN"** model:
```
python3 train.py home action Final_GGCN_Action policy
```

To find the plan execution accuracy on GenTest Set of trained **"- GGCN"** model:
```
python3 train.py home action Final_GGCN_Action generalization
```