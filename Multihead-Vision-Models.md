## Quick run through of multihead core utils

### Different model bases
  - Same model outputs, define tf.keras.Model.
  - Different model outputs, define base_model.MultiTaskBaseModel

### Multitask training types
- Interleaving: sample a task from multinomial distribution per step,
  - train_step definition in multitask.interleaving_trainer, uses task's train_step
- Joint: runs all tasks per step
  - train_step definition in multitask.multitask.Multitask.train_step
  - similar to task train_step but without experimental splitting to logical devices, mixed precision support

### Handling of losses, metrics, inputs and train_step
- Losses and metrics are handled on per task basis as in multitask.base_trainer
- build_inputs is in multitask.base_trainer
  - called on orbit.utils.make_distributed_dataset
  - returns tf.data.Dataset
- build_metrics is based on respective tasks
  - called on train_loop_begin/end (record values), step_fn (update metrics and logs in train_step)
  - returns tf.keras.metrics.Metric
  - metrics are passed to train_step, which returns logs to be written in orbit.controller
- build_losses is based on respective tasks
  - called on tasks.train_steps
  - train_steps returns logs["loss"] which is used to track total loss in trainers
- train_step uses model, optimizer and metrics supplied in params
