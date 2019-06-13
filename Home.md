https://github.com/Refactorio/RedMew/issues/283 - Increase biter aggression

Grab a chunk every x ticks (use scheduler)
Process the chunk for 'darkness'
Store results

Randomly(?)
Pick one of the darkest chunks
Find a spot to spawn a base
Put a decoration there, to show that it will happen
Slowly start creating spawners
Keep increasing until found by a player (player enters chunk?)

https://lua-api.factorio.com/latest/LuaSurface.html#LuaSurface.get_random_chunk

https://lua-api.factorio.com/latest/LuaSurface.html#LuaSurface.find_non_colliding_position

https://lua-api.factorio.com/latest/LuaSurface.html#LuaSurface.get_closest

https://lua-api.factorio.com/latest/LuaEntityPrototype.html#LuaEntityPrototype.darkness_for_all_lamps_on
https://lua-api.factorio.com/latest/LuaEntityPrototype.html#LuaEntityPrototype.min_darkness_to_spawn

https://lua-api.factorio.com/latest/LuaRendering.html#LuaRendering.draw_light

https://lua-api.factorio.com/latest/LuaRendering.html#LuaRendering.get_players

https://lua-api.factorio.com/latest/LuaPlayer.html#LuaPlayer.add_custom_alert
https://lua-api.factorio.com/latest/LuaControl.html#LuaControl.position
