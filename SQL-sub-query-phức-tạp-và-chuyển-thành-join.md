# SUB QUERY 
```<?php
$sql = "SELECT
	`booking_seat_schedules`.`id`,
	`booking_seat_schedules`.`restaurant_code`,
	`booking_seat_schedules`.`source`,
	`booking_seat_schedules`.`seat_amount`,
	`booking_seat_schedules`.`start_time`,
	`booking_seat_schedules`.`end_time`,
	(
	SELECT
		COUNT(booking_info.id) 
	FROM
		booking_info 
	WHERE
		booking_seat_schedules.restaurant_code = booking_info.restaurant 
		AND `booking_info`.`source` = `booking_seat_schedules`.`source` 
		AND `booking_info`.`status` IN ( 1, 11, 99 ) 
		AND ( `booking_info`.`start` BETWEEN `booking_seat_schedules`.`start_time` AND `booking_seat_schedules`.`end_time` ) 
	) AS total_booking 
FROM
	`booking_seat_schedules` 
WHERE
	((
			booking_seat_schedules.start_time <= '2021-06-12 00:00:00' AND booking_seat_schedules.end_time >= '2021-06-12 00:00:00' 
			) 
		OR ( DATE( booking_seat_schedules.start_time ) = '2021-06-12' ) 
		OR ( DATE( booking_seat_schedules.end_time ) = '2021-06-12' ) 
	) 
	AND `booking_seat_schedules`.`source` = 2 
	AND `booking_seat_schedules`.`restaurant_code` = 3";
```

# Convert thành join cải thiện tốc độ
```
SELECT
	`booking_seat_schedules`.`id`,
	`booking_seat_schedules`.`restaurant_code`,
	`booking_seat_schedules`.`source`,
	`booking_seat_schedules`.`seat_amount`,
	`booking_seat_schedules`.`start_time`,
	`booking_seat_schedules`.`end_time`,
	COUNT(booking_info.id) AS total_booking  
FROM
	`booking_seat_schedules` 
LEFT JOIN `booking_info` ON booking_seat_schedules.restaurant_code = booking_info.restaurant 
AND `booking_info`.`source` = `booking_seat_schedules`.`source` 
		AND `booking_info`.`status` IN ( 1, 11, 99 ) 
		AND ( `booking_info`.`start` BETWEEN `booking_seat_schedules`.`start_time` AND `booking_seat_schedules`.`end_time` ) 
WHERE
	((
			booking_seat_schedules.start_time <= '2021-06-12 00:00:00' AND booking_seat_schedules.end_time >= '2021-06-12 00:00:00' 
			) 
		OR ( DATE( booking_seat_schedules.start_time ) = '2021-06-12' ) 
		OR ( DATE( booking_seat_schedules.end_time ) = '2021-06-12' ) 
	) 
	AND `booking_seat_schedules`.`source` = 2 
	AND `booking_seat_schedules`.`restaurant_code` = 3
	GROUP BY booking_seat_schedules.id
```

```
SELECT
	`booking_seat_schedules`.`id`,
	`booking_seat_schedules`.`restaurant_code`,
	`booking_seat_schedules`.`source`,
	`booking_seat_schedules`.`seat_amount`,
	`booking_seat_schedules`.`start_time`,
	`booking_seat_schedules`.`end_time`,
	COUNT(booking_info.id) AS total_booking  
FROM
	`booking_seat_schedules` 
LEFT JOIN `booking_info` ON booking_seat_schedules.restaurant_code = booking_info.restaurant 
AND `booking_info`.`source` = `booking_seat_schedules`.`source` 
		AND `booking_info`.`status` IN ( 1, 11, 99 ) 
		AND ( `booking_info`.`start` BETWEEN `booking_seat_schedules`.`start_time` AND `booking_seat_schedules`.`end_time` ) 
WHERE
	(('2021-06-12 00:00:00' BETWEEN booking_seat_schedules.start_time AND booking_seat_schedules.end_time
			) 
		OR ( DATE( booking_seat_schedules.start_time ) = '2021-06-12' ) 
		OR ( DATE( booking_seat_schedules.end_time ) = '2021-06-12' ) 
	) 
	AND `booking_seat_schedules`.`source` = 2 
	AND `booking_seat_schedules`.`restaurant_code` = 3
	GROUP BY booking_seat_schedules.id
```