
### Recherche de sites à partir d'un code parcelle 

```sql
SELECT * FROM kelrisks.basol A,
	(SELECT geog from kelrisks.cadastre WHERE code='930290000K0119') B,
	st_distancesphere(A.geog, B.geog) as distance
	WHERE st_distancesphere(A.geog, B.geog) < 100
	ORDER BY st_distancesphere(A.geog, B.geog)  
```

* Les résultats dont la précision est `parcel` et la distance `0` sont à afficher en gros 
* Les résultats dont la précision est `municipality` et la distance `0` sont à afficher dans la commune 
* Les résultats dont la précision est `parcel` et la distance > 0 sont à afficher dans l'analyse à 100m


### Recherche de sites à partir d'un code commune, d'une section et d'un numéro 

```sql
SELECT * FROM kelrisks.basol A,
	(SELECT geog from kelrisks.cadastre WHERE commune='93029' AND section='K' and numero='119') B,
	st_distancesphere(A.geog, B.geog) as distance
	WHERE st_distancesphere(A.geog, B.geog) < 100
	ORDER BY st_distancesphere(A.geog, B.geog)  
```
* Les résultats dont la précision est `parcel` et la distance `0` sont à afficher en gros 
* Les résultats dont la précision est `municipality` et la distance `0` sont à afficher dans la commune 
* Les résultats dont la précision est `parcel` et la distance > 0 sont à afficher dans l'analyse à 100m

### Recherche de sites à partir de coordonnées `(lat, lon)` et d'un `adresse_id`

```sql
SELECT * FROM  
	(SELECT *,
		CASE 
			WHEN adresse_id IS NULL THEN 'false'
			WHEN adresse_id = '93029_3180_00030' THEN 'true'
			ELSE 'false'
		END as is_adresse_match
	FROM kelrisks.basol) A,
	(SELECT geog 
		FROM kelrisks.cadastre 
		WHERE st_dwithin(
				st_setsrid(st_makepoint(2.4372, 48.9296), 4326),
				geog,
				(100. / 100000.)
			)
		ORDER BY st_distance(st_setsrid(st_makepoint(2.4372, 48.9296), 4326), geog)
		LIMIT 1
		) B,
	st_distancesphere(A.geog, B.geog) as distance
	WHERE st_distancesphere(A.geog, B.geog) < 100
	ORDER BY st_distancesphere(A.geog, B.geog) 
```
* Les résultats dont la précision est `parcel` et la distance `0` ou pour lesquels `is_adresse_match==true` sont à afficher en gros 
* Les résultats dont la précision est `municipality` et la distance `0` sont à afficher dans la commune 
* Les résultats dont la précision est `parcel` et la distance > 0 sont à afficher dans l'analyse à 100m