Q: I see an error in the dsc-extractor.log file like:

`Format 2 runtime error: ERROR:  relation "dsc.data_server_a_pcap_stats_2013_04" does not exist`
`LINE 1: INSERT INTO dsc."data_server_a_pcap_stats_2013_04" (server_i...`

What is wrong?

A: This will occur if the database table for the specified month does not exist in the database. Make sure to run the `<prefix>/bin/hedgehog_database_manage_partitions.sh` script for that month.