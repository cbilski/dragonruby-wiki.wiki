### Check the game load status

`$gtk.load_status == :ready`

### Dialog-Style Text 

https://discord.com/channels/608064116111966245/686226699653742650/751954150706905168 (Adam)

	def tick args
	  args.state.text ||= Foo.new text: "hello there, grandson.", spawn_tick: args.state.tick_count

	  args.outputs.labels << [ 450, 475, (args.state.text.bar args.state.tick_count) ]

	  if args.inputs.keyboard.key_down.space
		args.state.text.reset
	  end
	end

	class Foo
	  def initialize options
		@@read_speed = 4
		@text = options[:text]
		@spawn_tick = options[:spawn_tick]
		@pos = 0
	  end

	  def bar tick_count
		to_return = @text[0...@pos]
		
		if (tick_count - @spawn_tick).mod(@@read_speed) == 0
		  increment
		end

		to_return
	  end

	  def increment
		@pos += 1 if @pos + 1 <= @text.length
	  end

	  def reset
		@pos = 0
	  end
	end

### Project Sprites onto an arbitrary grid
https://discord.com/channels/608064116111966245/674410581326823446/794777799638515723

	args.layout.rect(row:, col:, w:, h:) # returns a rect (layout has 12 rows and 24 columns... floats can be used)

	args.outputs.sprites << args.layout.rect(row: 0 col: 0, w: 1, h: 1).merge(path: 'sprites/button.png)

