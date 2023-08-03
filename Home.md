<h1> NB. This project is no longer maintained. It has moved here: https://github.com/Blockchain-Data-Analytics/Cardano_on_BigQuery/wiki<h1>

Welcome to _**Cardano on BigQuery**_

Access the project on Google's BigQuery: [iog-data-analytics.cardano-mainnet](https://console.cloud.google.com/bigquery?project=iog-data-analytics&supportedpurview=project&ws=!1m4!1m3!3m2!1siog-data-analytics!2scardano_mainnet)

This project has been arising from the needs to analyse on-chain data from [[Cardano]]'s blockchain.
We run [[Db-sync]] to map the blockchain data to a relational model in PostgreSQL. Every _n_ hours (currently: two hours) we export and update these data on [[BigQuery]] via a defined [[Update process]].

The state of the data can be inspected through its [dashboard](https://stats.da.iogservices.io/postgres_bigquery_metrics/)🔗.

After every epoch, [[Data validation]] is run on the completed epoch and the data compared between BigQuery and PostgreSQL. The results of these comparisons are kept in a table and can be inspected through this [dashboard](https://datastudio.google.com/reporting/cddef62a-c257-48c7-b772-1b9fc4970498/page/tEnnC)🔗.
