```
def tick(args)
  #--- do this somewhere in your main game loop ---
  args.sfx ||= Sfx.new(args)
  args.sfx.tick(args)

  # usage:
  # args.sfx.play(:splash_1)             # play once
  # args.sfx.loop(:music_menu_1)         # loop music1
  # args.sfx.loop_to(:music_1, :music_2) # after :music_1 ends then loop :music_2
  # args.sfx.loop_to(:music_2, :music_1) # after :music_2 ends then go back to :music_1
end

module GTK
  # monkey-patch Args to add game-specific attributes
  class Args
    # sfx manager
    attr_accessor :sfx
  end
end

class Sfx
  attr_accessor :queued
  attr_accessor :loop_watcher

  def initialize(args)
    @args = args
    @music_mast = 0.4
    @sfx_mast = 0.4
    @loop_watcher = []

    @queued = []
    @last_played = -5
  end

  def stop(sound_id)
    pause(sound_id)
    # if @args.audio.key?(sound_id)
    #   @args.audio.delete(sound_id)
    # end
  end

  def pause(sound_id)
    if @args.audio.key?(sound_id)
      @args.audio[sound_id][:paused] = true
    end
  end

  def resume(sound_id)
    if @args.audio.key?(sound_id)
      @args.audio[sound_id][:paused] = false
    end
  end

  def loop(sound_id, queue: true)
    if @args.audio.key?(sound_id)
      resume(sound_id)
    end

    sound_data = nil

    case sound_id
    when :music_menu_1
      loopee = @args.audio[sound_id]
      if loopee.nil?
        vol = 0.75
        sound_data = [sound_id, { input: "/sounds/music/music1.wav", gain: @music_mast * vol, pitch: 1.0, looping: true, paused: false }]
      end
    when :music_menu_2
      loopee = @args.audio[sound_id]
      if loopee.nil?
        vol = 0.75
        sound_data = [sound_id, { input: "/sounds/music/music2.wav", gain: @music_mast * vol, pitch: 1.0, looping: true, paused: false }]
      end
    else
    end

    if (queue == true)
      if sound_data != nil
        @queued << sound_data
      end
    else
      @args.audio[sound_data[0]] = sound_data[1]
    end
  end

  def loop_to(sound_id1, sound_id2)
    @loop_watcher << [sound_id1, sound_id2] # change to sound_id2 after sound_id1 is gone
  end

  def play(sound_id)
    return unless @queued.length < 5

    sound_data = nil

    case sound_id
    when :death
      wav_vol = 0.5
      sound_data = [sound_id, { input: "sounds/death1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]
    when :menu_1
      wav_vol = 0.9
      sound_data = [sound_id, { input: "sounds/menu_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]
    when :unlock_1
      wav_vol = 0.9
      sound_data = [sound_id, { input: "sounds/unlock_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]
    when :splash_1
      wav_vol = 0.9
      sound_data = [sound_id, { input: "sounds/splash_1.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]
    when :splash_2
      wav_vol = 0.9
      sound_data = [sound_id, { input: "sounds/splash_2.wav", gain: @sfx_mast * wav_vol, pitch: 1.0, looping: false, paused: false }]
    else
      # default? clown horn?
    end

    if sound_data != nil
      @queued << sound_data
    end
  end

  def tick(args)
    @args = args
    if @queued.length > 0
      tick_count = args.state.tick_count
      tick_diff = tick_count - @last_played
      if tick_diff > 4
        @last_played = tick_count
        sound_data = @queued[0]
        @queued.delete_at(0)
        args.audio[sound_data[0]] = sound_data[1]
      end
    end

    if @loop_watcher.length > 0
      music_data = @loop_watcher[0]
      if args.audio.key?(music_data[0]) == false
        loop(music_data[1], queue: false)
        @loop_watcher.delete_at(0)
      else
        @args.audio[music_data[0]][:looping] = false # stop looping sound_id1
      end
    end
  end
end
```