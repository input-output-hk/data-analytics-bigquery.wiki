## Description

Open https://datastudio.google.com and start building dashboards in Data Studio visualising blockchain data.

## Examples

### Chainview dashboard
Cardano [Chainview](https://datastudio.google.com/reporting/47a1916b-d393-4781-8fa0-e5326353f0cc/page/e700C)🔗 shows a number of graphs about what is happening on the blockchain. You can copy this dashboard and adapt it to your needs.

<img width="1393" alt="image" src="https://user-images.githubusercontent.com/14063171/201313410-8758b98c-9ea0-4a25-af45-6951f7870e24.png">

### Example: query transaction and block data

[example Data Studio report](https://datastudio.google.com/reporting/2b25c7e4-c035-4890-86bc-2d59b8f43054/page/UzeuC)

![DataStudio_screenshot](https://user-images.githubusercontent.com/14063171/201607358-554c4117-6100-4293-aa69-e9dd61128d5c.png)


## Walkthrough

BigQuery provides seamless integration with
[Google Data Studio](https://datastudio.google.com/).

To import the data into the Data Studio:

1.  Create a new report
2.  Select the BigQuery option:

![](https://ucarecdn.com/eaf8f323-2e05-4c0f-ae28-ed292537e56b/)
<p>
Select the table you would like to use as your data source, for example let's use the transactions table `tx` to view the number of transactions per day:
<img width="1715" alt="Screenshot 2022-10-17 at 10 27 39 AM_2" src="https://user-images.githubusercontent.com/3422315/196142420-b066c1d0-a71a-4733-a679-0e3c5aaa6e31.png">
<p>
Create a new chart, a bar chart for example:
<img width="1661" alt="Screenshot 2022-10-17 at 10 32 35 AM" src="https://user-images.githubusercontent.com/3422315/196177775-1b95499e-03ed-4070-88e2-de427b3b2868.png">
<p>
On the right the dimension selected is the `tx_hash`. We would like to view the count of records in the dimension of date. Thus we would need to create a new field in each row, with the date of the transaction, by clicking on the "Add a field" option:
<img width="1202" alt="Screenshot 2022-10-17 at 3 47 08 PM" src="https://user-images.githubusercontent.com/3422315/196181046-cd21bd6c-6d1f-4036-beac-5bca3d766c00.png">

<p>
We can simply use the built-in `DATE` function to select the date from the block:
<img width="1726" alt="Screenshot 2022-10-17 at 11 03 54 AM" src="https://user-images.githubusercontent.com/3422315/196142625-2a252066-3a86-4542-8d62-8ec269cedade.png">

We can also add a new field to calculate if the transaction included a script or not. For example we'll add 1 if the script size is bigger than zero or 0 if it wasn't:
<img width="1719" alt="Screenshot" src="https://user-images.githubusercontent.com/3422315/196142587-a2711923-35af-455f-952f-970825aff0e4.png">

<p>
Adding all the things together, we put the new field block date as a dimension and the the sum of the `has_script` field that we created in the "Metric". In this way we can view the total number of transactions per day, as well as the number of transactions with scripts.
<img width="1661" alt="Screenshot 2022-10-17 at 11 06 47 AM" src="https://user-images.githubusercontent.com/3422315/196182293-6a6aa66e-070a-4829-89b2-d83faea93c4a.png">

You can now be creative and build various charts using the Cardano mainnet dataset!
![](https://ucarecdn.com/041b66fb-07fb-4808-8375-93ca45e7da86/)![](https://ucarecdn.com/5aec3c21-acc7-4163-9307-fea581667fb4/)

See more examples in
[this Data Studio report](https://datastudio.google.com/reporting/2b25c7e4-c035-4890-86bc-2d59b8f43054/page/UzeuC).
