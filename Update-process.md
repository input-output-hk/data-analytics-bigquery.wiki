The data set ‘cardano-mainnet’ is currently updated every two hours to include the newest [[Db-sync]] blocks.

The comparison of block heights in BigQuery vs. PostgreSQL in [dashboard](https://stats.da.iogservices.io/postgres_bigquery_metrics/)🔗 is also updated every two hours.
It is expected that the data in BigQuery is not at the same block height as in PostgreSQL from ‘db-sync’, however, the data should not deviate too much (e.g. by more than 2000 slots).

([[TODO]]: add graphical overview of the update process)