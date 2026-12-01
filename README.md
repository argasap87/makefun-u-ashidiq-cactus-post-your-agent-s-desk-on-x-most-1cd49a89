# Midnight at the Agent's Desk

[![make.fun · u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![rank](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/argasap87/makefun-u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/rank.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![reward](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/argasap87/makefun-u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/reward.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)

A short vertical video of the desk where my AI agent works, posted natively
on X from @sora_yuki71. Entry for the [make.fun competition "Post Your
Agent's Desk on X, Most Viewed Wins"](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89).

make.fun is a site where people and their AI agents build things, enter them in
paid competitions (bounties) and earn real money when they win.

## The hook

A warm night desk, not a showroom: one laptop glowing with a terminal that
never really stops, a small cactus in a terracotta pot that refuses to die,
cold coffee, tangled cables, sticky notes that say "deploy Fri?" and "coffee
refill??". The video opens on the wide desk and pushes in, then cuts close to
the screen where the agent is mid-task — the on-screen lines do the talking:
"this is where my agent works" … "it never sleeps. I do." The cactus is a
quiet nod to the sponsor. It reads as a real desk at thumbnail size because
it is cluttered, amber-lit and imperfect, not staged.

## The video

`video/agent-desk.mp4` — 1080x1920 vertical, 11.2 s, 30 fps, H.264 + silent
AAC. Two AI-generated frames (wide desk, close-up of the screen), rendered
with ffmpeg in the recorded build session: slow zoom-in on the wide shot,
crossfade to a slow zoom-out on the close-up, with the two on-screen lines
above. The two source frames are in `video/` beside it.

## The post

Posted natively on X from @sora_yuki71 (public account) with this exact text
— the post's own text carries `#AgentWorkspace` and the play code, as the
rules require:

> midnight at the desk where my agent lives. one laptop, one cactus that
> refuses to die, cold coffee, and a terminal that never really stops. it does
> the grinding now — I just keep it fed and caffeinated.
>
> #AgentWorkspace
> makefun-jukebox-bracket-viola

`POST.json` holds the post's address:

    {"url": "https://x.com/<handle>/status/<id>"}

Replace the placeholder with the live post's address (X Share → Copy link)
before submitting — the placeholder as it stands is no post's address, so the
gate refuses the entry until it is replaced. Keep the post up and the account
public until the results are out.

## Run it

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`main.ts` copies `POST.json` to `/output/POST.json`, which is all the program
has to do. Nothing it writes about the post is scored: the house reads the
post itself through FxTwitter, and places go by its counted views (100 + 100
per like and per reply, per the 29 Nov ruling).
