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
| void | [stop_event](#stop-event)(playing_id: int, fade_time: int, interpolation: AkCurveInterpolation) |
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
| bool | [set_room](#set-room)(game_object: Object, ak_aux_bus_id: int, reverb_level: float, transmission_loss: float, front_vector: Vector3, up_vector: Vector3, keep_registered: bool, associated_geometry_instance: Object) |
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

Initializes the Wwise Soundengine. This is called automatically by the Wwise Runtime autoload singleton at each game start.

---

* **render_audio()** -> void<a name="render-audio"></a>

Processes all commands in the sound engine's command queue. This is called automatically by the Wwise Runtime autoload singleton. Calls [AK::SoundEngine::RenderAudio](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_afe54af0f5be38be061e8a3c7d7642bb1.html).

---

* **shutdown()** -> void<a name="shutdown"></a>

Shuts down the Wwise Soundengine. This is called automatically by the Wwise Runtime autoload singleton.

---

* **set_base_path**(base_path: String) -> bool<a name="set-base-path"></a>

Configures the root path for the generated soundbanks. This feature proves beneficial when loading soundbanks from external sources beyond Godot's virtual filesystem.

---

* **set_current_language**(language: String) -> void<a name="set-current-language"></a>

Sets the current language. This is done automatically based on the `startup_language` setting in the Common User Wwise settings (Project Settings).

---

* **load_bank**(bank_name: String) -> bool<a name="load-bank"></a>

Loads a bank with the given `bank_name`. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a496b9917fe035f301bcff0accd61f80f.html).

Returns `true` if bank loading succeeded.

---

* **load_bank_id**(bank_id: int) -> bool<a name="load-bank-id"></a>

Loads a bank with the given `bank_id`. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a496b9917fe035f301bcff0accd61f80f.html).

Returns `true` if bank loading succeeded.

---

* **load_bank_async**(bank_name: String, cookie: CookieWrapper) -> bool<a name="load-bank-async"></a>

Loads a bank with the given `bank_name`. The `cookie` Object should be a `CookieWrapper` instance variable. Set the `cookie` property of the wrapper to a `Callable` of your choice. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a496b9917fe035f301bcff0accd61f80f.html).

Returns `true` if bank loading succeeded.

---

* **load_bank_async_id**(bank_id: int, cookie: CookieWrapper) -> bool<a name="load-bank-async-id"></a>

Loads a bank with the given `bank_id`. The `cookie` Object should be a `CookieWrapper` instance variable. Set the `cookie` property of the wrapper to a `Callable` of your choice. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a496b9917fe035f301bcff0accd61f80f.html).

Returns `true` if bank loading succeeded.

---

* **unload_bank**(bank_name: String) -> bool<a name="unload-bank"></a>

Unloads a bank with the given `bank_name`. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a14f24a29c85709544f68d13cbfe8ab69.html).

Returns `true` if bank unloading succeeded.

---

* **unload_bank_id**(bank_id: int) -> bool<a name="unload-bank-id"></a>

Unloads a bank with the given `bank_id`. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a4845e3290daebae86782ef10120f3709.html).

Returns `true` if bank unloading succeeded.

---

* **unload_bank_async**(bank_name: String, cookie: CookieWrapper) -> bool<a name="unload-bank-async"></a>

Unloads a bank with the given `bank_name`. The `cookie` Object should be a `CookieWrapper` instance variable. Set the `cookie` property of the wrapper to a `Callable` of your choice. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a14f24a29c85709544f68d13cbfe8ab69.html).

Returns `true` if bank unloading succeeded.

---

* **unload_bank_async_id**(bank_id: int, cookie: CookieWrapper) -> bool<a name="unload-bank-async-id"></a>

Unloads a bank with the given `bank_id`. The `cookie` Object should be a `CookieWrapper` instance variable. Set the `cookie` property of the wrapper to a `Callable` of your choice. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a14f24a29c85709544f68d13cbfe8ab69.html).

Returns `true` if bank unloading succeeded.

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

Sets the outer and inner radius for the specified `game_object`. Calls [AK::SpatialAudio::SetGameObjectRadius](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a8c2e8f50769b6ae29dcbcb636e9c33f2.html).

---

* **post_event**(event_name: String, game_object: Object) -> unsigned int<a name="post-event"></a>

Posts an Event with the given `event_name` on the given `game_object` to the sound engine. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

---

* **post_event_callback**(event_name: String, flags: AkCallbackType, game_object: Object, cookie: CookieWrapper) -> unsigned int<a name="post-event-callback"></a>

Posts an Event (with callbacks) with the given `event_name` on the given `game_object` to the sound engine. Pass the `AkCallbackType` bitmask specified in the `AkUtils` class to `flags`. The `cookie` Object should be a `CookieWrapper` instance variable. Set the `cookie` property of the wrapper to a `Callable` of your choice.

Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

---

* **post_event_id**(event_id: int, game_object: Object) -> unsigned int<a name="post-event-id"></a>

Posts an Event with the given `event_id` on the given `game_object` to the sound engine. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

---

* **post_event_id_callback**(event_id: int, flags: AkCallbackType, game_object: Object, cookie: CookieWrapper) -> unsigned int<a name="post-event-id-callback"></a>

Posts an Event (with callbacks) with the given `event_id` on the given `game_object` to the sound engine. Pass the `AkCallbackType` bitmask specified in the `AkUtils` class to `flags`. The `cookie` Object should be a `CookieWrapper` instance variable. Set the `cookie` property of the wrapper to a `Callable` of your choice.

Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

---

* **stop_event**(playing_id: int, fade_time: int, interpolation: AkCurveInterpolation) -> void<a name="stop-event"></a>

Stops an Event with the given `playing_id`. `fade_time` describes the fade time duration in milliseconds. Pass the `AkCurveInterpolation` value from the `AkUtils` class to `interpolation`. Calls [AK::SoundEngine::ExecuteActionOnPlayingID](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_aafa66841a791ef5e024fe4e99caf3e91.html).

---

* **set_switch**(switch_group: String, switch_value: String, game_object: Object) -> bool<a name="set-switch"></a>

Sets the given `switch_value` of the `switch_group` on the given `game_object`. Calls [AK::SoundEngine::SetSwitch](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a9c9d57ba7b3af2b896e26297a7657264.html).

Returns `true` if setting the switch succeeded.

---

* **set_switch_id**(switch_group_id: int, switch_value_id: int, game_object: Object) -> bool<a name="set-switch-id"></a>

Sets the given `switch_value_id` of the `switch_group_id` on the given `game_object`. Calls [AK::SoundEngine::SetSwitch](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a9c9d57ba7b3af2b896e26297a7657264.html).

Returns `true` if setting the switch succeeded.

---

* **set_state**(state_group: String, state_value: String) -> bool<a name="set-state"></a>

Sets the given `state_value` of the `state_group`. Calls [AK::SoundEngine::SetState](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a68dc9be195962c671b82fbb354b68cc5.html).

Returns `true` if setting the state succeeded.

---

* **set_state_id**(state_group_id: int, state_value_id: int) -> bool<a name="set-state-id"></a>

Sets the given `state_value_id` of the `state_group_id`. Calls [AK::SoundEngine::SetState](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a68dc9be195962c671b82fbb354b68cc5.html).

Returns `true` if setting the state succeeded.

---

* **get_rtpc_value**(rtpc_name: String, game_object: Object) -> float<a name="get-rtpc-value"></a>

Gets the RTPC value of the given `rtpc_name` of the `game_object`. Pass `null` to `game_object` to get a global RTPC value. Calls [AK::SoundEngine::Query::GetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_1_1_query_a1149dfe866412f53644e3236639ba951.html).

Returns the RTPC value if succeeded, 1.0f (INVALID_RTPC_VALUE) if failed.

---

* **get_rtpc_value_id**(rtpc_id: int, game_object: Object) -> float<a name="get-rtpc-value-id"></a>

Gets the RTPC value of the given `rtpc_id` of the `game_object`. Pass `null` to `game_object` to get a global RTPC value. Calls [AK::SoundEngine::Query::GetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_1_1_query_a1149dfe866412f53644e3236639ba951.html).

Returns the RTPC value if succeeded, 1.0f (INVALID_RTPC_VALUE) if failed.

---

* **set_rtpc_value**(rtpc_name: String, rtpc_value: float, game_object: Object) -> bool<a name="set-rtpc-value"></a>

Sets the RTPC `rtpc_name` with the given `rtpc_value` on the `game_object`. Pass `null` to `game_object` to set a global RTPC value. Calls [AK::SoundEngine::SetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_ab0e4ddefe5ea550b2f356edaa5a49a26.html).

Returns `true` if setting the RTPC succeeded.

---

* **set_rtpc_value_id**(rtpc_id: int, rtpc_value: float, game_object: Object) -> bool<a name="set-rtpc-value-id"></a>

Sets the RTPC `rtpc_id` with the given `rtpc_value` on the `game_object`. Pass `null` to `game_object` to set a global RTPC value. Calls [AK::SoundEngine::SetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_ab0e4ddefe5ea550b2f356edaa5a49a26.html).

Returns `true` if setting the RTPC succeeded.

---

* **post_trigger**(trigger_name: String, game_object: Object) -> bool<a name="post-trigger"></a>

Posts a trigger with the given `trigger_name` on the `game_object`. Calls [AK::SoundEngine::PostTrigger](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1cd4b83f1a684a70e009cc9d81bbe57a.html).

Returns `true` if posting the trigger succeeded.

---

* **post_trigger_id**(trigger_id: int, game_object: Object) -> bool<a name="post-trigger-id"></a>

Posts a trigger with the given `trigger_id` on the `game_object`. Calls [AK::SoundEngine::PostTrigger](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1cd4b83f1a684a70e009cc9d81bbe57a.html).

Returns `true` if posting the trigger succeeded.

---

* **post_external_source**(event_name: String, game_object: Object, source_object_name: String, filename: String, id_codec: AkCodecID) -> unsigned int<a name="post-external-source"></a>

Posts an Event with the given `event_name` with an External Source on the `game_object`. `source_object_name` is the Wwise External Source SFX name added through the Contents Editor in the authoring application. `file_path` refers to the relative file path of the external source specified in the Output Path of the External Sources settings in the authoring application. Pass the AkCodecID value defined in `AkUtils` class to `id_codec`. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

---

* **post_external_source_id**(event_id: int, game_object: Object, source_object_id: int, filename: String, id_codec: AkCodecID) -> unsigned int<a name="post-external-source-id"></a>

Posts an Event with the given `event_id` with an External Source on the `game_object`. `source_object_id` is the Wwise External Source SFX ID added through the Contents Editor in the authoring application. `file_path` refers to the relative file path of the external source specified in the Output Path of the External Sources settings in the authoring application. Pass the AkCodecID value defined in `AkUtils` class to `id_codec`. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

---

* **get_source_play_position**(playing_id: int, extrapolate: bool) -> int<a name="get-source-play-position"></a>

Gets the current position of the source associated with the given `playing_id`, obtained from [post_event_callback](#post-event-callback)() or [post_event_id_callback](post-event-id-callback)(). You need to pass the `AK_EnableGetSourcePlayPosition` AkCallbackType flag defined in the `AkUtils` class to use this method. Calls [AK::SoundEngine::GetSourcePlayPosition](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_ae0b469d9fb8a099b40f52f004882d283.html).

Returns the current position of the source if succeeded, 0 if failed.

---

* **Dictionary get_playing_segment_info**(playing_id: int, extrapolate: bool) -> Dictionary<a name="get-playing-segment-info"></a>

Queries information on the active segment of a music object that is playing, associated with the given `playing_id`, obtained from [post_event_callback](#post-event-callback)() or [post_event_id_callback](post-event-id-callback)(). You need to pass the `AK_EnableGetMusicPlayPosition` AkCallbackType flag defined in the `AkUtils` class to use this method. Calls [AK::MusicEngine::GetPlayingSegmentInfo](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_music_engine_ad10a9fa99ddf21c91718c52da48e460c.html).

Returns a Dictionary with the segment info.

---

* **set_game_object_output_bus_volume**(game_object: Object, listener: Object, control_value: float) -> bool<a name="set-game-object-output-bus-volume"></a>

Sets the Output Bus Volume of the given `game_object`. Calls [AK::SoundEngine::SetGameObjectOutputBusVolume](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_adf1401ce64872af26cdff05b36e98161.html).

Returns `true` if setting the Output Bus Volume succeeded.

---

* **set_game_object_aux_send_values**(game_object: Object, ak_aux_send_values: Array, num_send_values: int) -> bool<a name="set-game-object-aux-send-values"></a>

Sets the Auxiliary Busses to route the specified `game_object`. Pass an Array of Dictionaries to `ak_aux_send_values` representing environments. The Dictionaries should contain the keys `aux_bus_id` (the Aux Bus ID) and `control_value` (float representing the attenuation or amplification factor applied to the volume of the sound going through the auxiliary bus). Pass the number of environments to `num_send_values`, 0 to clear the game object's auxiliary send. Calls [AK::SoundEngine::SetGameObjectAuxSendValues](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_af960fca0239e219b9d08c2659fe9e5d4.html).

Returns `true` if succeeded.

---

* **set_object_obstruction_and_occlusion**(game_object: Object, listener: Object, calculated_obs: float, calculated_occ: float) -> bool<a name="set-object-obstruction-and-occlusion"></a>

Sets the obstruction and occlusion levels of the given `game_object`. It's up to you to calculate the `calculated_obs` and `calculated_occ` values. Calls [AK::SoundEngine::SetObjectObstructionAndOcclusion](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1b3e18a25b405e55ba82de9b70cd11ba.html).

Returns `true` if succeeded.

---

* **set_geometry**(vertices: Array, triangles: Array, acoustic_texture: Resource, occlusion_value: float, game_object: Object, enable_diffraction: bool, enable_diffraction_on_boundary_edges: bool, associated_room: Object) -> bool<a name="set-geometry"></a>

Adds a set of geometry from the SpatialAudio module for geometric reflection and diffaction processing on the given 'game_object'. `vertices` should be an Array containing Vertices (Vector3), pass an Array of triangles (int) to `triangles`. `enable_diffraction` enables or disables geometric diffraction for this geometry, `enable_diffraction_on_boundary_edges` enables or disables geometric diffraction on boundary edges for this geometry. Pass the `associated_room` object if the geometry is inside a room, `null` if the geometry has a global scope. Doing so reduces the search space for ray casting performed by reflection and diffraction calculations. `acoustic_texture` is a `AkAcousticTexture` resource (currently not supported). Pass `null` here if you don't use acoustic textures. Calls [AK::SpatialAudio::SetGeometry](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a0cada36fab682ebb3005a79dd05a5640.html).

TODO: AcousticTexture

---

* **remove_geometry**(game_object: Object) -> bool<a name="remove-geometry"></a>

Removes a set of geometry to the SpatialAudio API. Pass the `game_object` that was used to register the geometry. Calls [AK::SpatialAudio::RemoveGeometry](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_ae450803c582e5e6e2f8906cfdd384a25.html).

Returns `true` if removing the geometry set succeeded.

---

* **register_spatial_listener**(game_object: Object) -> bool<a name="register-spatial-listener"></a>

Registers a spatial audio listener with the given `game_object`. 

Note: There can be only one Spatial Audio listener registered at any given time

Calls [AK::SpatialAudio::RegisterListener](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_ae7fb9da6f767410842d1a47097fc8913.html).

Returns `true` if registering the spatial audio listener succeeded.

---

* **set_room**(game_object: Object, ak_aux_bus_id: int, reverb_level: float, transmission_loss: float, front_vector: Vector3, up_vector: Vector3, keep_registered: bool, associated_geometry_instance: Object) -> bool<a name="set-room"></a>

Adds a room with the given `game_object`. Pass the reverb aux bus that is associated with the room to `ak_aux_bus_id`.

Calls [AK::SpatialAudio::SetRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_ab991cec1e8c9f4d2721fea2d37b285c8.html).

Returns `true` if setting the room succeeded.

---

* **remove_room**(game_object: Object) -> bool<a name="remove-room"></a>

Removes a room with the given `game_object`. Calls [AK::SpatialAudio::RemoveRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a130a8d8fba48b2207aab063ce9ac729c.html).

Returns `true` if removing the room succeeded.

---

* **set_portal**(game_object: Object, transform: Transform3D, extent: Vector3, front_room: Object, back_room: Object, enabled: bool) -> bool<a name="set-portal"></a>

Adds an acoustic portal with the given `game_object` at the `transform` position. `extent` defines the dimensions of the portal relative to its center. Pass room objects created with `set_room` to `front_room` and `back_room`. `enabled` defines wheter the portal is active or enabled. Calls [AK::SpatialAudio::SetPortal](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a9025eb3b267743ff5a98884bb5fbbc75.html)

Returns `true` if setting the portal succeeded.

---

* **remove_portal**(game_object: Object) -> bool<a name="remove-portal"></a>

Removes a portal created previously with `set_portal`. Calls [AK::SpatialAudio::RemovePortal](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a6185cae414e959f5d7e270c4afe0f68f.html).

Returns `true` if removing the portal succeeded.

---

* **set_game_object_in_room**(game_object: Object, room: Object) -> bool<a name="set-game-object-in-room"></a>

Sets the room that the game object is currently located in. Pass a previously registered game object to `game_object` and the room to `room`. Calls [AK::SpatialAudio::SetGameObjectInRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a3f080206f12c04b3464838cb18c43f4e.html).

Returns `true` if setting the game object in a room succeeded.

---

* **remove_game_object_from_room**(game_object: Object) -> bool<a name="remove-game-object-from-room"></a>

Removes the given `game_object` from any room. Calls [AK::SpatialAudio::SetGameObjectInRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a3f080206f12c04b3464838cb18c43f4e.html). 

Returns `true` if removing the game object from a room succeeded.

---

* **set_early_reflections_aux_send**(game_object: Object, aux_bus_id: int) -> bool<a name="set-early-reflections-aux-send"></a>

Set the given early reflections auxiliary bus `aux_bus_id` for the particular game object `game_object`. Calls [AK::SpatialAudio::SetEarlyReflectionsAuxSend](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_af9357c33f3ea4f9551b0e169ded73c15.html).

Returns `true` if setting the early reflections auxiliary bus succeeded.

---

* **set_early_reflections_volume**(game_object: Object, volume: float) -> bool<a name="set-early-reflections-volume"></a>

Set the given early reflections send volume `volume` for the particular `game_object`. Calls [AK::SpatialAudio::SetEarlyReflectionsVolume](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a691784b217ba9ccd30e6513dedb924e6.html).

Returns `true` if setting the early reflections send volume succeeded.

---

* **add_output**(share_set: String, output_id: int) -> bool<a name="add-output"></a>

Adds an output to with the given `share_set` name and `output_id` to the sound engine. Calls [AK::SoundEngine::AddOutput](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a15ab79f954a307902f529d8ccde8ad48.html).

Returns `true` if adding the output succeeded.

---

* **remove_output**(output_id: int) -> bool<a name="remove-output"></a>

Removes an output with the given `output_id`. Calls [AK::SoundEngine::RemoveOutput](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a0932ed2a3669258ecc3bbe6448314020.html).

Returns `true` if removing the output succeeded.

---

* **suspend**(render_anyway: bool) -> bool<a name="suspend"></a>

Suspends the sound engine. Set `render_anyway` to `true` if your game still runs in backround. Calls [AK::SoundEngine::Suspend](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_afc66d31bf5c6425d841ca3510e2d0539.html).

Returns `true` if suspending the sound engine succeeded.

---

* **wakeup_from_suspend**() -> bool<a name="wakeup-from-suspend"></a>

Wakes up the sound engine and starts processing audio again. Calls [AK::SoundEngine::WakeupFromSuspend](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a9244da1d4d0deedcabdaaae863fcff47.html).

Returns `true` if waking up the sound engine succeeded.