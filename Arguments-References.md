All of the examples share one argument list.  Though not all arguments apply to all runners. Thus, this list applies to:

```
dedo.demo
dedo.demo_preset
dedo.run_rl_sb3
dedo.run_rllib
```

All of the args are defined in [dedo.utils.args](../blob/main/dedo/utils/args.py)


## General Configs

  
 `--env	 ENV`             Env name

  
  
 `--max_episode_len	 MAX_EPISODE_LEN` Max steps per episode
  
  
 `--seed	 SEED`           Random seed
  
  
 `--logdir	 LOGDIR`       Path for logs
  
  
 `--load_checkpt	 LOAD_CHECKPT`
                        Path to a saved model e.g.
                        /tmp/dedo/PPO_210825_204955_HangGarment-v1(used to re-
                        start training orload model for play if `--play`	 is` set)
  
  
 `--device	 DEVICE`       Name/ID of the device for training.
  
  
 `--rl_algo	 {ApexDDPG,A2C,DDPG,Impala,PPO,SAC,TD3}`
                        Name of RL algo from Stable Baselines to train
  
  
 `--play`	 Load saved model from `--load_checkpt_path` andplay (no
                        training)
  
  
 `--total_env_steps	 TOTAL_ENV_STEPS`
                        Total number of env steps for training
  
  
 `--num_envs	 NUM_ENVS`   Number of parallel envs.
  
  
 `--log_save_interval	 LOG_SAVE_INTERVAL`
                        Interval for logging and saving.

 `--disable_logging_video`
                        Whether to disable dumping video to logger
  
  
 `--use_wandb	 Whether` to enable logging to wandb.ai
  
  
 `--viz	 Whether` to visualize
  
  
 `--debug	 Whether` to print debug info
  
## Simulation args
 `--sim_gravity	 SIM_GRAVITY`
                        Gravity constant for PyBullet simulation.
  
  
 `--sim_freq	 SIM_FREQ`   PyBullet simulation frequency.
  
  
 `--sim_steps_per_action	 SIM_STEPS_PER_ACTION`
                        Number of sim steps per action.
  
## Anchor/grasping args
 `--anchor_init_pos	 x y z`
                        Initial position for an anchor
  
  
 `--other_anchor_init_pos	 x y z`
                        Initial position for another anchors

## SoftBody args
 `--override_deform_obj	 [PATH_TO_DEFORM]`
                        Load custom deformable (note that you have tofill in
                        DEFORM_INFO entry for new items)
  
  
 `--deform_init_pos	 DEFORM_INIT_POS` DEFORM_INIT_POS DEFORM_INIT_POS
                        Initial pos for the center of the deform object
  
  
 `--deform_init_ori	 DEFORM_INIT_ORI` DEFORM_INIT_ORI DEFORM_INIT_ORI
                        Initial orientation for deform (in Euler angles)
  
  
 `--deform_scale	 DEFORM_SCALE`
                        Scaling for the deform object
  
  
 `--deform_bending_stiffness	 DEFORM_BENDING_STIFFNESS`
                        deform spring elastic stiffness
  
  
 `--deform_damping_stiffness	 DEFORM_DAMPING_STIFFNESS`
                        deform spring damping stiffness
  
  
 `--deform_elastic_stiffness	 DEFORM_ELASTIC_STIFFNESS`
                        deform spring elastic stiffness
  
  
 `--deform_friction_coeff	 DEFORM_FRICTION_COEFF`
                        deform friction coefficient
  `--disable_self_collision`
                        Disables self collision in the deformable object
  
  ## Texture args
 `--deform_texture_file	 DEFORM_TEXTURE_FILE`
                        Texture file for the deformable objects
  
  
 `--rigid_texture_file	 RIGID_TEXTURE_FILE`
                        Texture file for the rigid objects
  
  
 `--plane_texture_file	 PLANE_TEXTURE_FILE`
                        Texture file for the plane (floor)
  `--use_random_textures`
                        Randomly selecting a texture for the rigid obj,
                        deformable obj and floor from the texture folder
  
  ## Camera args.
 `--cam_resolution	 CAM_RESOLUTION`
                        RGB camera resolution in pixels (both with and
                        height). Use none to get only anchor poses.
  
  
 `--cam_viewmat	 distance pitch yaw posX posY posZ`
                        Generate the view matrix for rendering camera(not the
                        debug camera). [distance, pitch, yaw, posX, posY,
                        posZ]

  ## Training args. 
These args are shared by `dedo.run_rl_sb3`,`dedo.run_rllib`, `dedo.run_svae`
  
 `--lr	 LR`               Learning rate for training
  
  
 `--reward_strategy	 REWARD_STRATEGY`
                        Which reward strategy to use
  `--uint8_pixels`	 Use CNNs for RL and uint8 in [0,255] for pixels
  
  
 `--flat_obs`	 Flat observations instead of WxHxC
  
  
 `--rllib_use_torch`	 Whether to use torch models for RLlib
  
  
 `--rollout_len	 ROLLOUT_LEN`
                        Episode rollout length
  
  
 `--replay_size	 REPLAY_SIZE`
                        Number of observations to store in replay buffer10K
                        200x200 frames take ~20GBs of CPU RAM
  

 `--unsup_algo	 {VAE,SVAE,PRED,DSA}`
                        Unsupervised learner (e.g. for run_svae.py)