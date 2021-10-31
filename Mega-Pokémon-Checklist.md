**1. Create Mega Item**
- `constants/items.const`
- `src/items/items.c`
- `src/items/gfx.c`

**2. Extend species constants**
- `constants/species.const`

**3. Create Front/Backsprite and Icon**

Frontsprite holds palette and backsprite holds shiny palette. Center front and backsprites and adjust `include/data/pokemon/{player, opponent}_y.h` as well as potentially `include/data/pokemon/altitude.h`.

Add records to `include/data/pokemon/*`

**4. Update PokeAPI data**
In `pokeapi/updates.json`:
- Change the `species_link` field to the base species
- Set `dex_number` to `0`

**5. Update mega evolution table**
- `src/battle/mega/mega`, the field `mega_evolutions`

**6. Cry**
- `data/pokemon/cry_forward.h`
- `data/pokemon/cry_backward.h`

# Testing
Run the following tests at minimum:
- Send out and mega evolve the base species in battle
- Check the item
- Try to open the pokedex (see if any species link didn't work. If it doesn't open it registered probably more than 386 dex entries, check console output...)