# Pokémon

## Create
- `/api/pokemons/post` - Posts a newly caught Pokémon.
- `/api/pokemons/:pokemonId/move` - Posts a new move to the Pokémon.

## Read
- `/api/pokemons/dex/get` - Gets all Pokémon. (Dex view)
- `/api/pokemons/dex/:pokemonId/get` - Gets a single Pokémon's details. (Dex view)
- `/api/pokemons/:trainerId/get` - Gets all of a trainer's Pokémon.
- `/api/pokemons/:pokemonId/get` - Views a single Pokémon's summary.

## Update
- `/api/pokemons/:pokemonId/exp` - Updates a Pokémon's experience points.
- `/api/pokemons/:pokemonId/level` - Updates a Pokémon's level.
- `/api/pokemons/:pokemonId/newmove` - Updates a move slot on a Pokémon.
- `/api/pokemons/:pokemonId/evolve` - Evolves a Pokémon.

## Delete
- `/api/pokemons/:pokemonId/release` - "Releases" a Pokémon, effectively deleting it.

# Activities

## Create
- `/api/activities/post` - Creates an activity (Data pulled from actions Trainer takes in app)

## Read
- `/api/activities/log` - Gets a log of all of a Trainer's activities

## Update
- `/api/activities/:activityId/update` - Updates the "favorited" flag on the activity and removes the expiration date.

## Delete
- `/api/activities/:activityId/delete` - Deletes the activity when the expiry date is reached.

# Inventory

## Read
- `/api/items/get` - Gets all items in a trainer's inventory.

## Delete
- `/api/items/:itemId/use` - "Uses" an item, effectively deleting it. (TM items)

