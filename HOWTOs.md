This page discusses simple How-to questions.

## Record input for playback

1. Open Console.
2. Type $recording.start (follow on-screen instructions).
3. Results: https://youtu.be/hTP0CRiRKzw

## Generate the DragonRuby Documentation set

	require "app/dragonruby-game-toolkit-contrib/dragon/docs.rb"
	require "app/dragonruby-game-toolkit-contrib/dragon/kernel_docs.rb"
	Kernel.export_docs!

## Open a browser

`$gtk.openurl`

## Most lightweight way to call a method every second

`some_method if args.state.tick_count.zmod? 60`

## Suppress the low framerate message

I put args.gtk.log_level = :off in my tick method but I still get the annoying low framerate message, anyone know how to actually turn it off? (https://discord.com/channels/608064116111966245/608064116984250379/792881804495290388)

	module GTK
	  class Runtime
		module Framerate
		  def check_framerate
			# noop
		  end
		end
	  end
	end

OR

	module GTK
	  class Runtime
		module Framerate
		  def framerate_below_threshold?
			false
		  end
		end
	  end
	end
