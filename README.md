# next-episode
watch the next episode - cli tool

# installation

put the script into your `~/.local/bin` or symlink it there

# usage

The episodes have to be in the right order if you do an `ls | sort`.

## start a new show
	
	# the directory basename is used to remember the show by
    cd thenewbestshow
	
	# watch the episode and have the added arguments remembered
	thenewbestshow$ next-episode S01E01_welcome_to_the_playground.mkv --slang=en
	
	# watch the next episode
	thenewbestshow$ next-episode
	
	# watch the last epsiode (maybe didn't finish?)
	thenewbestshow$ next-episode -l
	
	# watch the episode before the last (go backwards)
	thenewbestshow$ next-episode -b
	
It shows you the episode it is going to play. Just press return. If
you want to answer "No" to a question, you have to enter `n`. You can
also always `C-c` to exit, obviously.

# Configuration

The data is stored in `~/.next-episode.db` and the default media
player is `mpv`, but you can change that by modifying the
script. There is no config UI or config file.
