### 2014-09-09: 2.0.0b1 is released

The first beta release of Hedgehog is now available for testing:

**Download**:      [2.0.0b1] (https://github.com/dns-stats/hedgehog/archive/2.0.0b1.tar.gz)

**SHA256 Checksum**: 7e862e39a8b563ed1bf262d0e92af3cf5e2e65523fda0bdcc243f01810b672f1

**Documentation**: [GitHub Wiki Documenation] (https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* Database schema changes: Plot table split into 3 and replaced by a view. Added explicit handling of plots based on 2 datasets. ****** Database version bumped - not backwards compatible *****
* Added new config option 'default_interactive_plot_type' to hedgehog_gui.yaml. This can be used to generate SVG interactive plots instead of the default interactive plots which require Flash.
* Issue-#1: hedgehog_gui.yaml configuration file is now installed in `<prefix>/etc/hedgeghog`
* Database version mismatch now reported correctly in the GUI

**Notes**:
* The planned database schema changes are now complete. In the unlikely event of further changes during the beta phase upgrade scripts will be provided to ensure backwards compatibility.

### 2014-08-27: 2.0.0a1 is released

We are pleased to announce the release of 2.0.0a1 of Hedgehog. This is an alpha release for testing purposes - all feedback is welcomed!

https://github.com/dns-stats/hedgehog/releases/tag/2.0.0a1

Note that there may some minor changes to the installation and database schema (which may not be backwards compatible) so this is not yet at beta. We plan to have a beta available in early September. 