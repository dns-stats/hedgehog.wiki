Hedgehog was initially developed for [ICANN](http://www.icann.org/) by [Sinodun IT](http://sinodun.com/). It was presented at [RIPE 67](https://ripe67.ripe.net/presentations/245-dknight-ripe67-hedgehog.pdf) in 2013 and deployed as ICANN's public DNS statistics collector in early 2014. ICANN currently use version 1.1.1 of Hedgehog. 

The Hedgehog code is being generalised and re-factored to support use by other operators. This has involved changes to the configuration, addition of multiple server support and enhancements to the maintenance scripts. As a result of these changes the first open source version of Hedgehog will be the 2.0.0 release.

Hedgehog consumes the XML (or DAT) data produced by the DSC tool and stores the processed data in a PostgreSQL database. The data is presented via a web interface which uses R, R-Apache, HTML5, javascript and googleViz. One long term goal is utilise R to add statistical analysis capabilities to the front end.   

