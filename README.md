

## Task 1: Places on the AWS map
- Date I checked: 25th December 2026
- Regions = 40, Availability Zones = 127, CloudFront POPs (edge locations) = 750+

| Region in Dubai | Code | Zones | Opt-in needed? |
|---|---|---|---|
| 1 |Middle East (UAE) | me-central-1 |3 |Required |

## Task 2: Distance from my laptop
- My city and internet (Wi-Fi or mobile): Ahilyanagar , Wifi

| Region | My guess (1 = nearest) | Smallest time in ms |
|---|---|---|
| UAE |3 Nearest |145.869|
| Tel Aviv |3 Nearest |230.957 |


## Task 3: Region for Sai Stationery
| Check | UAE| Tel Aviv | Singapore | Ohio |
|---|---|---|---|---|
| Data stays in Dubai | Yes | No |
| Time from my laptop (ms) | 145.869 |230.957 | 
| t3.micro price per hour ($) | $0.0125 | $0.012 |
| t3.micro price per month ($) | $9.12  | $8.76 |
| EC2, RDS and S3 available? | Yes | Yes | 

- **Decision:** Middle East (UAE) ,me-central-1
- **Reason 1 (data):** The data remains inside Dubai which allows reduces the risk of customer disatisfaction which can happen if the latency is delayed 
- **Reason 2 (speed):** As most of the customers fall to be in Dubai itself the average speed would be 160.256 ms which would make it easier for users to reach the website faster
- **Reason 3 (cost or services):** The monthly rate of using an instance would be $9.14 which is a bit more as compared to Tel Aviv region but we are prioritizing speed hence we have to compromise the cost difference and pay a bit more
- **What we give up:** We give up an opportunity of using the Tel Aviv region of Israel which costs $0.46/mo less than what we are currently using.  
- **Place for the backup copy, and why:** We can use Tel Aviv Region for backup copy, The data we store stays in there and we need the instance to be running 24/7 we can just enable timely backup which will help us save cost and have an backup ready so the data loss will be as less as possible
