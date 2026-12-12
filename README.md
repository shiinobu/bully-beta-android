# bully-status

Remote switches for the Bully Wii Android Beta (read by `BetaGate.java`).

- `beta-channel.json`: the Beta (`com.shiinobu.bully.beta`). No file = the Beta keeps running.
- `beta-channel-<track>.json`: a closed test track (`-PbullyBetaTrack=<track>`). No file = that test is closed.
- `enabled`: false locks every Beta and shows `message`.
- `min_beta`: Betas with a lower number lock and show `min_beta_message`.
