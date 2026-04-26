## Project Summary: Fetching Pokémon API Data in Microsoft Fabric
### In this project, the goal is to extract data from the free Pokémon API [PokeAPI](https://pokeapi.co/) using a Microsoft Fabric Data Pipeline, and then decode and process the results using PySpark within Fabric.

### The selected API endpoint contains 1,350 Pokémon records, but because the API is paginated (20 records per page), a single call does not return the full dataset. This project demonstrates how to use a Fabric Data Pipeline to automatically loop through all pages, fetch every record, land the raw JSON into OneLake, and then use PySpark to flatten and transform the data for analytics.

<img width="1354" height="810" alt="image" src="https://github.com/user-attachments/assets/9778189c-b9b9-4eab-8eec-ecbea1eef228" />
