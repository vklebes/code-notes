# Shell one-liners

- Find the 10 biggest files: `du -ah . | sort -rh | head -n 10`
- Kill process on a port: `lsof -ti:3000 | xargs kill -9`
- Pretty JSON: `pbpaste | jq . | pbcopy`
- Watch a command: `while sleep 1; do clear; some-cmd; done`
