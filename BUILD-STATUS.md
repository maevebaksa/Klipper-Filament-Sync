# Unified 2.0.7

This release adds configured FFCP2 camera and switch travel, XY before Z,
and optional backend auto-save to the Mainsail Tool calibration route. The original toolchanger panel is unchanged.

The release workflow applies the patch to a pinned upstream revision and runs
installer tests, lint, frontend unit tests, TypeScript, production bundling and
archive integrity checks. Published installer archives replace this file with
the GitHub Actions build and upstream commit identity. Use the release archive
for installation. A checkout does not include compiled Mainsail.

The IDEX tests simulate printer state and the Moonraker connection. They do
not verify mechanical clearances, a physical switch or a live remote tunnel.
