# Code Snippets: A sound effects manager

`class Sfx`
  `attr_accessor :heli_engine_low_pitch`
  `attr_accessor :queued`
  `attr_accessor :loop_watcher`

  `def initialize(args)`
    `@args = args`
    `@music_mast = 0.4`
    `@sfx_mast = 0.4`
    `@loop_watcher = []`

    `@mech_shoot_index = 0`
    `@mech_shoot_max = 2`

    `@mech_bullet_explode_index = 0`
    `@mech_bullet_explode_max = 3`

    `@mech_impact_index = 0`
    `@mech_impact_max = 2`

    `@heli_engine_low_pitch = 0.72`

    `@queued = []`
    `@last_played = -5`
  `end`

  `def stop(sound_id)`
    `pause(sound_id)`
    `# if @args.audio.key?(sound_id)`
    `#   @args.audio.delete(sound_id)`
    `# end`
  `end`

  `def pause(sound_id)`
    `if @args.audio.key?(sound_id)`
      `@args.audio[sound_id][:paused] = true`
    `end`
  `end`

  `def resume(sound_id)`
    `if @args.audio.key?(sound_id)`
      `@args.audio[sound_id][:paused] = false`
    `end`
  `end`

  `def loop(sound_id, queue: true)`
    `if @args.audio.key?(sound_id)`
      `resume(sound_id)`
    `end`

    `sound_data = nil`

    `case sound_id`
    `when :heli_engine`
      `loopee = @args.audio[sound_id]`
      `if loopee.nil?`
        `vol = 0.25`
        `sound_data = [sound_id, { input: "/sounds/heli/opengameart.org-helicopter-sounds-helicopter.wav", gain: @sfx_mast * vol, pitch: 1.0, looping: true, paused: false }]`
      `end`
    `when :heli_engine_low`
      `loopee = @args.audio[sound_id]`
      `if loopee.nil?`
        `vol = 0.20`
        `sound_data = [sound_id, { input: "/sounds/heli/opengameart.org-helicopter-sounds-helicopter.wav", gain: @sfx_mast * vol, pitch: @heli_engine_low_pitch, looping: true, paused: false }]`
      `end`
    `when :heli_engine_high`
      `loopee = @args.audio[sound_id]`
      `if loopee.nil?`
        `vol = 0.25`
        `sound_data = [sound_id, { input: "/sounds/heli/opengameart.org-helicopter-sounds-helicopter.wav", gain: @sfx_mast * vol, pitch: 1.5, looping: true, paused: false }]`
      `end`
    `when :objective_text_1`
      `loopee = @args.audio[sound_id]`
      `if loopee.nil?`
        `vol = 1`
        `sound_data = [sound_id, { input: "/sounds/text/chai_2a.wav", gain: @sfx_mast * vol, pitch: 1.0, looping: true, paused: false }]`
      `end`
    `when :music_menu_1`
      `loopee = @args.audio[sound_id]`
      `if loopee.nil?`
        `vol = 0.75`
        `sound_data = [sound_id, { input: "/sounds/music/chiptunesmusicandsfxpack/MeetTheBoss_Approaching(loop)(90).wav", gain: @music_mast * vol, pitch: 1.0, looping: true, paused: false }]`
      `end`
    `when :music_menu_2`
      `loopee = @args.audio[sound_id]`
      `if loopee.nil?`
        `vol = 0.75`
        `sound_data = [sound_id, { input: "/sounds/music/chiptunesmusicandsfxpack/MeetTheBoss_Fight(loop)(90).wav", gain: @music_mast * vol, pitch: 1.0, looping: true, paused: false }]`
      `end`
    `else`
    `end`

    `if (queue == true)`
    `if sound_data != nil`
      `@queued << sound_data`
    `end`
    `else`
      `@args.audio[sound_data[0]] = sound_data[1]`
    `end`
  `end`

  `def loop_to(sound_id1, sound_id2)`
    `@loop_watcher << [sound_id1, sound_id2] # change to sound_id2 after sound_id1 is gone`
  `end`

  `def play(sound_id)`
    `return unless @queued.length < 5`

    `sound_data = nil`

    `case sound_id`
    `when :mech_shoot`
      `@mech_shoot_index = (@mech_shoot_index + 1) % @mech_shoot_max`
      `mech_shoot_sym = ("mech_shoot_" + @mech_shoot_index.to_s).to_sym`
      `rand_id = rand(4) + 1`
      `wav_vol = 0.9`
      `sound_data = [mech_shoot_sym, { input: "/sounds/shooting/Ancient_Game_Flint_Lock_Rifle_Gun_Shot_#{rand_id}.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :mech_bullet_explode`
      `@mech_bullet_explode_index = (@mech_bullet_explode_index + 1) % @mech_bullet_explode_max`
      `sound_sym = ("mech_bullet_explode_" + @mech_bullet_explode_index.to_s).to_sym`
      `rand_id = rand(4) + 1`
      `wav_vol = 0.9`
      `sound = { input: "/sounds/explosions/Builder_Game_Fireworks_Bomb_Explosion_#{rand_id}.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }`
      `sound_data = [sound_sym, sound]`
    `when :mech_impact`
      `@mech_impact_index = (@mech_impact_index + 1) % @mech_impact_max`
      `mech_impact_sym = ("mech_impact_" + @mech_impact_index.to_s).to_sym`
      `rand_id = rand(8) + 1`
      `wav_vol = 0.15`
      `sound_data = [mech_shoot_sym, { input: "sounds/impact/bullet_impact_metal_heavy_0#{rand_id}.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :captive_rescue`
      `rand_id = rand(7) + 10`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/foley/foley_cloth_light_fast_movement_#{rand_id}.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :mech_death`
      `wav_vol = 0.5`
      `sound_data = [sound_id, { input: "sounds/mech/sci-fi_power_down_01.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :hunter_activate`
      `wav_vol = 0.5`
      `sound_data = [sound_id, { input: "sounds/hunter/Builder_Game_Electronic_Chirp_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :mech_menu_1`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/mech/Builder_Game_Electronic_Scan_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :captive_death`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/captive/Ancient_Game_Blood_Impact.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :menu_transition`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/transitions/War_UI_Noftification_Alert_Dark_Bell_Transition_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :menu_item_changed`
      `wav_vol = 0.9`
      `#sound_data = [sound_id, { input: "sounds/menu/War_UI_MenuFuturistic_Menu_Transition_Kick_and_Ring_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
      `sound_data = [sound_id, { input: "sounds/menu/War_UI_MenuSmall_Metallic_UI_Navigation_3.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :objective_proceed`
      `wav_vol = 0.9`
      `#sound_data = [sound_id, { input: "sounds/menu/War_UI_MenuSmall_Metallic_UI_Navigation_3.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
      `#sound_data = [sound_id, { input: "sounds/menu/War_UI_Noftification_Alert_Simple_High_Metal_Swell_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
      `#sound_data = [sound_id, { input: "sounds/menu/War_UI_MenuGame_Start_Gunshot_1no_shell1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
      `#sound_data = [sound_id, { input: "sounds/menu/War_UI_MenuSmall_Metallic_UI_Navigation_3.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
      `sound_data = [sound_id, { input: "sounds/menu/War_UI_MenuFuturistic_Menu_Mechanical_Page_Turn_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :game_enter`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/menu/War_UI_MenuFuturistic_Menu_Mechanical_Page_Turn_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :game_over`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/cinematic/cinematic_LowDrone1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :unlock_1`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/lock-unlock/Puzzle_Game_Unlock_Mechanical_Large_01.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :splash_transition_1`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/transitions/War_UI_MenuFuturistic_Menu_Rounded_Transition_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `when :splash_transition_2`
      `wav_vol = 0.9`
      `sound_data = [sound_id, { input: "sounds/transitions/War_UI_MenuFuturistic_Menu_Rounded_Transition_2.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]`
    `else`
      `# default? clown horn?`
    `end`

    `if sound_data != nil`
      `@queued << sound_data`
    `end`
  `end`

  `def tick(args)`
    `@args = args`
    `if @queued.length > 0`
      `tick_count = args.state.tick_count`
      `tick_diff = tick_count - @last_played`
      `if tick_diff > 4`
        `@last_played = tick_count`
        `sound_data = @queued[0]`
        `@queued.delete_at(0)`
        `args.audio[sound_data[0]] = sound_data[1]`
      `end`
    `end`

    `if @loop_watcher.length > 0`
      `music_data = @loop_watcher[0]`
      `if args.audio.key?(music_data[0]) == false`
        `loop(music_data[1], queue: false)`
        `@loop_watcher.delete_at(0)`
      `else`
        `@args.audio[music_data[0]][:looping] = false # stop looping sound_id1`
      `end`
    `end`
  `end`
`end`
