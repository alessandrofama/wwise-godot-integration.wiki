# Methods

| Return value | Signature |
|-|-|
| void | [init](#init)() |
| void | [render_audio](#render-audio)() |
| void | [shutdown](#shutdown)() |
| bool | [set_base_path](#set-base-path)(base_path: String) |
| void | [set_current_language](#set-current-language)(language: String) |
| bool | [load_bank](#load-bank)(bank_name: String) |
| bool | [load_bank_id](#load-bank-id)(bank_id: int) |
| bool | [load_bank_async](#load-bank-async)(bank_name: String, cookie: CookieWrapper) |
| bool | [load_bank_async_id](#load-bank-async-id)(bank_id: int, cookie: CookieWrapper) |
| bool | [unload_bank](#unload-bank)(bank_name: String) |
| bool | [unload_bank_id](#unload-bank-id)(bank_id: int) |
| bool | [unload_bank_async](#unload-bank-async)(bank_name: String, cookie: CookieWrapper) |
| bool | [unload_bank_async_id](#unload-bank-async-id)(bank_id: int, cookie: CookieWrapper) |
| bool | [register_listener](#register-listener)(game_object: Object) |
| bool | [register_game_obj](#register-game-obj)(game_object: Object, game_object_name: String) |
| bool | [unregister_game_obj](#unregister-game-obj)(game_object: Object) |
| bool | [set_listeners](#set-listeners)(emitter: Object, listener: Object) |
| void | [set_random_seed](#set-random-seed)(seed: int) |
| bool | [set_3d_position](#set-3d-position)(game_object: Object, transform_3d: Transform3D) |
| bool | [set_2d_position](#set-2d-position)(game_object: Object, transform_2d: Transform2D, z_depth: float) |
| bool | [set_multiple_positions_3d](#set-multiple-positions-3d)(game_object: Object, positions: Array[Transform3D], num_positions: int, multi_position_type: MultiPositionType) |
| bool | [set_multiple_positions_2d](#set-multiple-positions-2d)(game_object: Object, positions: Array[Transform2D], z_depths: Array[float], num_positions: int, multi_position_type: MultiPositionType) |
| bool | [set_game_object_radius](#set-game-object-radius)(game_object: Object, outer_radius: float, inner_radius: float) |
| unsigned int | [post_event](#post-event)(event_name: String, game_object: Object) |
| unsigned int | [post_event_callback](#post-event-callback)(event_name: String, flags: AkCallbackType, game_object: Object, cookie: CookieWrapper) |
| unsigned int | [post_event_id](#post-event-id)(event_id: int, game_object: Object) |
| unsigned int | [post_event_id_callback](#post-event-id-callback)(event_id: int, flags: AkCallbackType, game_object: Object, cookie: CookieWrapper) |
| bool | [stop_event](#stop-event)(playing_id: int, fade_time: int, interpolation: AkCurveInterpolation) |
| bool | [set_switch](#set-switch)(switch_group: String, switch_value: String, game_object: Object) |
| bool | [set_switch_id](#set-switch-id)(switch_group_id: int, switch_value_id: int, game_object: Object) |
| bool | [set_state](#set-state)(state_group: String, state_value: String) |
| bool | [set_state_id](#set-state-id)(state_group_id: int, state_value_id: int) |
| float | [get_rtpc_value](#get-rtpc-value)(rtpc_name: String, game_object: Object) |
| float | [get_rtpc_value_id](#get-rtpc-value-id)(rtpc_id: int, game_object: Object) |
| bool | [set_rtpc_value](#set-rtpc-value)(rtpc_name: String, rtpc_value: float, game_object: Object) |
| bool | [set_rtpc_value_id](#set-rtpc-value-id)(rtpc_id: int, rtpc_value: float, game_object: Object) |
| bool | [post_trigger](#post-trigger)(trigger_name: String, game_object: Object) |
| bool | [post_trigger_id](#post-trigger-id)(trigger_id: int, game_object: Object) |
| unsigned int | [post_external_source](#post-external-source)(event_name: String, game_object: Object, source_object_name: String, filename: String, id_codec: AkCodecID) |
| unsigned int | [post_external_source_id](#post-external-source-id)(event_id: int, game_object: Object, source_object_id: int, filename: String, id_codec: AkCodecID) |
| int | [get_source_play_position](#get-source-play-position)(playing_id: int, extrapolate: bool) |
| Dictionary | [get_playing_segment_info](#get-playing-segment-info)(playing_id: int, extrapolate: bool) |
| bool | [set_game_object_output_bus_volume](#set-game-object-output-bus-volume)(game_object: Object, listener: Object, control_value: float) |
| bool | [set_game_object_aux_send_values](#set-game-object-aux-send-values)(game_object: Object, ak_aux_send_values: Array, num_send_values: int) |
| bool | [set_object_obstruction_and_occlusion](#set-object-obstruction-and-occlusion)(game_object: Object, listener: Object, calculated_obs: float, calculated_occ: float) |
| bool | [set_geometry](#set-geometry)(vertices: Array, triangles: Array, acoustic_texture: Resource, occlusion_value: float, game_object: Object, enable_diffraction: bool, enable_diffraction_on_boundary_edges: bool, associated_room: Object) |
| bool | [remove_geometry](#remove-geometry)(game_object: Object) |
| bool | [register_spatial_listener](#register-spatial-listener)(game_object: Object) |
| bool | [set_room](#set-room)(game_object: Object, ak_aux_bus_id: int, room_name: String) |
| bool | [remove_room](#remove-room)(game_object: Object) |
| bool | [set_portal](#set-portal)(game_object: Object, transform: Transform3D, extent: Vector3, front_room: Object, back_room: Object, enabled: bool, portal_name: String) |
| bool | [remove_portal](#remove-portal)(game_object: Object) |
| bool | [set_game_object_in_room](#set-game-object-in-room)(game_object: Object, room: Object) |
| bool | [remove_game_object_from_room](#remove-game-object-from-room)(game_object: Object) |
| bool | [set_early_reflections_aux_send](#set-early-reflections-aux-send)(game_object: Object, aux_bus_id: int) |
| bool | [set_early_reflections_volume](#set-early-reflections-volume)(game_object: Object, volume: float) |
| bool | [add_output](#add-output)(share_set: String, output_id: int) |
| bool | [remove_output](#remove-output)(output_id: int) |
| bool | [suspend](#suspend)(render_anyway: bool) |
| bool | [wakeup_from_suspend](#wakeup-from-suspend)() |

## Method descriptions

* **init()** -> void<a name="init"></a>

---

* **render_audio()** -> void<a name="render-audio"></a>

---

* **shutdown()** -> void<a name="shutdown"></a>

---

* **set_base_path**(base_path: String) -> bool<a name="set-base-path"></a>

---

* **set_current_language**(language: String) -> void<a name="set-current-language"></a>

---

* **load_bank**(bank_name: String) -> bool<a name="load-bank"></a>
Loads a bank with the given `bank_name`. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a496b9917fe035f301bcff0accd61f80f.html).

Returns `true` if bank loading succeeded.

---

* **load_bank_id**(bank_id: int) -> bool<a name="load-bank-id"></a>

Loads a bank with the given `bank_id`. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a496b9917fe035f301bcff0accd61f80f.html).

Note: You need to uncheck the `Use SoundBank names` option in the SoundBank Settings of the authoring application for this to work. Use [load_bank](#load-bank) as the alternative method.

Returns `true` if bank loading succeeded.

---

* **load_bank_async**(bank_name: String, cookie: CookieWrapper) -> bool<a name="load-bank-async"></a>

---

* **load_bank_async_id**(bank_id: int, cookie: CookieWrapper) -> bool<a name="load-bank-async-id"></a>

---

* **unload_bank**(bank_name: String) -> bool<a name="unload-bank"></a>

Unloads a bank with the given `bank_name`. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a14f24a29c85709544f68d13cbfe8ab69.html).

Returns `true` if bank unloading succeeded.

---

* **unload_bank_id**(bank_id: int) -> bool<a name="unload-bank-id"></a>

Unloads a bank with the given `bank_id`. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a4845e3290daebae86782ef10120f3709.html).

Note: You need to uncheck the `Use SoundBank names` option in the SoundBank Settings of the authoring application for this to work. Use [unload_bank](#unload-bank) as the alternative method.

Returns `true` if bank unloading succeeded.

---

* **unload_bank_async**(bank_name: String, cookie: CookieWrapper) -> bool<a name="unload-bank-async"></a>

---

* **unload_bank_async_id**(bank_id: int, cookie: CookieWrapper) -> bool<a name="unload-bank-async-id"></a>

---

* **register_listener**(game_object: Object) -> bool<a name="register-listener"></a>

Registers a listener with the given `game_object`. 

Returns `true` if registering succeeded.

---

* **register_game_obj**(game_object: Object, game_object_name: String) -> bool<a name="register-game-obj"></a>

Registers a game object with the given `game_object` and `game_object_name`. Calls [AK::SoundEngine::RegisterGameObj](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a895ed0f83a0dea8fc284491c0ee0152c.html#a895ed0f83a0dea8fc284491c0ee0152c).

Returns `true` if registering succeeded.

---

* **unregister_game_obj**(game_object: Object) -> bool<a name="unregister-game-obj"></a>

Unregisters a game object with the given `game_object`. Calls [AK::SoundEngine::UnregisterGameObj](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_af53445c959103c84ea50c17d665f254a.html).

---

* **set_listeners**(emitter: Object, listener: Object) -> bool<a name="set-listeners"></a>

Associates the game object `emitter` with a `listener` object. 

Returns `true` if succeeded.

---

* **set_random_seed**(seed: int) -> void<a name="set-random-seed"></a>

Sets the random seed value. Can be used to synchronize randomness across instances of the Sound Engine. Calls [AK::SoundEngine::SetRandomSeed](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a78af1f6a2130a905d671ed372d7bd20e.html).

This seeds the number generator used for all container randomizations and the plug-in RNG; since it acts globally, this should be called right before any PostEvent call where randomness synchronization is required, and cannot guarantee similar results for continuous containers.


---

* **set_3d_position**(game_object: Object, transform_3d: Transform3D) -> bool<a name="set-3d-position"></a>

Sets the 3D position of the given `game_object` with the given `transform_3d`. Calls [AK::SoundEngine::SetPosition](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a789e25bda32d1e11849afb6584942455.html#a789e25bda32d1e11849afb6584942455).

Returns `true` if setting the position succeeded.

---

* **set_2d_position**(game_object: Object, transform_2d: Transform2D, z_depth: float) -> bool<a name="set-2d-position"></a>

Sets the 3D position of the given `game_object` with the given `transform_2d` and `z_depth`. Calls [AK::SoundEngine::SetPosition](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a789e25bda32d1e11849afb6584942455.html#a789e25bda32d1e11849afb6584942455).

Use the `z_depth` parameter to position the game object on the z-axis.

Returns `true` if positioning succeeded.

---

* **set_multiple_positions_3d**(game_object: Object, positions: Array[Transform3D], num_positions: int, multi_position_type: MultiPositionType) -> bool<a name="set-multiple-positions-3d"></a>

Sets the 3D position of the given `game_object` with the given `positions` array. Specify the number of position with `num_positions` and the position type with `MultiPositionType`. Calls `AK::SoundEngine::SetMultiplePositions`.

---

* **set_multiple_positions_2d**(game_object: Object, positions: Array[Transform2D], z_depths: Array, num_positions: int, multi_position_type: MultiPositionType) -> bool<a name="set-multiple-positions-2d"></a>

Sets the 2D position of the given `game_object` with the given `positions` array. Specify the number of position with `num_positions` and the position type with `MultiPositionType`. Calls `AK::SoundEngine::SetMultiplePositions`.

---

* **set_game_object_radius**(game_object: Object, outer_radius: float, inner_radius: float) -> bool<a name="set-game-object-radius"></a>

---

* **post_event**(event_name: String, game_object: Object) -> unsigned int<a name="post-event"></a>

---

* **post_event_callback**(event_name: String, flags: AkCallbackType, game_object: Object, cookie: CookieWrapper) -> unsigned int<a name="post-event-callback"></a>

---

* **post_event_id**(event_id: int, game_object: Object) -> unsigned int<a name="post-event-id"></a>

---

* **post_event_id_callback**(event_id: int, flags: AkCallbackType, game_object: Object, cookie: CookieWrapper) -> unsigned int<a name="post-event-id-callback"></a>

---

* **stop_event**(playing_id: int, fade_time: int, interpolation:  AkCurveInterpolation) -> bool<a name="stop-event"></a>

---

* **set_switch**(switch_group: String, switch_value: String, game_object: Object) -> bool<a name="set-switch"></a>

---

* **set_switch_id**(switch_group_id: int, switch_value_id: int, game_object: Object) -> bool<a name="set-switch-id"></a>

---

* **set_state**(state_group: String, state_value: String) -> bool<a name="set-state"></a>

---

* **set_state_id**(state_group_id: int, state_value_id: int) -> bool<a name="set-state-id"></a>

---

* **get_rtpc_value**(rtpc_name: String, game_object: Object) -> float<a name="get-rtpc-value"></a>

---

* **get_rtpc_value_id**(rtpc_id: int, game_object: Object) -> float<a name="get-rtpc-value-id"></a>

---

* **set_rtpc_value**(rtpc_name: String, rtpc_value: float, game_object: Object) -> bool<a name="set-rtpc-value"></a>

---

* **set_rtpc_value_id**(rtpc_id: int, rtpc_value: float, game_object: Object) -> bool<a name="set-rtpc-value-id"></a>

---

* **post_trigger**(trigger_name: String, game_object: Object) -> bool<a name="post-trigger"></a>

---

* **post_trigger_id**(trigger_id: int, game_object: Object) -> bool<a name="post-trigger-id"></a>

---

* **post_external_source**(event_name: String, game_object: Object, source_object_name: String, filename: String, id_codec: int) -> unsigned int<a name="post-external-source"></a>

---

* **post_external_source_id**(event_id: int, game_object: Object, source_object_id: int, filename: String, id_codec: int) -> unsigned int<a name="post-external-source-id"></a>

---

* **get_source_play_position**(playing_id: int, extrapolate: bool) -> int<a name="get-source-play-position"></a>

---

* **Dictionary get_playing_segment_info**(playing_id: int, extrapolate: bool) -> Dictionary<a name="get-playing-segment-info"></a>

---

* **set_game_object_output_bus_volume**(game_object: Object, listener: Object, control_value: float) -> bool<a name="set-game-object-output-bus-volume"></a>

---

* **set_game_object_aux_send_values**(game_object: Object, ak_aux_send_values: Array, num_send_values: int) -> bool<a name="set-game-object-aux-send-values"></a>

---

* **set_object_obstruction_and_occlusion**(game_object: Object, listener: Object, calculated_obs: float, calculated_occ: float) -> bool<a name="set-object-obstruction-and-occlusion"></a>

---

* **set_geometry**(vertices: Array, triangles: Array, acoustic_texture: Resource, occlusion_value: float, game_object: Object, enable_diffraction: bool, enable_diffraction_on_boundary_edges: bool, associated_room: Object) -> bool<a name="set-geometry"></a>

---

* **remove_geometry**(game_object: Object) -> bool<a name="remove-geometry"></a>

---

* **register_spatial_listener**(game_object: Object) -> bool<a name="register-spatial-listener"></a>

---

* **set_room**(game_object: Object, ak_aux_bus_id: int, room_name: String) -> bool<a name="set-room"></a>

---

* **remove_room**(game_object: Object) -> bool<a name="remove-room"></a>

---

* **set_portal**(game_object: Object, transform: Transform3D, extent: Vector3, front_room: Object, back_room: Object, enabled: bool) -> bool<a name="set-portal"></a>

---

* **remove_portal**(game_object: Object) -> bool<a name="remove-portal"></a>

---

* **set_game_object_in_room**(game_object: Object, room: Object) -> bool<a name="set-game-object-in-room"></a>

---

* **remove_game_object_from_room**(game_object: Object) -> bool<a name="remove-game-object-from-room"></a>

---

* **set_early_reflections_aux_send**(game_object: Object, aux_bus_id: int) -> bool<a name="set-early-reflections-aux-send"></a>

---

* **set_early_reflections_volume**(game_object: Object, volume: float) -> bool<a name="set-early-reflections-volume"></a>

---

* **add_output**(share_set: String, output_id: int) -> bool<a name="add-output"></a>

---

* **remove_output**(output_id: int) -> bool<a name="remove-output"></a>

---

* **suspend**(render_anyway: bool) -> bool<a name="suspend"></a>

---

* **wakeup_from_suspend**() -> bool<a name="wakeup-from-suspend"></a>