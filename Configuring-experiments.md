Common arguments to change:
| Argument | Description | Example |
| --------------- | ------------ | --------------------------- |
| num_gpus | Number of GPUs | Defines number of GPUs the process will take |
| global_batch_size | Batch size used for the process. Usually have one for training, one for validation | Depends on size of model and available GPU RAM. Use `nvidia-smi` to check |
| steps_per_loop | Number of steps to go through one epoch | Dataset 1: 80 images, Dataset 2: 120 images, Batch size: 10, steps_per_loop=(80+120)/10 = 20 |
| summary_interval | Number of steps between each metrics logging | Arbitrary |
| checkpoint_interval | Number of steps between each checkpoint savings | Arbitrary. Be wary of disk space |
| train_steps | Number of steps for training | Usually 200-500 epochs. So 200-500 * steps_per_loop |
| validation_steps | Number of steps for validation. Will be overriden by eval_steps in task routines for multihead | Number of validation samples / validation global_batch_size |
| validation_interval | Number of steps between each validation | Arbitrary |
| decay_steps | Number of steps where learning rate decays | train_steps for polynomial decay, typically 2.5-5 epochs for exponential decay, so 2.5-5 * steps_per_loop |
| initial_learning_rate | Initial learning rate, changes convergence behaviour significantly | Tune in logarithmic steps. Typical starting point 1e-4 |
| warmup_steps | Number of steps where learning rate will climb to scheduled rate. Explores initial state with increasing fidelity | Usually 2-5 epochs, so 2-5 * steps_per_loop |

