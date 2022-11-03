The data of the past full epoch between ‘db-sync’ and BigQuery is validated on every epoch boundary. For this, we compute the data hashes in canonical order in both databases and compare them.

We record the results of this comparison. They can be inspected through this [dashboard](https://datastudio.google.com/reporting/cddef62a-c257-48c7-b772-1b9fc4970498)🔗.

