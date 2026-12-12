# PVC fork maintenance

This fork tracks the Squaremap overlay for Folia ticking regions. The PVC
maintenance branch is `pvc/main`. Its initial base is upstream commit
`001b7c67b0e77422eaf2b3eb4915407dc59fcbd1`, which retains the 1.1.0 release
source and adds the upstream GPLv3 license.

- Fetch `upstream` to review new releases and maintain the PVC branch. Publish
  PVC commits and version tags to `origin`.
- Use JDK 21 or later with Maven. Run `mvn -B -ntp clean verify` and use the shaded
  `target/SquaremapFoliaRegions-<version>.jar`. In the PVC workspace, run the
  build through the shared T284 gate.
- Preserve the Java 21 compilation target, the plugin name, and the Squaremap
  layer key. Keep the public-field fallback for Folia 1.21.11 and the public
  accessors for Folia 26.2.
- Qualify each candidate on isolated Folia 1.21.11 and 26.2 with matching
  Squaremap versions. In the browser, enable Regions, check separated regions
  against their in-game positions, and add or remove a region while the map
  stays open and terrain rendering is disabled.

[PVC origin](https://github.com/iperrealistico/Squaremap-Folia-Regions)
· [Canonical upstream](https://github.com/onurrrk/Squaremap-Folia-Regions)
