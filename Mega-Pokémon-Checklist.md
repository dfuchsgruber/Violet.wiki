**1. Create Mega Item**
- `constants/items.const`
- `src/items/items.c`
- `src/items/gfx.c`

**2. Extend species constants**
- `constants/species.const`

**3. Create Front/Backsprite and Icon**
- `src/pokemon/frontsprite.c`
- `src/pokemon/backsprite.c`
- `src/pokemon/icon.c`

**4. Update PokeAPI data**
In `pokeapi/updates.json`:
- Change the `species_link` field to the base species
- Set `dex_number` to `0`

**5. Update mega evolution table**
- `src/battle/mega/mega`, the field `mega_evolutions`

**6. Cry**
- `src/pokemon/cry_forward.c`
- `src/pokemon/cry_backward.c`

# Testing
Run the following tests at minimum:
- Send out and mega evolve the base species in battle
- Check the item
- Try to open the pokedex (see if any species link didn't work. If it doesn't open it registered probably more than 386 dex entries, check console output...)