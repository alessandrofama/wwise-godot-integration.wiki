## Methods

| Return value | Signature |
|-|-|
| bool | [load_bank](#load-bank)(String bank_name) |
| bool | [load_bank_id](#load-bank-id)(int bank_id) |
| bool | [unload_bank](#unload-bank)(String bank_id) |
| bool | [unload_bank_id](#unload-bank-id)(int bank_id) |
| bool | [register_listener](#register-listener)(Object game_object) |
| bool | [register_game_obj](#register-game-obj)(Object game_object, String game_object_name) |
| bool | [unregister_game_obj](#unregister-game-obj)(Object game_object) |
| bool | [set_listeners](#set-listeners)(Object game_object, Object listener) |
| bool | [set_3d_position](#set-3d-position)(Object game_object, Transform transform) |
| bool | [set_2d_position](#set-2d-position)(Object game_object, Transform2D transform2D, float z_depth) |
| void | [set_random_seed](#set-random-seed)(int seed) |
| int | [post_event](#post-event)(String event_name, Object game_object) |
| int | [post_event_callback](#post-event-callback)(String event_name, int flags, Object game_object, Object cookie) |
| int | [post_event_id](#post-event-id)(int event_id, Object game_object) |
| int | [post_event_id_callback](#post-event-id-callback)(int event_id, int flags, Object game_object, Object cookie) |
| bool | [stop_event](#stop-event)(int playing_id, int fade_time, int interpolation) |
| bool | [set_switch](#set-switch)(String switch_group, String switch_state, Object game_object) |
| bool | [set_switch_id](#set-switch-id)(int switch_group_id, int switch_state_id, Object game_object) |
| bool | [set_state](#set-state)(String state_group, String state_value) |
| bool | [set_state_id](#set-state-id)(int state_group_id, int state_value_id) |
| float | [get_rtpc](#get-rtpc)(String rtpc_name, Object game_object) |
| float | [get_rtpc_id](#get-rtpc-id)(int rtpc_id, Object game_object) |
| bool | [set_rtpc](#set-rtpc)(String rtpc_name, float rtpc_value, Object game_object) |
| bool | [set_rtpc_id](#set-rtpc-id)(int rtpc_id, float rtpc_value, Object game_object) |
| bool | [post_trigger](#post-trigger)(String trigger_name, Object game_object) |
| bool | [post_trigger_id](#post-trigger-id)(int trigger_id, Object game_object) |
| int | [post_external_source](#post-external-source)(String event_name, Object game_object, String source_object_name, String file_path, int id_codec) |
| int | [post_external_source_id](#post-external_source_id)(int event_id, Object game_object, int source_object_id, String file_path, int id_codec) |
| int | [get_source_play_position](#get-source-play-position)(int playing_id, bool extrapolate) |
| Dictionary | [get_playing_segment_info](#get-playing-segment-info)(int playing_id, bool extrapolate) |
| bool | [set_game_obj_output_bus_volume](#set-game-obj-output-bus-volume)(int game_obj_id, int listener_id, float control_value) |
| bool | [set_game_obj_aux_send_values](#set-game-obj-aux-send-values)(int game_obj_id, Array ak_aux_send_values, int send_values) |
| bool | [set_obj_obstruction_and_occlusion](#set-obj-obstruction-and-occlusion)(int game_obj_id, int listener_id, float calculated_obs, float calculated_occ) |
| bool | [set_geometry](#set-geometry)(Array vertices, Array triangles, Resource acoustic_texture, float occlusion_value, Object game_object, bool enable_diffraction, bool enable_diffraction_on_boundary_edges, Object associated_room) |
| bool | [remove_geometry](#remove-geometry)(Object game_object) |
| bool | [register_spatial_listener](#register-spatial-listener)(Object game_object) |
| bool | [set_room](#set-room)(Object game_object, int ak_aux_bus_id, String room_name) |
| bool | [remove_room](#remove-room)(Object game_object) |
| bool | [set_portal](#set-portal)(Object game_object, Transform transform, Vector3 extent, Object front_room, Object back_room, bool enabled, String portal_name) |
| bool | [remove_portal](#remove-portal)(Object game_object) |
| bool | [set_game_obj_in_room](#set-game-obj-in-room)(Object game_object, Object room) |
| bool | [remove_game_obj_from_room](#remove-game-obj-from-room)(Object game_object) |
| bool | [set_early_reflections_aux_send](#set-early-reflections-aux-send)(Object game_object, int aux_bus_id) |
| bool | [set_early_reflections_volume](#set-early-reflections-volume)(Object game_object, float volume) |
| bool | [add_output](#add-output)(String share_set, int output_id) |
| bool | [remove_output](#remove-output)(int output_id) |
| bool | [suspend](#suspend)(bool render_anyway) |
| bool | [wakeup_from_suspend](#wakeup-from-suspend)() |

## Method descriptions

* bool **load_bank**(String bank_name)<a name="load-bank"></a>

Loads a bank with the given `bank_name`. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a3456fa178ce8ebebe67b21a0348818fb.html).

Note: You need to check the `Use SoundBank names` option in the SoundBank Settings of the authoring application for this to work. Use [load_bank_id](#load-bank-id) as the alternative method.

Returns `true` if bank loading succeeded.

***

* bool **load_bank_id**(int bank_id)<a name="load-bank-id"></a>

Loads a bank with the given `bank_id`. Calls [AK::SoundEngine::LoadBank](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a94aeed6bd9baaf2da1f62aeb2d2c739d.html).

Note: You need to uncheck the `Use SoundBank names` option in the SoundBank Settings of the authoring application for this to work. Use [load_bank](#load-bank) as the alternative method.

Returns `true` if bank loading succeeded.

***

* bool **unload_bank**(String bank_name)<a name="unload-bank"></a>

Unloads a bank with the given `bank_name`. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a90ea19e018f672864b8c912ab119f531.html).

Note: You need to check the `Use SoundBank names` option in the SoundBank Settings of the authoring application for this to work. Use [unload_bank_id](#unload-bank-id) as the alternative method.

Returns `true` if bank unloading succeeded.

***

* bool **unload_bank_id**(int bank_id)<a name="unload-bank-id"></a>

Unloads a bank with the given `bank_id`. Calls [AK::SoundEngine::UnloadBank](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a4845e3290daebae86782ef10120f3709.html).

Note: You need to uncheck the `Use SoundBank names` option in the SoundBank Settings of the authoring application for this to work. Use [unload_bank](#unload-bank) as the alternative method.

Returns `true` if bank unloading succeeded.

***

* bool **register_listener**(Object game_object)<a name="register-listener"></a>

Registers a listener with the given `game_object`. 

Returns `true` if registering succeeded.

***

* bool **register_game_obj**(Object game_object, String game_object_name)<a name="register-game-obj"></a>

Registers a game object with the given `game_object` and `game_object_name`. Calls [AK::SoundEngine::RegisterGameObj](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a8c00a13419faa96dfaa8883e4d5de6ca.html).

Returns `true` if registering succeeded.

***

* bool **unregister_game_obj**(Object game_object)<a name="unregister-game-obj"></a>

Unregisters a game object with the given `game_object`. Calls [AK::SoundEngine::UnregisterGameObj](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a171b5ec486711d7a750ce8af09a69efc.html).

Returns `true` if unregistering succeeded.

***

* bool **set_listeners**(Object emitter, Object listener)<a name="set-listeners"></a>

Associates game object `emitter` with `listener` object. Calls [AK::SoundEngine::SetListeners](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a594672b3c08588e3c3b6965e3299ca4a.html).

Returns `true` if succeded.

***

* bool **set_3d_position**(Object game_object, Transform transform)<a name="set-3d-position"></a>

Sets the 3D position of the given `game_object` with the given `transform`. Calls [AK::SoundEngine::SetPosition](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1d3ce88c88683855f22bcfb10e43d567.html).

Returns `true` if positioning succeeded.

***

* bool **set_2d_position**(Object game_object, Transform2D transform2D, float z_depth)<a name="set-2d-position"></a>

Sets the 3D position of the given `game_object` with the given `transform2D` and `z_depth`. Calls [AK::SoundEngine::SetPosition](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1d3ce88c88683855f22bcfb10e43d567.html).

Use the `z_depth` parameter to position the game object on the z-axis.

Returns `true` if positioning succeded.

***

* void **set_random_seed**(int seed)<a name="set-random-seed"></a>

Sets the random seed value. Can be used to synchronize randomness across instances of the Sound Engine. Calls [AK::SoundEngine::SetRandomSeed](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a78af1f6a2130a905d671ed372d7bd20e.html).

This seeds the number generator used for all container randomizations and the plug-in RNG; since it acts globally, this should be called right before any PostEvent call where randomness synchronization is required, and cannot guarantee similar results for continuous containers.

***

* int **post_event**(String event_name, Object game_object)<a name="post-event"></a>

Posts an Event with the given `event_name` on the given `game_object` to the sound engine. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_af834fd2f3fd0488d23b7cc72b9424b59.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

***

* int **post_event_callback**(String event_name, int flags, Object game_object, Object cookie)<a name="post-event-callback"></a>

Posts an Event (with callbacks) with the given `event_name` on the given `game_object` to the sound engine. Pass the `AKCallbackType` bitmask specified in the `AkUtils` class to `flags`.  The `cookie` Object should be a `FuncRef` instance variable. Set the instance and the function of the FuncRef that should be called by Wwise.

Example:
```
extends Node

export(AkUtils.AkCallbackType) var callback_type = AkUtils.AkCallbackType.AK_MusicSyncBeat
var cookie:FuncRef
var playing_id = 0

func _ready():
	var register_result = Wwise.register_game_obj(self, "Beat Callback Test")
	print("Registering GameObject: ", register_result)

	cookie = FuncRef.new() # needs to be an instance variable
	cookie.set_instance(self) # instance in which the function should be called
	cookie.set_function("beat_callback") # name of the function
	
	playing_id= Wwise.post_event_callback("TestEvent", callback_type, self, cookie)

func beat_callback(data):
	print(data)
	
func _exit_tree():
	Wwise.stop_event(playing_id, 100, AkUtils.AkCurveInterpolation.LINEAR)
	cookie.free()
```

Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_af834fd2f3fd0488d23b7cc72b9424b59.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

***

* int **post_event_id**(int event_id, Object game_object)<a name="post-event-id"></a>

Posts an Event with the given `event_id` on the given `game_object` to the sound engine. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a3456e3cee77348a2e1132424768236e0.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

***

* int **post_event_id_callback**(int event_id, int flags, Object game_object, Object cookie)<a name="post-event-id-callback"></a>

Posts an Event (with callbacks) with the given `event_id` on the given `game_object` to the sound engine. Pass the `AKCallbackType` bitmask specified in the `AkUtils` class to `flags`. The `cookie` Object should be a `FuncRef` instance variable. Set the instance and the function of the FuncRef that should be called by Wwise.

Example:
```
extends Node

export(AkUtils.AkCallbackType) var callback_type = AkUtils.AkCallbackType.AK_MusicSyncBeat
var cookie:FuncRef
var playing_id = 0

func _ready():
	var register_result = Wwise.register_game_obj(self, "Beat Callback Test")
	print("Registering GameObject: ", register_result)

	cookie = FuncRef.new() # needs to be an instance variable
	cookie.set_instance(self) # instance in which the function should be called
	cookie.set_function("beat_callback") # name of the function
	
	playing_id= Wwise.post_event_id_callback(AK.EVENTS.MUSIC, callback_type, self, cookie)

func beat_callback(data):
	print(data)
	
func _exit_tree():
	Wwise.stop_event(playing_id, 100, AkUtils.AkCurveInterpolation.LINEAR)
	cookie.free()
```

Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a3456e3cee77348a2e1132424768236e0.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

***

* bool **stop_event**(int playing_id, int fade_time, int interpolation)<a name="stop-event"></a>

Stops an Event with the given `playing_id`. `fade_time` describes the fade time duration in milliseconds. Pass the `AkCurveInterpolation` value from the `AkUtils` class to `interpolation`. Calls [AK::SoundEngine::ExecuteActionOnPlayingID](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_afda464b7c9bd07e7821ac1c78bd2a2ea.html#afda464b7c9bd07e7821ac1c78bd2a2ea).

Always returns `true`.

***

* bool **set_switch**(String switch_group, String switch_state, Object game_object)<a name="set-switch"></a>

Sets the given `switch_state` of the `switch_group` on the given `game_object`. Calls [AK::SoundEngine::SetSwitch](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a9c9d57ba7b3af2b896e26297a7657264.html).

Returns `true` if setting the switch succeeded.

***

* bool **set_switch_id**(int switch_group_id, int switch_state_id, Object game_object)<a name="set-switch-id"></a>

Sets the given `switch_state_id` of the `switch_group_id` on the given `game_object`. Calls [AK::SoundEngine::SetSwitch](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a9c9d57ba7b3af2b896e26297a7657264.html).

Returns `true` if setting the switch succeeded.

***

* bool **set_state**(String state_group, String state_value)<a name="set-state"></a>

Sets the given `state_value` of the `state_group`. Calls [AK::SoundEngine::SetState](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a68dc9be195962c671b82fbb354b68cc5.html).

Returns `true` if setting the state succeeded.

***

* bool **set_state_id**(int state_group_id, int state_value_id)<a name="set-state-id"></a>

Sets the given `state_value_id` of the `state_group_id`. Calls [AK::SoundEngine::SetState](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a68dc9be195962c671b82fbb354b68cc5.html).

Returns `true` if setting the state succeeded.

***

* float **get_rtpc**(String rtpc_name, Object game_object)<a name="get-rtpc"></a>

Gets the RTPC value of the given `rtpc_name` of the `game_object`. Pass `null` to `game_object` to get a global RTPC value. Calls [AK::SoundEngine::Query::GetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_1_1_query_a1149dfe866412f53644e3236639ba951.html).

Returns the RTPC value if succeeded, 1.0f (INVALID_RTPC_VALUE) if failed.


***

* float **get_rtpc_id**(int rtpc_id, Object game_object)<a name="get-rtpc-id"></a>

Gets the RTPC value of the given `rtpc_id` of the `game_object`. Pass `null` to `game_object` to get a global RTPC value. Calls [AK::SoundEngine::Query::GetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_1_1_query_a1149dfe866412f53644e3236639ba951.html).

Returns the RTPC value if succeeded, 1.0f (INVALID_RTPC_VALUE) if failed.

***

* bool **set_rtpc**(String rtpc_name, float rtpc_value, Object game_object)<a name="set-rtpc"></a> 

Sets the RTPC `rtpc_name` with the given `rtpc_value` on the `game_object`. Pass `null` to `game_object` to set a global RTPC value. Calls [AK::SoundEngine::SetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_ab0e4ddefe5ea550b2f356edaa5a49a26.html).

Returns `true` if setting the RTPC succeeded.

***

* bool **set_rtpc_id**(int rtpc_id, float rtpc_value, Object game_object)<a name="set-rtpc-id"></a> 

Sets the RTPC `rtpc_id` with the given `rtpc_value` on the `game_object`. Pass `null` to `game_object` to set a global RTPC value. Calls [AK::SoundEngine::SetRTPCValue](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_ab0e4ddefe5ea550b2f356edaa5a49a26.html).

Returns `true` if setting the RTPC succeeded.

***

* bool **post_trigger**(String trigger_name, Object game_object)<a name="post-trigger"></a> 

Posts a trigger with the given `trigger_name` on the `game_object`. Calls [AK::SoundEngine::PostTrigger](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1cd4b83f1a684a70e009cc9d81bbe57a.html).

Returns `true` if posting the trigger succeeded.

***

* bool **post_trigger_id**(int trigger_id, Object game_object)<a name="post-trigger-id"></a>  

Posts a trigger with the given `trigger_id` on the `game_object`. Calls [AK::SoundEngine::PostTrigger](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1cd4b83f1a684a70e009cc9d81bbe57a.html).

Returns `true` if posting the trigger succeeded.

***

* int **post_external_source**(String event_name, Object game_object, String source_object_name, String file_path, int id_codec)<a name="post-external-source"></a>

Posts an Event with the given `event_name` with an External Source on the `game_object`. `source_object_name` is the Wwise External Source SFX name added through the Contents Editor in the authoring application. `file_path` refers to the relative file path of the external source specified in the Output Path of the External Sources settings in the authoring application. Pass the AkCodecID value defined in `AkUtils` class to `id_codec`. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

***

* int **post_external_source_id**(int event_id, Object game_object, int source_object_id, String file_path, int id_codec)<a name="post-external-source-id"></a>

Posts an Event with the given `event_id` with an External Source on the `game_object`. `source_object_id` is the Wwise External Source SFX ID added through the Contents Editor in the authoring application. `file_path` refers to the relative file path of the external source specified in the Output Path of the External Sources settings in the authoring application. Pass the AkCodecID value defined in `AkUtils` class to `id_codec`. Calls [AK::SoundEngine::PostEvent](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a41e9ef8d42951871fe4a8ae58a29a68e.html).

Returns the playing ID of the Event launched, or 0 if posting the Event failed.

***

* int **get_source_play_position**(int playing_id, bool extrapolate)<a name="get-source-play-position"></a>

Gets the current position of the source associated with the given `playing_id`, obtained from [post_event_callback](#post-event-callback)() or [post_event_id_callback](post-event-id-callback)(). You need to pass the `AK_EnableGetSourcePlayPosition` AkCallbackType flag defined in the `AkUtils` class to use this method. Calls [AK::SoundEngine::GetSourcePlayPosition](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_ae0b469d9fb8a099b40f52f004882d283.html).

Returns the current position of the source if succeeded, 0 if failed.

***

* Dictionary **get_playing_segment_info**(int playing_id, bool extrapolate)<a name="get-playing-segment-info"></a>

Queries information on the active segment of a music object that is playing, associated with the given `playing_id`, obtained from [post_event_callback](#post-event-callback)() or [post_event_id_callback](post-event-id-callback)(). You need to pass the `AK_EnableGetMusicPlayPosition` AkCallbackType flag defined in the `AkUtils` class to use this method. Calls [AK::MusicEngine::GetPlayingSegmentInfo](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_music_engine_ad10a9fa99ddf21c91718c52da48e460c.html).

Returns a Dictionary with the segment info.

***

* bool **set_game_obj_output_bus_volume**(int game_obj_id, int listener_id, float control_value)<a name="set-game-obj-output-bus-volume"></a>

Sets the Output Bus Volume of the given `game_object_id`. Calls [AK::SoundEngine::SetGameObjectOutputBusVolume](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_adf1401ce64872af26cdff05b36e98161.html).

Returns `true` if setting the Output Bus Volume succeeded.

***

* bool **set_game_obj_aux_send_values**(int game_obj_id, Array ak_aux_send_values, int send_values)<a name="set-game-obj-aux-send-values"></a>

Sets the Auxiliary Busses to route the specified game object with `game_obj_id`. Pass an Array of Dictionaries to `ak_aux_send_values` representing environments. The Dictionaries should contain the keys `aux_bus_id` (the Aux Bus ID) and `control_value` (float representing the attenuation or amplification factor applied to the volume of the sound going through the auxiliary bus). Pass the number of environments to `send_values`, 0 to clear the game object's auxiliary send. Calls [AK::SoundEngine::SetGameObjectAuxSendValues](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_af960fca0239e219b9d08c2659fe9e5d4.html).

Returns `true` if succeeded.

***

* bool **set_obj_obstruction_and_occlusion**(int game_obj_id, int listener_id, float calculated_obs, float calculated_occ)<a name="set-obj-obstruction-and-occlusion"></a>

Sets a game object's specified with `game_obj_id` obstruction and occlusion levels. It's up to you to calculate the `calculated_obs` and `calculated_occ` values. Calls [AK::SoundEngine::SetObjectObstructionAndOcclusion](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a1b3e18a25b405e55ba82de9b70cd11ba.html).

Returns `true` if succeeded.

***

* bool set_geometry(Array vertices, Array triangles, Resource acoustic_texture, float occlusion_value, Object game_object, bool enable_diffraction, bool enable_diffraction_on_boundary_edges, Object associated_room)<a name="set-geometry"></a>

Adds a set of geometry from the SpatialAudio module for geometric reflection and diffaction processing on the given 'game_object'. `vertices` should be an Array containing Vertices (Vector3), pass an Array of triangles (int) to `triangles`. `enable_diffraction` enables or disables geometric diffraction for this geometry, `enable_diffraction_on_boundary_edges` enables or disables geometric diffraction on boundary edges for this geometry. Pass the `associated_room` object if the geometry is inside a room, `null` if the geometry has a global scope. Doing so reduces the search space for ray casting performed by reflection and diffraction calculations. `acoustic_texture` is a `AkAcousticTexture` resource. Pass `null` here if you don't use acoustic textures. Calls [AK::SpatialAudio::SetGeometry](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a0cada36fab682ebb3005a79dd05a5640.html).

TODO: AcousticTexture

***

* bool **remove_geometry**(Object game_object)<a name="remove-geometry"></a>

Removes a set of geometry to the SpatialAudio API. Pass the `game_object` that was used to register the geometry. Calls [AK::SpatialAudio::RemoveGeometry](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_ae450803c582e5e6e2f8906cfdd384a25.html).

Returns `true` if removing the geometry set succeeded.


***

* bool **register_spatial_listener**(Object game_object)<a name="register-spatial-listener"></a>

Registers a spatial audio listener with the given `game_object`. 

Note: There can be only one Spatial Audio listener registered at any given time

Calls [AK::SpatialAudio::RegisterListener](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_ae7fb9da6f767410842d1a47097fc8913.html).

Returns `true` if registering the spatial audio listener succeeded.

***

* bool **set_room**(Object game_object, int ak_aux_bus_id, String room_name)<a name="set-room"></a>

Adds a room with the given `game_object`. Pass the reverb aux bus that is associated with the room to `ak_aux_bus_id`. Calls [AK::SpatialAudio::SetRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_ab991cec1e8c9f4d2721fea2d37b285c8.html).

Returns `true` if setting the room succeeded.

***

* bool **remove_room**(Object game_object)<a name="remove-room"></a>

Removes a room with the given `game_object`. Calls [AK::SpatialAudio::RemoveRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a130a8d8fba48b2207aab063ce9ac729c.html).

Returns `true` if removing the room succeeded.

***

* bool **set_portal**(Object game_object, Transform transform, Vector3 extent, Object front_room, Object back_room, bool enabled, String portal_name)<a name="set-portal"></a>

Adds an acoustic portal with the given `game_object` at the `transform` position. `extent` defines the dimensions of the portal relative to its center. Pass room objects created with `set_room` to `front_room` and `back_room`. `enabled` defines wheter the portal is active or enabled.    Calls [AK::SpatialAudio::SetPortal](https://www.audiokinetic.com/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a9025eb3b267743ff5a98884bb5fbbc75.html)

Returns `true` if setting the portal succeeded.

***

* bool **remove_portal**(Object game_object)<a name="remove-portal"></a>

Removes a portal created previously with `set_portal`. Calls [AK::SpatialAudio::RemovePortal](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a6185cae414e959f5d7e270c4afe0f68f.html).

Returns `true` if removing the portal succeeded.

***
 
* bool **set_game_obj_in_room**(Object game_object, Object room)<a name="set-game-obj-in-room"></a>

Sets the room that the game object is currently located in. Pass a previously registered game object to `game_object` and the room to `room`. Calls [AK::SpatialAudio::SetGameObjectInRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a3f080206f12c04b3464838cb18c43f4e.html).

Returns `true` if setting the game object in a room succeeded.

***
 
* bool **remove_game_obj_from_room**(Object game_object)<a name="remove-game-obj-from-room"></a>  

Removes the given `game_object` from any room. Calls [AK::SpatialAudio::SetGameObjectInRoom](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a3f080206f12c04b3464838cb18c43f4e.html). 

Returns `true` if removing the game object from a room succeeded.

***

* bool **set_early_reflections_aux_send**(Object game_object, int aux_bus_id)<a name="set-early-reflections-aux-send"></a> 

Set the given early reflections auxiliary bus `aux_bus_id` for the particular game object `game_object`. Calls [AK::SpatialAudio::SetEarlyReflectionsAuxSend](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_af9357c33f3ea4f9551b0e169ded73c15.html).

Returns `true` if setting the early reflections auxiliary bus succeeded.

***

* bool **set_early_reflections_volume**(Object game_object, float volume)<a name="set-early-reflections-volume"></a> 

Set the given early reflections send volume `volume` for the particular `game_object`. Calls [AK::SpatialAudio::SetEarlyReflectionsVolume](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_spatial_audio_a691784b217ba9ccd30e6513dedb924e6.html).

Returns `true` if setting the early reflections send volume succeeded.

***

* bool **add_output**(String share_set, int output_id)<a name="add-output"></a>

Adds an output to with the given `share_set` name and `output_id` to the sound engine. Calls [AK::SoundEngine::AddOutput](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a15ab79f954a307902f529d8ccde8ad48.html).

Returns `true` if adding the output succeeded.

***
 
* bool **remove_output**(int output_id)<a name="remove-output"></a>

Removes an output with the given `output_id`. Calls [AK::SoundEngine::RemoveOutput](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a0932ed2a3669258ecc3bbe6448314020.html).

Returns `true` if removing the output succeeded.

***

* bool **suspend**(bool render_anyway)<a name="suspend"></a> 

Suspends the sound engine. Set `render_anyway` to `true` if your game still runs in backround. Calls [AK::SoundEngine::Suspend](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_afc66d31bf5c6425d841ca3510e2d0539.html).

Returns `true` if suspending the sound engine succeeded.

***

* bool **wakeup_from_suspend**()<a name="wakeup-from-suspend"></a>

Wakes up the sound engine and starts processing audio again. Calls [AK::SoundEngine::WakeupFromSuspend](https://www.audiokinetic.com/en/library/edge/?source=SDK&id=namespace_a_k_1_1_sound_engine_a9244da1d4d0deedcabdaaae863fcff47.html).

Returns `true` if waking up the sound engine succeeded.