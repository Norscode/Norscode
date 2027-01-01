# Preserved baseline candidates, not installed seeds

These byte copies preserve the earlier qualified macOS ARM64 generator and CLI outside the disposable build tree. They do not replace bin/nc, dist or any normal selection. The original qualification manifest is copied without relocation or edits; its binary path still names the original build location. A copied manifest is not a new qualification.

CLI SHA-256: 54cfc2cd553f0def49b4bd224b9dddf393a22f7c3fbd4d3bf098580fb3d443dc.
Generator SHA-256: ad7b90a7a974f054cefd10d3e79159cc262b373e4df10c11dbbfb511ce6b7971.

This baseline has the known repeated binary-read allocation defect. It is retained for reproduction and bootstrap history; the corrected generation is qualified separately.
