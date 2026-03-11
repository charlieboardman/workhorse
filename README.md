Workhorse is an agent harness inspired by OpenClaw, but designed for synchronous workflow with a local model runner, so instead of spawning many agents and making many asynchronous API calls, we run one inference task at a time and slowly chew through the queue of tasks.

-Telegram integration and interaction inspired by OpenClaw
-Using npm @mariozechner/pi-coding-agent as the agent harness

Prompt passed to the pi agent:

pi --provider ollama --model $MODEL \
    -no-session \
    -p @../../instructions/SYSTEM.md

## Directory guide
runs/
Working directories corresponding to each incoming message

instructions/
Contains instructions for the agent based on what message they receive from telegram
