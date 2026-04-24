# KKBodyMonitor

Umbrella repository scaffold for the standalone BodyMonitor product.

Intended submodules:
- `BodyMonitorCore`
- `SharedPasCore`

Suggested bootstrap flow:
1. Replace `<org>` in `.gitmodules.example` with the final GitHub owner or organization.
2. Rename `.gitmodules.example` to `.gitmodules` after the remote repos exist.
3. Run `./init-submodules.ps1`.
4. Open `KKBodyMonitor.code-workspace` in VS Code.
