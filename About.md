Hedgehog was originally developed for [ICANN](http://www.icann.org/) by [Sinodun IT](http://sinodun.com/). It was presented at [RIPE 67](https://ripe67.ripe.net/presentations/245-dknight-ripe67-hedgehog.pdf) in 2013 and deployed as ICANN's public DNS statistics collector in early 2014. It was developed closed source during the proof of concept and early production phases. ICANN currently use version 1.1.1 of Hedgehog. 

The Hedgehog code has now being generalised and re-factored to support use by other operators and the greater DNS community. This has involved changes to the configuration, addition of multiple server support and enhancements to the maintenance scripts. As a result of these changes the first open source version of Hedgehog will be the 2.0.0 release. Hedgehog was released open source under the Apache License, Version 2.0 in August 2014. It was updated to an MPL license
in the 2.4.0 release in Aug 2017.

Hedgehog consumes the XML (or DAT) data produced by the DSC tool and stores the processed data in a PostgreSQL database. The data is presented via a web interface which uses R, R-Apache, HTML5, javascript and googleViz. A long term goal is to utilise R to add statistical analysis capabilities to the front end.   

