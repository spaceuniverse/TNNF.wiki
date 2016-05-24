#### Data
Example of the data we have:
```bash
[chevron-worker-04.cisco.com:21000] > select * from dts_zd_test limit 10;
Query: select * from dts_zd_test limit 10
+---------------------+--------------------+--------------------+-------------+----------------+
| time                | laf                | tmp                | wellname    | processname    |
+---------------------+--------------------+--------------------+-------------+----------------+
| 2015-10-17 07:10:18 | -435.5150146484375 | 715.4110107421875  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -434.6809997558594 | 170.8240051269531  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -433.8469848632812 | 44.92110061645508  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -433.0130004882812 | 260.7739868164062  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -432.1789855957031 | 1457.300048828125  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -431.3450012207031 | 0                  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -430.510986328125  | 0                  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -429.677001953125  | 686.8159790039062  | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -428.8429870605469 | 599.302978515625   | Ultima13052 | Berger 5H Frac |
| 2015-10-17 07:10:18 | -428.0090026855469 | -55.41320037841797 | Ultima13052 | Berger 5H Frac |
+---------------------+--------------------+--------------------+-------------+----------------+
Fetched 10 row(s) in 0.51s

```

#### Amount of data
Number of rows in the target table:
```bash
[chevron-worker-04.cisco.com:21000] > select count(*) from dts_zd_test;
Query: select count(*) from dts_zd_test
+------------+
| count(*)   |
+------------+
| 1007150550 |
+------------+
Fetched 1 row(s) in 27.06s
```

#### Distribution between processes
Number of rows per process:
```bash
[chevron-worker-04.cisco.com:21000] > select processname, count(*) from dts_zd_test group by processname;
Query: select processname, count(*) from dts_zd_test group by processname
+----------------+-----------+
| processname    | count(*)  |
+----------------+-----------+
| BERGER 5H VSP  | 2283253   |
| BERGER 5H CBL  | 12534268  |
| Berger 5H Frac | 967533305 |
| DEFAULT        | 24799724  |
+----------------+-----------+
Fetched 4 row(s) in 21.94s
```

#### Questions
1. Performance: best practice on 
 * how to store data?
 * what types of charts are the fastest?
 * which data types are better to use?
1. Here is a [combination](http://128.107.33.112/zoomdata/visualization/573c98e6e4b0c4d0a93ac4cb?__target=embedded&key=57443e89e4b086020d4acc5e) of the most useful plots. How to speed things up? Is ZD itself developed for such type of charts?
1. Why there is no full list of distinct attributes? (on [Line trend: attribute values](http://128.107.33.112/zoomdata/visualization/573c3a80e4b0c4d0a93256ab?__target=embedded&key=57443c6ce4b086020d4aaeb9)) How to get one? 
1. Step size for attributes: there is variation in step size for time (say you choose HOUR scale) - step size may change from 1 HOUR to 2-3-4-5 HOURs. Is there a possibility to force same behavior for other attributes? (say on this [HeatMap](http://128.107.33.112/zoomdata/visualization/573dbbf2e4b086020cf0122f?__target=embedded&key=57443d5ae4b086020d4abbbc))
1. Overall picture we want be able to build (simplified version): assume we have a data gathered once per minute from 3000 sensors. We want be able to plot how gathered data (temperature) evolve with time on different sensors. It is highly correlated data, so no need to plot data from every sensor. Will be enough to plot say 50 graphs from sensors # 1000 to 2000 (with step = 20) and taking AVG for every step over sensors/time. Any suggestion how to achieve that?
1. After app upgrade we have problem like this [screen shot](http://joxi.ru/MAjoJGzFv3wZwr) when I try to create a new Blank chart using existed datasource with next columns:
```
+-------------------------+--------------------+--------------------+-------------+----------------+
| _ts                     | id                 | channel-0          | channel-1   | channel-2      |
+-------------------------+--------------------+--------------------+-------------+----------------+
| 2016-04-27 17:25:38.000 | 0                  | 0                  | 0.31415927  | 0.9424778      |
| 2016-04-27 17:25:40.000 | 1                  | 0.31415927         | 0.31415927  | 0.62831855     |
+-------------------------+--------------------+--------------------+-------------+----------------+
```