[alias]
    br = branch
    co = checkout
    cm = commit -m
    cia = commit --amend --no-edit
    st = status
	cmrp = "!f() { git add -A && git commit -m \"$@\" && git pull --rebase origin developer && git push -f; }; f"
	ciarp = "!f() { git add -A && git cia && git pull --rebase origin developer && git push -f; }; f"
[push]
	default = current
[core]
    eol = lf
    autolf = input
    autocrlf = false