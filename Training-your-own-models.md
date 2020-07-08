This page gives a tutorial on how to train the models mentioned in ToolNet and Tango papers.

**Prerequisite:** Follow the instructions on the [Environment Setup Page](https://github.com/reail-iitd/Robot-task-planning/wiki/Environment-Setup).

**Pre-trained models:** All the trained models of ToolNet can be found [here](https://drive.google.com/open?id=1Kw65B55DehnteO1hwLUk0k1rWw2eCTl0).
All the trained models of Tango can be found [here](https://drive.google.com/file/d/1nhhvoJqhktsoDnvgI0vO0kQizs-yV1tO/view?usp=sharing).

## Model Training 

All the models mentioned in the paper can be trained through the command

```bash
$ python3 train.py $DOMAIN $TRAINING_TYPE $MODEL_NAME $EXEC_TYPE
```
Here DOMAIN can be home/factory.

TRAINING_TYPE can be as follows:

| TRAINING_TYPE                     | Meaning                     
| --------------------------------- | --------------------------- 
| **gcn**                           | Tool prediction model predicting most probable tool using inital state  
| **gcn_seq**                       | Tool sequence prediction model, which predicts the sequence of tools that will be used in the plan      
| **action**                        | Action prediction model which does not use the trained tool prediction model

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
| **train**                         | Train the model 
| **accuracy**                      | Determine the prediction accuracy for tool/action prediction model on the given dataset     
| **generalization**                | Calculate accuracies of all models on generalization test set
| **policy**                        | Run the action model for the given dataset and determine percentage task completion using the model as a policy in approximate simulated environment.

## Sample Commands

To train the best model in **home** domain:
```
python3 train.py home action GGCN_Metric_Attn_Aseq_L_Auto_Cons_C_Action train
```

To train the best model in **factory** domain:
```
python3 train.py factory action GGCN_Metric_Attn_Aseq_L_Auto_Cons_C_Action train
```

To train the ablated **"- GGCN"** model in **home** domain:
```
python3 train.py home action Final_GGCN_Action train
```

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