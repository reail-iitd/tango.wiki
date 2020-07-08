To set up your environment, follow the steps below:

```bash
$ python3 -m venv commonsense_tool
$ source commonsense_tool/bin/activate
(commonsense_tool) $ git clone https://github.com/reail-iitd/Robot-task-planning.git
(commonsense_tool) $ cd Robot-task-planning
(commonsense_tool) $ git checkout release
(commonsense_tool) $ pip3 install -r requirements.txt
```

We used a system with 32GB RAM, i7 Octa-core CPU and 8GB graphics RAM to run our simulator. The models were trained using the same system. The simulator and training pipeline has been tested on Windows, MacOS and Ubuntu 16.04.

## Setup Web Interface for Data Collection
To execute the website that is needed for data collection, use the following command:
```bash
$ python3 app.py --randomize
```
The website can now be accessed by using the link (http://0.0.0.0:5000/ on MacOS/Linux or http://localhost:5000/ on Windows).
For all the arguments that can be provided look at the help provided,

```bash
$ python3 app.py --help
```