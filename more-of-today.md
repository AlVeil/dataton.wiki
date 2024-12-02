after getting the data in the format we want, we need to put several data sets into one AI model, they are all in different formats:
1. population_2023_age_groups_summary - all small areas by code, age groups (kids, adults, elderly) from 2023 and 2024 as a CSV;
![image](https://github.com/user-attachments/assets/b0a46e72-e82e-42cf-a32e-0f26ef4894fe)
2. Straeto 20 most popular - 20 most popular bus stops in 2023 as a CSV;
![image](https://github.com/user-attachments/assets/88a9c308-720c-47bd-ae7b-b9124f3fb6c7)
3. reykjavik_bus_lines - the suggested lines for the new public transport as a geojson file;
![image](https://github.com/user-attachments/assets/a6989b03-472d-4c1e-856c-c9a5be0f1206)
4. all the bus stops _map - the existing stops on the map as an HTML;
![image](https://github.com/user-attachments/assets/3bf9501c-6c26-4b73-9002-f35296e5334f)
5. stops - same as 4. but as a geojson;
![image](https://github.com/user-attachments/assets/82ea1a8e-5449-419b-b1c6-4a87e54ec438)
6. borgarlina lines - same as 3. but in HTML;
![image](https://github.com/user-attachments/assets/7bc3e21e-aa94-4fb2-9f40-280c5b993cda)
7. population by colour - a map of each postal code with coloured rating by population density as an HTML.
![image](https://github.com/user-attachments/assets/88b86c00-0f5f-42a5-99b2-352449dfcd48)

I might need to create a system or related databases, connected by the postal keys and names of bus stops. But for now I will try to proceed without doing it

