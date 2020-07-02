## Methods

| | |
|-|-|
| bool | load_bank(String bank_name) |
| bool | load_bank_id(int bank_id) |
| bool | unload_bank(String bank_id) |
| bool | unload_bank_id(int bank_id) |
| bool | register_listener(Object game_object) |
| bool | register_game_obj(Object game_object, String game_object_name) |
| bool | unregister_game_obj(Object game_object) |
| bool | set_listeners(Object game_object, Object listener) |
| bool | set_3d_position(Object game_object, Transform transform) |
| bool | set_2d_position(Object game_object, Transform2D transform2D, float z_depth) |
| int | post_event(String event_name, Object game_object) |
| int | post_event_callback(String event_name, int flags, Object game_object) |
| int | post_event_id(int event_id, Object game_object) |
| int | post_event_id_callback(int event_id, int flags, Object game_object) |
| bool | stop_event(int playing_id, int fade_time, int interpolation) |
| bool | set_switch(String switch_group, String switch_state, Object game_object) |
| bool | set_switch_id(int switch_group_id, int switch_state_id, Object game_object) |
| bool | set_state(String state_group, String state_value) |
| bool | set_state_id(int state_group_id, int state_value_id) |
| float | get_rtpc(String rtpc_name, Object game_object) |
| float | get_rtpc_id(int rtpc_id, Object game_object) |
| bool | set_rtpc(String rtpc_name, float rtpc_value, Object game_object) |
| bool | set_rtpc_id(int rtpc_id, float rtpc_value, Object game_object) |
| bool | post_trigger(String trigger_name, Object game_object) |
| bool | post_trigger_id(int trigger_id, Object game_object) |
| int | post_external_source(String event_name, Object game_object, String source_object_name, String file_name, int id_codec) |
| int | post_external_source_id(int event_id, Object game_object, int source_object_id, String file_name, int id_codec) |
| int | get_source_play_position(int playing_id, bool extrapolate) |
| Dictionary | get_playing_segment_info(int playing_id, bool extrapolate) |
| bool | set_game_obj_output_bus_volume(int event_id, int listener_id, float control_value) |
| bool | set_game_obj_aux_send_values(int event_id, Array ak_aux_send_values, int send_values) |
| bool | set_obj_obstruction_and_occlusion(int event_id, int listener_id, float calculated_obs, float calculated_occ) |
| bool | set_geometry(Array vertices, Array triangles, String acoustic_texture, float occlusion_value, Object game_object, bool enable_diffraction, bool enable_diffraction_on_boundary_edges, Object associated_room) |
| bool | remove_geometry(Object game_object) |
| bool | register_spatial_listener(Object game_object) |
| bool | set_room(Object game_object, int ak_aux_bus_id, String room_name) |
| bool | remove_room(Object game_object) |
| bool | set_portal(Object game_object, Transform transform, Vector3 extent, Object front_room, Object back_room, bool enabled, String portal_name) |
| bool | remove_portal(Object game_object) |
| bool | set_game_obj_in_room(Object game_object, Object room) |
| bool | remove_game_obj_from_room(Object game_object) |
| bool | set_early_reflections_aux_send(Object game_object, int aux_bus_id) |
| bool | set_early_reflections_volume(Object game_object, float volume) |
| bool | add_output(String share_set, int output_id) |
| bool | remove_output(int output_id) |
| bool | suspend(bool render_anyway) |
| bool | wakeup_from_suspend() |


