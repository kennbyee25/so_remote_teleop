# Roadmap — SO-101 remote teleop → collect, train, evaluate
_Last reviewed: 2026-12-11_

Goal: turn the working remote teleop rig into a full imitation-learning loop: record demonstrations over the network, train policies on them, measure success on the real arm. Then use the remote setup for something original: how network latency shapes demonstration quality.

Prioritised risk-first: the riskiest unknown (can we record camera data on the follower side at all?) comes before anything that depends on it.

## Now
- [ ] **Tutorial pass: LeRobot imitation learning on a real robot.** P1 · S · Kenneth · [LeRobot docs: IL on real robots](https://huggingface.co/docs/lerobot/il_robots). Read through record → train → evaluate once, locally, before adapting it to the remote setup. *Done when:* each step has been run (or dry-run) once and notes on the commands are in `notes/`.
- [ ] **Spike: record on the follower side.** P1 · S · Kenneth. Cameras must sit with the follower, so flip roles: tunnel the *leader* to the follower machine and run `lerobot-record` there. *Done when:* one 10 s episode with one camera plays back correctly in the dataset visualizer. *Risk to answer:* can a Raspberry Pi encode video at the target frame rate, or does recording need a laptop on the follower side?
- [ ] **Cameras mounted.** P1 · S · Kenneth. One wrist camera and one fixed scene camera, rigidly mounted, with lighting that stays consistent between sessions. *Done when:* both streams appear in a recorded episode.

## Next
- [ ] **Dataset v1: one task, ~50 episodes.** P1 · M. Pick-and-place (block → cup), fixed start region, recorded through remote teleop. Push to the Hugging Face Hub with a dataset card listing task, cameras, fps and teleop network path. *Done when:* the dataset is public and loads with `LeRobotDataset`.
- [ ] **Policy v1: ACT.** P1 · M · [ACT / ALOHA](https://tonyzhaozh.github.io/aloha/). Train on the homelab GPU node. *Done when:* 20 real-arm trials with a recorded success rate, and the checkpoint on the Hub.
- [ ] **Eval harness.** P2 · S. A fixed protocol (start positions, trial count, success definition) plus a script that logs each trial, so every policy is scored the same way. *Done when:* ACT's score is reproducible on a second day.
- [ ] **Policy v2: SmolVLA fine-tune.** P2 · M · [LeRobot docs: SmolVLA](https://huggingface.co/docs/lerobot/smolvla), [Arm learning path: fine-tune SmolVLA on SO-101](https://learn.arm.com/learning-paths/laptops-and-desktops/finetune-smolvla-lerobot/). Same dataset plus a language instruction. *Done when:* ACT and SmolVLA are compared on the same eval protocol.

## Later / ideas
- [ ] **Latency study.** P2 · L. Inject controlled delay into the TCP tunnel (for example `tc netem`), record dataset slices at several delays, and measure:
  - demo quality: jerk, idle time, episode length, retries
  - success rate of policies trained on each slice

  Publish the findings and a dashboard. This is the original contribution: no one else has this exact rig.
- [ ] **Dataset quality dashboard.** P3 · M. Per-episode metrics (duration, smoothness, gripper events, dropped frames) for filtering bad demos before training.
- [ ] **HiWonder hand on the follower, glove as input.** P2 · L · [research index](https://github.com/kennbyee25/so101-hand-glove-research), [Seeed AmazingHand + SO-101 template](https://wiki.seeedstudio.com/soarm_amazinghand_teleop/). Spike first: does the glove expose raw finger angles over Bluetooth or only gestures?
- [ ] **Sim side.** P3 · L · [NVIDIA: sim-to-real with SO-101](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/). Mirror the task in simulation and compare sim-trained and real-trained policies.

## Blocked / waiting
- [ ] Camera hardware: which cameras are available?
- [ ] Hand model: uHand 2.0 or uHand UNO? It decides which glove docs apply.
- [ ] GPU node availability for training runs.

## Done
- [x] 2026-10 Remote teleop over Tailscale: socat PTY tunnel, systemd bridge, jitter-robust Feetech patches, works in both directions.
