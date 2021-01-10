Just started playing with tmux

https://www.youtube.com/watch?v=BHhA_ZKjyxo

https://gist.github.com/mloskot/4285396

https://web.archive.org/web/20200603210306/http://cheat.errtheblog.com/s/tmux


Tmux lets you have multiple terminals open even when using ssh.
It can also let you run a program in ssh and exit the ssh session and keep programs running "in the background"



## Simple commands

CTRL-B c - create new window

CTRL-B 1 - switch to window 1

CTRL-B n, and CTRL-B p = next or previous window

CTRL-B , - rename window

CTRL-B w - show all windows

CTRL-B % - split vertically

CTRL-B : "split" - split horizontally

CTRL-B q - list panes

  While panes are listed, you can type the # to switch to that pane


CTRL-B d - detach

CTRL-B ? List all keybindings

tmux new-session -s name

tmux list-sessions

tmux attach -t 0
