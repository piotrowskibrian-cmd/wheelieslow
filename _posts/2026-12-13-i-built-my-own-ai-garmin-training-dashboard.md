---
title: "I built my own AI Garmin training dashboard"
date: 2026-12-13 18:00:00
category: Training
summary: "Garmin opened up its data to individual athletes this fall, so I used AI to build a dashboard that tracks my build to UNBOUND and tells me when I'm doing too much."
image: /assets/img/posts/fitness-fatigue-chart.png
image_alt: "Chart from Brian's training dashboard showing fitness, a 42-day average of training load, and fatigue, a 7-day average, from January through early December 2026"
---

After the last couple of months, I realized I didn't just want to know how far I'd ridden. I wanted to know when I was doing too much, to prevent more injuries and overtraining.

Garmin collects a lot of that information already. Resting heart rate, HRV, sleep, training load, every ride, every gym session, ski days and every other workout. I've used Strava and TrainingPeaks over the years, and they're good tools, but I didn't want to pay for yet another subscription just to see my own data.

So I built my own dashboard.

## How it came together

This fall, Garmin started letting individual athletes create a personal key to download their own data. That opened the door.

I'm not a programmer. I used Claude Code and described what I wanted in plain English. It wrote a small program that pulls my Garmin history and turns it into a single page I can open anytime. Everything runs on my own computer, and my data stays there.

## What's on it

- **Race countdowns.** Days until UNBOUND and Leadville, front and center, which is great motivation on a dark December morning.
- **The build.** My riding hours each week compared with a target ramp toward UNBOUND, building gradually through the spring with every fourth week easier.
- **Recovery.** Resting heart rate, HRV and sleep, compared with my own normal rather than someone else's.
- **The gym.** Strength and climbing, since for me those matter as much as the riding.
- **Ski days.** I really love skiing, so I wanted those days called out on their own instead of lumped in with everything else.
- **Personal bests.** Because why not.

## What it's already told me

Two things jumped out right away.

First, it flagged several days in late November and early December where my HRV was low and my resting heart rate was high at the same time. Together, those usually mean you're under-recovered. Those were the same days I was at elevation in Colorado. I wasn't feeling well, so I decided to take some time off even though I had a bike with me. Seeing it in the data made it a lot easier to accept that backing off was the right call, not pushing through.

Second, it called me out on my ramp. Five of the last eight weeks jumped more than 10% in hours or load from the week before. That's exactly how I've ended up hurt before. I wanted to ride, and the dashboard kept telling me to back off.

{% include photo.html src="/assets/img/posts/training-ramp-chart.png" alt="Chart of Brian's weekly riding hours by bike type through 2026, with warning markers on weeks that jumped too fast and a dashed target line ramping toward 12 to 14 hours a week by spring 2027" caption="My weekly riding hours. The triangles mark weeks that jumped more than 10%; the dashed line is the plan toward UNBOUND." %}

## How I actually use it

The biggest difference is how easy it is to compare. Everything sits on one page, so I can line up this week against the last four, this fall against last fall, or one season against another without clicking through a dozen screens.

I also keep a pinned chat with Claude just for training. That's where I talk through my training load, look back at past weeks and months, and plan what comes next. Because it has my history, it's like talking to someone who's been watching every ride. Once I start building volume, I plan to log how hard each session felt too, so the chat can weigh how tired I actually feel against what the numbers say.

The most eye-opening part was asking it to tell me what kind of rider I am. I've always struggled with that. I never thought of myself as a climber or a sprinter. So I had it dig through years of my Garmin data.

The answer surprised me. My power barely changes with the terrain. I put out about the same number on hard climbing rides as on flat ones. And on my longest rides, including a 7¾-hour, 135-mile day in 2022, I held almost the same power for the whole ride as I did in my best 20 minutes of it. Most riders fade a lot more than that.

That's a diesel: someone who picks a number and holds it all day. It explains a lot about my years racing cyclocross, which rewards repeated hard surges more than steady power. It's also exactly what long gravel and mountain bike races like UNBOUND and Leadville reward.

## What it isn't

It's not a coach, and it's definitely not a doctor. It's a second set of eyes on the numbers. It can spot a pattern I'd miss, but it doesn't know how my knee feels or how my week at work went. I still make the call. I've read a lot about training and worked with two different coaches over about five years, so I'm not starting from scratch. The difference is that now I'm making it with better information.

## Should you try it?

If you're on Garmin and don't mind a little tinkering, it's worth a look. A couple of tips if you do:

- **Keep your Garmin key private.** Treat it like a password. Don't paste it into chats, screenshots or anything you share.
- **Start with one question.** Mine was "am I recovering?" Build around that before adding everything else.

The best part is that it's mine. It tracks the things I care about, in the way I think about them, and it'll grow with me as the season gets closer.

If you've built something similar, or you're curious how it works, [email me](mailto:{{ site.contact_email }}).

*I'm not a doctor or a coach. This is just what's working for me.*
