The data we need for the second stage is the following: 
population density by small territories; +
working adults by small territories; +
children under 17 by small territories; +
youth 17-22 by small territories;+
Immigrants by small territories;
lower-income households by small territories; 

Data maps we need to find or build: 
POIs for tourists(museums, entertainments etc);
schools of all levels and Unis; + on preschools

malls, bars and supermarkets; 
Straeto stops; +

we were provided the table with a breakdown of postal codes, years, and age groups:

![image](https://github.com/user-attachments/assets/63c01c6b-fa2a-49f3-a98e-dc1ef54afd03)
but the age groups needed to be specified to kids, adults and elerly, so I ran a query and go the result I needed: 
CREATE TABLE `datathon-443520.sum_pop_2023.population_2023_age_groups_summary` AS
SELECT 
    ar,
    smasvaedi,
    SUM(CASE 
        WHEN SAFE_CAST(REGEXP_EXTRACT(aldursflokkur, r'^\d+') AS INT64) BETWEEN 0 AND 19 THEN SAFE_CAST(`fjoldi` AS INT64)
        ELSE 0 
    END) AS children,
    SUM(CASE 
        WHEN SAFE_CAST(REGEXP_EXTRACT(aldursflokkur, r'^\d+') AS INT64) BETWEEN 20 AND 69 THEN SAFE_CAST(`fjoldi` AS INT64)
        ELSE 0 
    END) AS adults,
    SUM(CASE 
        WHEN SAFE_CAST(REGEXP_EXTRACT(aldursflokkur, r'^\d+') AS INT64) >= 70 THEN SAFE_CAST(`fjoldi` AS INT64)
        ELSE 0 
    END) AS elderly,
    fjoldi_total
FROM 
    `datathon-443520.sum_pop_2023.population_2023`
GROUP BY 
    ar, 
    smasvaedi, 
    fjoldi_total
ORDER BY 
    ar, 
    smasvaedi;
![image](https://github.com/user-attachments/assets/2d954857-05ff-4da8-9f59-ca28af3fa629)



