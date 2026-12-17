# Private GitHub Pages draft

This folder is an offline preview and staging package, staged in the private repository but not published.
Open docs/index.html in a browser. Its firmware and source downloads are the exact local v0.8 files, plus the previous v0.7 fallback; there are no live payment actions other than the existing optional Buy Me a Coffee link.

## How it becomes a GitHub site
1. After approving the site wording and validating the firmware, create/stage a separate JMR-Meter repository in the robiaman account. Preserve the upstream git history and original source license/credits when importing the complete firmware project. Keep existing DipStick forks and pull requests intact.
2. Add this docs folder and a reviewed README.md to the firmware repository, without overwriting upstream documentation/credits inadvertently.
3. Publish matching binary and corresponding source as a pre-release in GitHub Releases. The local preview downloads are included for testing; update docs/index.html and README links to the actual release assets and remove duplicate docs/downloads files if desired. Clearly label the physical test status.
4. When authorized to publish, configure the repository's Settings > Pages > Deploy from a branch > main > /docs. The proposed project URL is https://robiaman.github.io/JMR-Meter/; it does not exist until configured.
5. Verify the site on desktop/mobile, links/downloads, payment profile and QR code. If desired, the optional Buy Me a Coffee floating widget can be integrated later; the current page uses a normal direct profile link without a third-party script.
6. Future updates: update source, create a tagged release with matching binary/source, update homepage release status then push approved docs changes. Firmware stored in Releases is separate from web page content.

Do not publish until Jean-Marc has read and approved the wording and destination. All firmware measurement results shown in screenshots are simulated/illustrative. Version 0.8 still awaits physical validation.
