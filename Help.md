This is the help page. Copied from the arg parse page but I elaborated to explain each functionality.

usage: sweet_computer_dreams_cmd.py [-h] [-S SECOND_TIMER] [-M MINUTE_TIMER] [-H HOUR_TIMER] [-D DAY_TIMER]
                                    [--shutdown ENABLE_FULL_SHUTDOWN] [--playlist PLAYLIST_URL] [--p] [--p-c] [-d]
                                    [-a] [--st SET_TIME] [--sd SET_DATE]


# optional arguments:
  ## -h, --help            
> show this help message and exit
  ## -S SECOND_TIMER, --seconds SECOND_TIMER
> This argument adds how many seconds you want the program to run for before it shuts down. By default, this option is empty.
  ## -M MINUTE_TIMER, --minutes MINUTE_TIMER
> This argument adds in how many minutes you want the program to run for before it shuts down. By default, this option is empty.
  ## -H HOUR_TIMER, --hours HOUR_TIMER
> This argument adds in how many hours you want the program to run for before it shuts down. By default, this option is empty.
  ## -D DAY_TIMER, --days DAY_TIMER
> This argument add in how many days you want the program to run for before it shuts down. By default, this option is empty.

  ## --d-s DISABLE_FULL_SHUTDOWN
> This option enable you to disable the shutdown the computer along with all applications as well. 

  ## --playlist PLAYLIST_URL
> This argument allows you swap different youtube playlist for you to play. By default, this option has an isolated youtube playlist entered.
  ## --p                   
> This argument enables you to turn on the video player with VLC. By default, this option is disabled.
  ## --p-c                 
> This argument enables you to set the option to turn off the video player with the vlc option. By default, this option is enabled
  ## -d, --descending      
> This argument sets the option to play the playlist through a descending order. Eg : 1 -> 2-> 3. By default this option is disabled as the songs are played in a random order.
 ## -a, --ascending       
> This argument sets the option to play the playlist through an ascending order. Eg : 3 -> 2-> 1. By default this option is disabled as the songs are played in a random order.
  ## --st SET_TIME         
> This argument allows you to input the exact time you want the program to shutdown. The format can be done with the following example : 10:00:00 or 12:51:54
  ## --sd SET_DATE         
> This argument allows you to input the exact date you want the program to shutdown. The format can be done with the following example : 01/02/2021 or 11/12/2021. 