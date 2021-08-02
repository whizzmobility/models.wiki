## Accessing the Workstation
1. PulseSecure VPN via ntu account. Install via https://ccnet.ntu.edu.tw/vpn/PulseSecure-eng.html.
Link to NTU intranet VPN guide: https://ts.ntu.edu.sg/sites/CITS/homepage/Network_Connectivity/RemoteAccess/Pages/Quick-Start-Guide.aspx#a1
(Request account access from NTU student)
2. ssh into the workstation: `ssh <user-id>@<ip> -p <port>`, fill in `<user-id>` and `<ip>` and `<port>`, get user-id, ip and port from whizz-member
    - Windows 10 may require prior setup. Try opening command prompt and typing in `ssh` to see if it is already supported. Follow instructions at
https://ittutorials.net/microsoft/windows-10/enable-ssh-windows-10-command-prompt/
    - For convenience, use the ssh extension in vscode. 
    - Troubleshooting for vscode ssh extension: 
      - delete `.ssh` folder in local users directory and try again
      - delete `.vscode-server` in target users directory and try again: (in workstation) `rm -r ~/.vscode-server`
  
## Setting up gsutils for data transfers
- pip install `gsutils`

## Using gsutils for data transfers
1) Configure using `gcloud init` to the correct project holding the instance.
2) To copy to a folder: `gsutil -m cp -r <source> <destination>`, source is a path in the bucket, e.g. `gs://some-data/some-folder/`

## Importing data as tfrecords
### Segmentation data from masks
1) Modify variables in https://github.com/whizzmobility/models/blob/master/official/vision/beta/scripts/create_img_tf_record.sh#L8
2) Run from scripts folder `sh create_img_tf_record.sh`

### Detector data from yolo .txt
1) Modify variables in https://github.com/whizzmobility/models/blob/master/official/vision/beta/scripts/create_img_tf_record.sh#L8
2) Run from scripts folder `sh create_yolo_tfrecord.sh`

### Classification data from .jsons
1) Modify variables and `json_key` argument in https://github.com/whizzmobility/models/blob/master/official/vision/beta/scripts/create_img_tf_record.sh#L8
2) Run from scripts folder `sh create_classification_tfrecord.sh`

## Training and validate a model
1) Modify the training configuration yaml file in https://github.com/whizzmobility/models/blob/master/official/vision/beta/configs/experiments.
2) Modify the lines below to desired values in https://github.com/whizzmobility/models/blob/master/official/vision/beta/scripts/environment_setup.sh.
    - `export CUDA_VISIBLE_DEVICES=0,1` : comma separated IDs of GPUs to use, use nvidia-smi to see usage of GPUs, note that GPUs must be CUDA-enabled
    - `TASK_TYPE="multitask"`: folder name in https://github.com/whizzmobility/models/blob/master/official/vision/beta/configs/experiments
    - `EXPERIMENT="multitask_vision"`: registered experiment factory config, sample definition in https://github.com/whizzmobility/models/blob/master/official/vision/beta/configs/multitask_config.py#L121, see the rest in the python config files in https://github.com/whizzmobility/models/blob/master/official/vision/beta/configs
    - `CONFIG_FILENAME="multitask_hardnet_gpu"`: configuration yaml file name
    - `MODEL_DIR="/home/whizz/experiments/${CONFIG_FILENAME}"`: directory to output tensorboard events, models, other logs in
3) Note that the values above will be shared for most of the scripts ran.
4) Run training script from scripts directory: `sh train.sh`
5) Run validation script from scripts directory: `sh val.sh`

## Checking TensorBoard on web browser
1. Run `tensorboard --logdir=<path-to-folder-with-tensorboard=output> --port=<port>`. Set logdir to experiments folder as specified in `environment_setup.sh` when running the training/validation process. Note that logdir runs recursively, so it is easy to compare experiments, by specifying the parent folder.
2. type `http://localhost:<port>/` into your web browser. Set `<port>` to the same value as in step 1.

## Exporting the model
1. Run from the scripts directory: `sh export_saved_model.sh`. You should find a new `export` folder in the experiment directory:
```
├───<experiment folder name>
    ├───exports
        ├───checkpoint
            └───...
        ├───saved_model
            └───...
        └───params.yaml
```
2. Run from the scripts directory: `sh export_tflite_model.sh`. You should find `model.tflite` in the exports folder above.
3. Copy the file into your local machine: `scp -P <port> <user-id>@<ip>:/<source> <destination>`, where <source> should be the path pointing to `model.tflite`.
4. Open up the raven repo on android studio. Go to assets folder in inference lib (https://github.com/whizzscooters/raven-android/tree/master/inference/src/main/assets) and paste the model there
5. Open netron.app on your web browser, and drag and drop the model file into it.
6. Click on the top rectangle in the branch to see the input and output shapes and types. This is important to set the correct buffer sizes.
7. Modify relevant AutoriderConstants in https://github.com/whizzscooters/raven-android/blob/master/inference/src/main/java/sg/whizz/inference/AutoriderConstants.kt#L14, from line 14 to 58.
    - Importantly set the buffer capacities correctly so the interpreter can run https://github.com/whizzscooters/raven-android/blob/master/inference/src/main/java/sg/whizz/inference/AutoriderConstants.kt#L45


## Useful commands
| Useful commands | what they do | examples for specific cases |
| --------------- | ------------ | --------------------------- |
| ssh -L 40007:localhost:40007 whizz@155.69.150.59 -p 40004 | to ssh via command prompt | NIL |
| ssh whizz@155.69.150.59 -p 40004 | to ssh via vscode | NIL |
| rm -r <file> | to delete a folder, the -r means recursive | rm -r .vscode-server |
| cd | change directory | cd Desktop/models/vision/beta |
| ls | lists everything inside current directory | NIL |
| pwd | shows current working directory | NIL |
| sh | shell, runs shell scripts | sh labeller.sh |
| watch -n 1 nvidia-smi | can use to check which GPU is not in use | NIL |
| tmux | opens a tmux terminal which runs even when the terminal is closed. Use crtl + b then % to create new terminals | NIL |
| tmux new -s mysession | opens a new session with the name mysession. To detech, ctrl + b, then d | NIL |
| tmux kill-session -t mysession | kills mysession | NIL |
| tmux attach -t mysession| attaches back to your session | NIL |
| tmux ls | lists sessions | NIL |
| tensorboard --logdir=<path-to-log> --port=40007 | sends info to tensorboard | Nil |
| scp -P 40004 whizz@155.69.150.59:/<target-path> <destination-path-here> | copy files off the workstation to your local machine | 155.69.150.59:/home/whizz/experiments/deeplabv3plus_hardnet_scooter_gpu_LR0.001/export/model.tflite /c/Users/caboo |






