This page explains how to replicate results in the Tango paper.

**Prerequisite:** Follow the instructions on the [Environment Setup Page](https://github.com/reail-iitd/Robot-task-planning/wiki/Environment-Setup). You should also have all trained models stored in `./trained_models/home/` for home domain and `./trained_models/factory/` for factory domain. You may train your own models by following [this wiki](https://github.com/reail-iitd/Robot-task-planning/wiki/Training-your-own-models) or download pre-trained models from [here](https://drive.google.com/file/d/1nhhvoJqhktsoDnvgI0vO0kQizs-yV1tO/view?usp=sharing).

## Evaluation Metrics

We use two evaluation metrics:
1. **Action Prediction Accuracy:** This is the fraction of tool interactions predicted by the model which matched the human demonstrated action `a` for a given state `s`.
2. **Plan Execution Accuracy:** This is the fraction of estimated plans that are successful, i.e., can be executed by the robot in simulation and attain the intended goal (with an upper bound of 50 actions in the plan). 

These two metrics are calculated on the Test set and Generalization Test (GenTest) set.

## Determine the accuracy of a model

Accuracy of any model can be obtained using the following command:

```bash
$ python3 train.py $DOMAIN action $MODEL_NAME $EXEC_TYPE
```
Here DOMAIN can be home/factory.

MODEL_NAME specifies the specific PyTorch model that you want to train. Look at `src/GNN/models.py` (ToolNet) or `src/GNN/action_models.py` (Tango) to specify the name. They are specified here for reference.


| MODEL_NAME                     | Name in paper                    
| -------------------------------| --------------------------- 
| **GGCN_Auto_Action**               | GGCN+Auto (Baseline)
| **GGCN_Metric_Attn_Aseq_L_Auto_Cons_C_Action**                    | Tango
| **Final_GGCN_Action**              | - GGCN
| **Final_Attn_Action**              | - Goal-Conditioned Attn
| **Final_Cons_Action**              | - Constraints
| **Final_Auto_Action**              | - Autoregression
| **Final_Aseq_Action**              | - Temporal Action History
| **Final_L_Action**                 | - Factored Likelihood

EXEC_TYPE can be as follows:

| EXEC_TYPE                         | Meaning                     
| --------------------------------- | --------------------------- 
| **accuracy**                      | Determine the action prediction accuracy of the given model on the Test set
| **generalization**                | Calculate the plan execution accuracy of the given model on the GenTest set
| **policy**                        | Calculate the plan execution accuracy of the given model on the Test set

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

## Replicating the results table

<img src="https://github.com/reail-iitd/Robot-task-planning/blob/master/figures/tango_table.png" width="900" align="middle">
