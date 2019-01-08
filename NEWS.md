* **Latest Packages available from:** ppa:dns-stats/presenter

* **Source code available at:**      https://github.com/dns-stats/hedgehog

* **Documentation:** [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

* **Upgrade procedure:** [Upgrade](https://github.com/dns-stats/hedgehog/wiki/Hedgehog_Upgrade_Guide_(to_Packages).pdf)

### 2019-01-08: 2.4.2 is released

* Improve validation of URL parameters to fix a SQL injection attack. The attack
  can potentially leak data available to the user that the web server connects
  to the database as. In the default configuration this is the 'www-data'
  read-only user with access to only the Hedgehog database.


### 2018-05-10: 2.4.1 is released

* The only change is an update to the packaging that switches the postgres 9.3
  packages from 'depends' to 'suggests' to allow the user to choose the DB 
  version.


### 2017-08-22: 2.4.0 is released

Please note this release updates the License to MPL!

Changelog:
* Improved error handling when trying to insert invalid data into db 
* Renamed Node Statistics to Query Statistics in plot dropdown
* New configuration option to hide 'node' selection on web interface
* Add new graph for Server IP address vs transport (UDP/TCP)
* Changed license to MPL
* Added ability to re-name and remove nodes
* Tested with Postgesql-9.6


### 2016-10-13: 2.3.0 is released

**Latest Packages available from:** ppa:dns-stats/presenter

**Source code available at:**      https://github.com/dns-stats/hedgehog

**Documentation:** [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Upgrade procedure:** [Upgrade](https://github.com/dns-stats/hedgehog/wiki/Hedgehog_Upgrade_Guide_(to_Packages).pdf)

Changelog:
* Add ability to filter the server addresses displayed in the 'By server IP
  address' plot. Controlled by the database_update_service_addr script.
* Add new 'By region' graph which is now the default. This graph always groups
  the results by Region. The 'By node' graph now always displays a line per node
  regardless of the node selection (previously it grouped by Region when all
  nodes were selected).
* Default plot is now a configuration option. To specify a plot use the 'Hedgehog
  internal plot name' as listed in the User Guide.
* Update RSSAC report header format to match RSSC002v3 report.
* Enhancements to datafiles_create_summary script.


### 2016-09-02: 2.2.0 is released

**Latest Packages available from: ppa:dns-stats/presenter

**Source code available at:      https://github.com/dns-stats/hedgehog

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

Changelog:
* Add a new plot for DNSKEY queries vs ASN

### 2016-08-17: 2.1.1 is released

This is a bug fix release to address an urgent issue effecting the generation of next months DB partitions. Without this fix data imports will fail on 1st Oct 2016.

*IMPORTANT*: After upgrading all users should manually run the following command to ensure the DB partitions for next month are successfully created:

  sudo -u hedgehog hedgehogctl database_manage_partitions -m 2016-09

**Latest Packages available from:** ppa:dns-stats/presenter

**Source code available at:**      https://github.com/dns-stats/hedgehog

**Documentation:** [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

Changelog:
* Fix issue with database_manage_partitions script where generating tables for
  -09 and -10 months didn't work
* Add additional check on input parameters
* Modify instructions due to issue with latest build of rcpp
* Migrate to install from packages only from 2.1.1


### 2016-06-20: 2.1.0 is released

We are pleased to announce the production release of 2.1.0 (code name 'Daurain') is now available:

**Download**:      [2.1.0](https://github.com/dns-stats/hedgehog/archive/2.1.0.tar.gz)

**SHA256 Checksum**: 7434ec01d068f63e09a2539c3f11fae190c5cfb2d2f6b581586dad4908127377

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)


### 2016-06-03: 2.1.0rc3 is released

A further release candidate of Hedgehog 2.1.0 (code name 'Daurain') is now available for testing:

**Download**:      [2.1.0rc3](https://github.com/dns-stats/hedgehog/archive/2.1.0rc3.tar.gz)

**SHA256 Checksum**: afe4b86349db7930e31d45ccf3d69a2965e15a113ca5dd5522ce078e66160647

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* Add option to specify number of processes for refile_and_grok to use
* Fix connection issue in update_tlds_from_zone script
* Make hedgehogctl produce correct tools list for split installs
* Minor documentation fixes

### 2016-05-20: 2.1.0rc2 is released

A second release candidate of Hedgehog 2.1.0 (code name 'Daurain') is now available for testing:

**Download**:      [2.1.0rc2](https://github.com/dns-stats/hedgehog/archive/2.1.0rc2.tar.gz)

**SHA256 Checksum**: 1dc072d8b83a15df61d5e2b2e6b5bdb222fbb3182e9eb7810de425e8424093a4

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* Add default server for drop down as a config option
* Fix alphabetical sorting of Country/City/Instance in node tab
* Fix detection of correct user when running from cron jobs

### 2016-05-11: 2.1.0rc1 is released

A release candidate of Hedgehog 2.1.0 (code name 'Daurain') is now available for testing:

**Download**:      [2.1.0rc1] (https://github.com/dns-stats/hedgehog/archive/2.1.0rc1.tar.gz)

**SHA256 Checksum**: 6b0575370dd7252f5419a0958438685642d98bb5446c0dd498eeaebe93c8e37c

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* Packaging update for RPostgreSQL (thanks Ondrey Sury)

### 2016-04-20: 2.1.0b2 is released

A beta release of Hedgehog 2.1.0 (code name 'Daurain') is now available for testing:

**Download**:      [2.1.0b2](https://github.com/dns-stats/hedgehog/archive/2.1.0b2.tar.gz)

**SHA256 Checksum**: 27fa22ec57ca3f05e1793baed1844b8d494d6514ab21031f322a3dd964a56313

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* See the [release] (https://github.com/dns-stats/hedgehog/releases/tag/2.1.0b2) for a full changelog

### 2015-07-11: 2.0.0rc2 is released

A release candidate of Hedgehog is now available for testing:

**Download**:      [2.0.0rc2](https://github.com/dns-stats/hedgehog/archive/2.0.0rc2.tar.gz)

**SHA256 Checksum**: 5eda248f3fb7929b6398cee72090d048ccd698a6eeef21479f9765ab752cb881

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* Documentation source is added to support packaging. Users already using rc1 do not need to upgrade to this release.


### 2015-05-29: 2.0.0rc1 is released

A release candidate of Hedgehog is now available for testing:

**Download**:      [2.0.0rc1](https://github.com/dns-stats/hedgehog/archive/2.0.0rc1.tar.gz)

**SHA256 Checksum**: dc87e0ecb257b1cce5687cd082296750eeaa204b879009b67d1a8674551ddc51

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* Allow building of just the data manager or just the web interface by adding
  --disable-web and --disable-data-manager options to configure
* Installed tools in libexec/hedgehog/ and removed hedgehog prefix and 
  .sh extension
* Created a hedgehogctl control script to wrap the tools.
* Renamed several tools and made arguments consistent. Separate the RSSAC report
  scripts to better align with split installs
* Improved install instructions
* Removed the install-rpg target and made installation of the RPostgreSQLHelper
  consistent with other R packages that need installing.
* Add missing check for SED in configure

Note: A debian package for 2.0 should be available shortly (thanks Ondrej Sury)


### 2015-05-05: 2.0.0b2 is released

The latest beta release of Hedgehog is now available for testing:

**Download**:      [2.0.0b2](https://github.com/dns-stats/hedgehog/archive/2.0.0b2.tar.gz)

**SHA256 Checksum**: b6fe42e661524472999d7f8251ff315c74be57fe5eef0464aef0a60664ebd741

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

**Changelog**:
* Support for Vagrant Provisioning (thanks melalj)
* Various installation changes to support packaging (thanks arhbkb)
* Changed the yaml parsing to use the Perl YAML::Tiny library
* Changed the default_interactive_plot_type to svg (instead of flash)
* Static Traffic Volume plot is now faceted by Transport vs IP version
* Traffic Query/Response Difference plots added (requires R package dplyr)
* RPostgreSQLHelper installed as separate package. This requires running
 'make install ; make install-rpg' on installation now.
* Added vertical axis labels to googlevis line charts
* Added node_id index to data tables
* Added support for connecting to a remote database and password support
* Fixed color palette in annotated charts
* Work around for bug: mages/googleVis#14
* Improved old xml tar script
* Improvements to database creation and upgrade scripts


### 2014-09-09: 2.0.0b1 is released

The first beta release of Hedgehog is now available for testing:

**Download**:      [2.0.0b1](https://github.com/dns-stats/hedgehog/archive/2.0.0b1.tar.gz)

**SHA256 Checksum**: 7e862e39a8b563ed1bf262d0e92af3cf5e2e65523fda0bdcc243f01810b672f1

**Documentation**: [GitHub Wiki Documenation](https://github.com/dns-stats/hedgehog/wiki/Documentation)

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