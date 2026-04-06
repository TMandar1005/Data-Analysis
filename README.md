# Data-Analysis

SELECT * FROM loads LIMIT 3;

SELECT
	load_type,
	COUNT(*) as total_loads,
	ROUND(AVG(revenue), 2) as avg_revenue,
	ROUND(AVG(revenue / weight_lbs), 4) as rev_per_lb
FROM loads
GROUP BY load_type
ORDER BY rev_per_lb DESC;

SELECT
	route_id,
	COUNT(*) as frequency,
	SUM(revenue) as total_route_revenue,
	AVG(revenue) as ticket_size
FROM loads
GROUP BY route_id
HAVING frequency > 1
ORDER BY ticket_size DESC LIMIT 10;

SELECT
	r.origin_city,
	r.destination_city,
	l.load_type,
	l.revenue,
	l.weight_lbs
FROM loads AS l
JOIN routes as r ON l.route_id = r.route_id
WHERE l.revenue > 2000
ORDER BY l.revenue DESC LIMIT 10;
