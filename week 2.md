# Case Study 2 - Pizza Runner
Clean a dataset and uncover insights to optimise a pizza delivery service.

## Entity Relationship Diagram
The case study includes six tables:
- runners: shows when a delivery driver joined the company.
- customer_orders: captures pizza orders. Each row is for a single pizza and shows any changes made to the base recipe. Some orders have multiple pizzas.
- runner_orders: captures the delivery orders. Shows which runner delivered the pizza and if the order was cancelled.
- pizza_names: the names of the pizzas the company offer. Currently there are only two.
- pizza_recipes: captures what toppings come as standard for each pizza offered by the company.
- pizza_toppings: a list of all potential pizza toppings.

<img width="841" height="475" alt="image" src="https://github.com/user-attachments/assets/64ab48fa-3cde-4219-a2b9-2a78c3274d5a" />

\
Both the customer_orders and runner_orders tables required cleaning. The queries used were: 

```sql
SELECT 
	order_id,
	runner_id,
	CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
	CASE WHEN distance = 'null' THEN NULL
	ELSE CAST(RTRIM(distance, 'km') AS float)
	END AS distance,
	CASE WHEN duration = 'null' THEN NULL
	ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
	END AS duration,
	CASE WHEN cancellation = 'null' THEN NULL 
	WHEN cancellation = '' THEN NULL 
	ELSE cancellation
	END AS cancellation
FROM pizza_runner.runner_orders;
```

```sql
SELECT 
	order_id,
	customer_id,
	pizza_id,
	CASE WHEN exclusions = 'null' THEN NULL 
	WHEN exclusions = '' THEN NULL 
	ELSE exclusions
	END AS exclusions,
	CASE WHEN extras = 'null' THEN NULL 
	WHEN extras = '' THEN NULL 
	ELSE extras
	END AS extras,
	order_time
FROM pizza_runner.customer_orders;
```

CASE expressions were used to keep all the null values uniform. The distance and duration columns were CAST to a numeric data type. RTRIM and SPLIT_PART were used to remove the unneeded units to allow for the data type to be changed.

## Case Study Questions - Part A - Pizza Metrics

**Question 1**: How many pizzas were ordered?

```sql
SELECT 
	COUNT(*) AS order_amount
FROM pizza_runner.customer_orders;
```
|order_amount|
|---|
|14|

As each row in the customer_orders table equalled one pizza, counting the rows allowed us to find the total numbers of pizzas ordered. 14 pizzas have been ordered in total.

\
**Question 2**: How many unique customer orders were made?

```sql
SELECT 
	COUNT(DISTINCT order_id) AS number_of_orders
FROM pizza_runner.customer_orders;
```
|number_of_orders|
|---|
|10|

Using DISTINCT counts only unique order ids. 10 orders have been placed with the company. 

\
**Question 3**: How many successful orders were delivered by each runner?

```sql
WITH cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders)
SELECT 
	runner_id AS runner,
	COUNT(*) AS number_of_deliveries
FROM cleaned_runner_orders
WHERE cancellation IS NULL
GROUP BY 
	runner_id
ORDER BY 
	runner_id;
```

|runner|number_of_deliveries|
|---|---|
|1|4|
|2|3|
|3|1|

Any cancelled orders were removed in the WHERE clause. Using COUNT() and GROUP BY allows us to see the number of deliveries by runner. Runner 1 currently has delivered the most orders. Runner 4 has not made any deliveries yet; they joined after the order data ends.

\
**Question 4**: How many of each type of pizza was delivered?

```sql
WITH cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders)
SELECT 
	pizza_name,
	COUNT(*) AS number_of_pizzas_delivered
FROM pizza_runner.customer_orders AS co
JOIN cleaned_runner_orders AS ro
ON co.order_id = ro.order_id
JOIN pizza_runner.pizza_names AS pn
ON co.pizza_id = pn.pizza_id 
WHERE cancellation IS NULL
GROUP BY 
	pizza_name;
```
|pizza_name|number_of_pizzas_delivered|
|---|---|
|Meatlovers|9|
|Vegetarian|3|

A JOIN on runner_orders allowed to remove the orders that were cancelled. A JOIN on the pizza_names table allowed the pizza's name to be in the answer. The Meatlovers pizza is the most popular base pizza option. A quarter of customers choose the Vegetarian pizza.

\
**Question 5**: How many Vegetarian and Meatlovers were ordered by each customer?

```sql
SELECT 
	customer_id,
	pizza_name,
	COUNT(*) AS number_of_pizzas_ordered
FROM pizza_runner.customer_orders AS co
JOIN pizza_runner.pizza_names AS pn
ON co.pizza_id = pn.pizza_id
GROUP BY 
	customer_id, 
	pizza_name
ORDER BY 
	customer_id, 
	pizza_name;
```

|customer_id|pizza_name|number_of_pizzas_ordered|
|---|---|---|
|101|Meatlovers|2|
|101|Vegetarian|1|
|102|Meatlovers|2|
|102|Vegetarian|1|
|103|Meatlovers|3|
|103|Vegetarian|1|
|104|Meatlovers|3|
|105|Vegetarian|1|

Grouping by customer_id and pizza_name allows us to see the breakdown of pizzas ordered by each customer. All but one customer ordered more Meatlovers pizzas than Vegetarian pizzas. However, customer 105 did add bacon to their Vegetarian pizza.

\
**Question 6**: What was the maximum number of pizzas delivered in a single order?

```sql
SELECT
	order_id,
	COUNT(*) AS number_of_pizzas_in_order
FROM pizza_runner.customer_orders
GROUP BY 
	order_id
ORDER BY 
	number_of_pizzas_in_order DESC
LIMIT 1;
```

|order_id|number_of_pizzas_in_order|
|---|---|
|4|3|

Using LIMIT 1 allows us to only see the top answer, which is the maximum answer. The maximum number of pizzas ordered in one go is 3 pizzas. This only happened one time. 

\
**Question 7**: For each customer, how many delivered pizzas had at least 1 change and how many had no changes?

```sql
WITH cleaned_customer_orders AS 
	(SELECT 
		order_id,
		customer_id,
		pizza_id,
		CASE WHEN exclusions = 'null' THEN NULL 
		WHEN exclusions = '' THEN NULL 
		ELSE exclusions
		END AS exclusions,
		CASE WHEN extras = 'null' THEN NULL 
		WHEN extras = '' THEN NULL 
		ELSE extras
		END AS extras,
		order_time
	FROM pizza_runner.customer_orders),
cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders),
if_changes AS
	(SELECT
		order_id,
		customer_id,
		COALESCE(exclusions, extras) AS changes
	FROM cleaned_customer_orders)
SELECT
	customer_id,
	COUNT(changes) AS change,
	COUNT(*) - COUNT(changes) AS no_change
FROM if_changes AS co
JOIN cleaned_runner_orders AS ro
ON co.order_id = ro.order_id 
WHERE cancellation IS NULL
GROUP BY 
	customer_id
ORDER BY 
	customer_id;
```

|customer_id|change|no_change|
|---|---|---|
|101|0|2|
|102|0|3|
|103|3|0|
|104|2|1|
|105|0|1|

Both cleaned tables were needed for this query. The if_changes CTE added a column using COALESCE to see if there were any extras or exclusions, returning the first non-null answer. This column can then be used in counts to calculate the amount of pizzas delivered with and without changes. The only customer to not order a pizza with no changes is customer 103, who requested the removal of cheese from all pizzas. There were more pizzas delivered without changes than with changes.

\
**Question 8**: How many pizzas were delivered that had both exclusions and extras?

```sql
WITH cleaned_customer_orders AS 
	(SELECT 
		order_id,
		customer_id,
		pizza_id,
		CASE WHEN exclusions = 'null' THEN NULL 
		WHEN exclusions = '' THEN NULL 
		ELSE exclusions
		END AS exclusions,
		CASE WHEN extras = 'null' THEN NULL 
		WHEN extras = '' THEN NULL 
		ELSE extras
		END AS extras,
		order_time
	FROM pizza_runner.customer_orders),
cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders),
both_changes AS
	(SELECT
		order_id,
		exclusions||extras AS changes
	FROM cleaned_customer_orders)
SELECT
	COUNT(changes) AS pizzas_with_exclusions_and_extras
FROM both_changes AS co
JOIN cleaned_runner_orders AS ro
ON co.order_id = ro.order_id 
WHERE cancellation IS NULL;
```
|pizzas_with_exclusions_and_extras|
|---|
|1|

Using the || concatenation operator will result in a NULL value if any of the strings are null, meaning the changes column will only show a value if the order had both extras and exclusions. Only 1 pizza has been delivered with both exclusions and extras. This means most pizzas delivered were quite close to the base pizza recipes.

\
**Question 9**: What was the total volume of pizzas ordered for each hour of the day?

```sql
SELECT 
	EXTRACT(hour FROM order_time) AS hour,
	COUNT(*) AS number_of_pizzas
FROM pizza_runner.customer_orders
GROUP BY 
	hour
ORDER BY 
	hour;
```

|hour|number_of_pizzas|
|---|---|
|11|1|
|13|3|
|18|3|
|19|1|
|21|3|
|23|3|

The EXTRACT function extracts only the hour from the order time, which can then be grouped. The busiest hours for pizza orders are 1pm, 6pm, 9pm and 11pm, with 3 pizzas ordered each at these times. This shows that most pizzas are ordered in the evening.

\
**Question 10**: What was the volume of orders for each day of the week?

```sql
SELECT
	TO_CHAR(order_time, 'Day') AS day,
	COUNT(DISTINCT order_id) AS number_of_orders
FROM pizza_runner.customer_orders
GROUP BY 
	day
ORDER BY 
	number_of_orders DESC;
```

|day|number_of_orders|
|---|----------------|
|Wednesday|5|
|Saturday |2|
|Thursday |2|
|Friday   |1|

The TO_CHAR function changes the order date into a string format and extracts the day of the week, which can then be grouped. Most orders were placed on a Wednesday. Maybe this is because it is the middle of the work week to get over the 'hump day'.


## Part B - Runner and Customer Experience

**Question 1**: How many runners signed up for each 1 week period? (week starts 2021-01-01)

```sql
SELECT
	DATE(DATE_BIN('1 week', registration_date, '2021-01-01')) AS week_beginning,
	COUNT(*) AS number_of_runners
FROM pizza_runner.runners
GROUP BY 
	week_beginning
ORDER BY 
	week_beginning;
```

|week_beginning|number_of_runners|
|--------------|-----------------|
|2021-01-01|2|
|2021-01-08|1|
|2021-01-15|1|

The DATE_BIN function allows you to create bins in intervals of your choosing, in this case 1 week. The DATE function removed the time from the week_beginning column. Half of the runners signed up in the first week of business.

\
**Question 2**: What was the average time in minutes it took for each runner to arrive at the Pizza Runner HQ to pickup the order?

```sql
WITH cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders),
delivered_time_to_pickup AS
	(SELECT
		DISTINCT co.order_id,
		runner_id,
		pickup_time - order_time AS time_to_pickup
	FROM pizza_runner.customer_orders co 
	JOIN cleaned_runner_orders AS ro
	ON co.order_id = ro.order_id 
	WHERE cancellation IS NULL)
SELECT 
	runner_id,
	EXTRACT('minute' FROM AVG(time_to_pickup)) AS avg_mins_to_pickup
FROM delivered_time_to_pickup 
GROUP BY 
	runner_id;
```

|runner_id|avg_mins_to_pickup|
|---------|------------------|
|1|14|
|2|20|
|3|10|

Time to pickup was assumed as the time between when the order was placed and when the runner picked up the order. The data is not available to take into consideration if the runner arrives before the pizza is ready. Order time was subtracted from pickup time to get the time to pickup. Each runners deliveries were averaged and the EXTRACT function was used to just show minutes. Runner 3 has the quickest average time to pickup, however they have only had one completed delivery. Runner 2 takes the longest to pickup orders.

\
**Question 3**: Is there any relationship between the number of pizzas and how long the order takes to prepare?

```sql
WITH cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders)
SELECT
	COUNT(*) AS number_of_pizza,
	co.order_id,
	pickup_time - order_time AS time_to_pickup
FROM pizza_runner.customer_orders AS co
JOIN cleaned_runner_orders AS ro
ON co.order_id = ro.order_id 
WHERE cancellation IS NULL
GROUP BY 
	co.order_id, 
	pickup_time, 
	order_time
ORDER BY 
	number_of_pizza DESC;
```

|number_of_pizza|order_id|time_to_pickup|
|---------------|--------|--------------|
|3|4|00:29:17|
|2|3|00:21:14|
|2|10|00:15:31|
|1|7|00:10:16|
|1|8|00:20:29|
|1|5|00:10:28|
|1|2|00:10:02|
|1|1|00:10:32|

This query is similar to the query in the previous question, subtracting order time from pickup time to understand how long it takes for the pizzas to be prepared. The more pizzas there are in an order, the longer the preparation time usually is. Again, the data is not available to tell if any of this time is from waiting for the runner to arrive to pick up the pizzas.

\
**Question 4**: What was the average distance travelled for each customer?

```sql
WITH cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders)
SELECT
	customer_id,
	ROUND(AVG(distance):: numeric, 2) AS avg_distance
FROM pizza_runner.customer_orders AS co
JOIN cleaned_runner_orders AS ro
ON co.order_id = ro.order_id 
WHERE cancellation IS NULL
GROUP BY 
	customer_id;
```

|customer_id|avg_distance|
|-----------|------------|
|101|20.00|
|102|16.73|
|103|23.40|
|104|10.00|
|105|25.00|

The average distance is CAST to numeric to allow the ROUND function to work. Customer average distances have been below 30 km. Distances may differ as customers may be ordering from a different location, or the runner takes a different route than last time. 

\
**Question 5**: What was the difference between the longest and shortest delivery times for all orders?

```sql
WITH cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders)
SELECT
	MAX(EXTRACT(minutes FROM pickup_time - order_time) + duration) -  MIN(EXTRACT(minutes FROM pickup_time - order_time) + duration) AS difference
FROM pizza_runner.customer_orders AS co
JOIN cleaned_runner_orders AS ro 
ON co.order_id = ro.order_id
WHERE cancellation IS NULL;
```

|difference|
|----------|
|44.0|

An assumption was made in this question for delivery time to mean from when the pizza was ordered to when the pizza arrived at the drop off destination. Duration was therefore added to the time to pickup. The EXTRACT function put time to pick up in minutes to add to duration. Subtracting the MIN from the MAX gave the difference in delivery time. There was a difference of 44 minutes. This could be because of the orders with more pizzas taking longer to prepare or due to the distance of the customer from the HQ.

\
**Question 6**: What was the average speed for each runner for each delivery and do you notice any trend for these values?

```sql
WITH cleaned_runner_orders AS
	(SELECT 
		order_id,
		runner_id,
		CAST(NULLIF(pickup_time ,'null') AS timestamp) AS pickup_time,
		CASE WHEN distance = 'null' THEN NULL
		ELSE CAST(RTRIM(distance, 'km') AS float)
		END AS distance,
		CASE WHEN duration = 'null' THEN NULL
		ELSE CAST(SPLIT_PART(duration,'m',1) AS float)
		END AS duration,
		CASE WHEN cancellation = 'null' THEN NULL 
		WHEN cancellation = '' THEN NULL 
		ELSE cancellation
		END AS cancellation
	FROM pizza_runner.runner_orders)
SELECT
	DISTINCT co.order_id,
	runner_id,
	ROUND(distance::numeric/duration::numeric, 2) AS speed
FROM pizza_runner.customer_orders AS co
JOIN cleaned_runner_orders AS ro 
ON co.order_id = ro.order_id
WHERE cancellation IS NULL
ORDER BY 
	runner_id, 
	co.order_id;
```

|order_id|runner_id|speed|
|--------|---------|-----|
|1|1|0.63|
|2|1|0.74|
|3|1|0.67|
|10|1|1.00|
|4|2|0.59|
|7|2|1.00|
|8|2|1.56|
|5|3|0.67|

Dividing distance by duration(time) gave the speed for this query. As the runner undertakes more deliveries, their speed tends to increase. This could be because the runner is more comfortable with the roads around the HQ. 

\
**Question 7**: What is the successful delivery percentage for each runner?

```sql
