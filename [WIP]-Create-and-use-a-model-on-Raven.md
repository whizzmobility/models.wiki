# Training and validate a model
1. launch Pulse Secure
2. ssh into the work station. For first time set up, download the ssh extension in vscode, and create new ssh with this address : `ssh whizz@155.69.150.59 -p 40004`  If unable, delete the .ssh folder in your c/users/(you)/ file and open command prompt, type in `ssh -L 40007:localhost:40007 whizz@155.69.150.59 -p 40004`, login and type in `rm -r .vscode-server`
3. type in `tmux`, then cd into Desktop/models/vision/beta/scripts
4. adjust the environment_setup.sh
5. run sh train.sh, if failed, can check `watch -n 1 nvidia-smi`
6. wait a long time because it takes very long, like overnight, then sh val.sh

# Checking TensorBoard on web browser
1. cd to ~/experiments/(your model name)
2. find the path of it, then use this: tensorboard --logdir=<path-to-log> --port=40007
3. type `http://localhost:40007/` into your web browser

# Using a new model
1. cd back to Desktop/models/vision/beta/scripts
2. `sh export_saved_model.sh`
3. `sh export_tflite_model.sh`
4. copy the file into your local machine: `scp -P 40004 whizz@155.69.150.59:/<target-path> <destination-path-here>`
4. open up the raven repo on android studio. Go to `inference/src/main/assets` and paste the model there
5. also go to netron.app on your web browser, and drag and drop the model file into it.
6. click on the top rectangle in the branch to see the input and outputs
7. go to inference/src/main/java/sg/whizz/inference/AutoriderConstants and adjust 
    `const val IMAGE_SIZE` and `const val MODEL_NAME`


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






