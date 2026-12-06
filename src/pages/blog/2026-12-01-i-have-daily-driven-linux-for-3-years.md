---
layout: "../../layouts/Blog.astro"
title: "I have daily driven Linux for (almost) 3 years"
desc: "And you know what? I like it"
date: 1 December 2026
tags: ["tech", "software", "linux"]
---

**Back in February 2024 I made the switch from Windows to Linux on my main PC.** Not because I was fed up with Windows or anything, but I saw a good amount of people use Linux with KDE Plasma on places like the Fediverse, and I really wanted to give it a try too. *And so it begins~*

Now my main PC at the time had an 11th Gen Intel Core i3 processor, 256GB NVMe SSD for storage, and a whopping 4GB of RAM.

My goal was to have a Windows-Linux dualboot while having a separate partition for data, which i managed to do although it's not the simplest thing in the world when you only have that much storage.

I already had some Linux experience beforehand so I knew what I was doing, though if it was on real hardware it would've always been a dualboot, but I had zero experience doing this on UEFI, where its at least easier than on Legacy BIOS.

# OS #1: Kubuntu 22.04
**So my first stop was Kubuntu**, because my experience with Linux at this point was primarily Ubuntu and flavors. I chose the latest Kubuntu LTS at the time, which was *still* 22.04.

I used to "not like" KDE's UI but I fell in instant love with it as soon as I installed Kubuntu.

And I've been increasingly migrating my workflow as much as I could, including casual daily-use stuff, speaking of which I would say **if all you do on your PC is basic tasks like browsing, Linux will work without any issue.**

For the browser, most distros have **Firefox** preinstalled but you also have the choice of **Chrome** <small>(or any other Chromium-based browser)</small>. **VLC** is also there for a local media player, and for an office suite, **LibreOffice** can do the job.

Anyway Kubuntu was a pretty good first distro which I can recommend if you're new and just want something that works, but I wanted to try something else...

# OS #2: Debian 12
In July 2024 I thought it was time to try something else, mainly motivated by KDE 6 having already been out since March 2024. So I "distrohopped" from Kubuntu to **Debian Stable**. <small>(did you know Ubuntu is actually based on Debian?)</small>

However I was still "new-ish" to maining Linux at this time and wasn't familiar enough with what the numerous Linux distros offer.

I thought maybe I'd end up on KDE 6, but turns out Debian 12 only had **KDE 5.27**, while Kubuntu 22.04 only had **KDE 5.24**.
*Not a big deal, I was fine with KDE 5.* But my Debian Stable experience has not been the best either way.

Not to say it's the worst thing, it can be good in certain cases, but it wasn't for me, and I personally wouldn't recommend Debian Stable especially to newcomers either.

One issue I have with Debian Stable is `sudo`, which doesn't work unless you add your user account to sudoers manually in not-so-user-friendly ways (i.e. via terminal/editing text files). Another are the packages, of which versions are frozen, which meant I was stuck on older software versions, missing out on new features etc.

Especially on my old 4GB RAM i3 laptop, it was a worse experience than on Kubuntu. The RAM would often fill up and the entire machine would freeze with no choice but to hard-reset, which is something I don't want to do every single day! So I had to use something called `early-oom` just so my machine doesn't freeze!

However this was no longer an issue after I replaced it with [my current laptop](../2025-02-15-lenovo-ideapad-1-6-month-review) which has more than double the RAM, but the other issues still stood. Although my setup always worked better on Wayland, being on KDE 5 I was often forced to use ancient X11 because the Wayland session was buggy.

# OS #3: Arch Linux
With the issues on the previous distro, I distrohopped again in January 2025. Being the power user I am, ***I went the Arch (btw) route.***

What makes Arch special is the installation process, which is not a GUI, but instead a CLI, where you have to type commands. And although `archinstall` exists, I chose the manual install route every time, which allowed for more flexibility.

Apart from the installation process <small>(which is not Linux-beginner-friendly)</small>, **Arch Linux has unironically been the best Linux distro I used. I've been using it for almost 2 years** and it has been stable and did the job really well.

Truly latest versions of software as soon as they're ready, I got to use KDE 6 from the start which proved to be an improvement over KDE 5, especially on Wayland, but all those other issues that plagued my workflow in the past have been patched over time.

![Obligatory fastfetch of my current setup](/img/blog/52.png)

---

That said, there's still one major problem that keeps me from fully switching to it: my video editing software.

I edit videos on **DaVinci Resolve** *(or "DVR")*, which is cross-platform, so theoretically it shouldn't be a issue, right? *Well, no.*

**The problem is that DaVinci Resolve has POOR Linux support.** I've tried it myself on my machine once and it would freeze my entire system after a while.

Unlike on Windows, it doesn't support integrated GPUs, at least not in an usable manner, so you'll need a dedicated GPU, which there's no way I can install on my current machine.
Furthermore the free version of DVR doesn't support H.264 on Linux, so you'll need the paid Studio version.

Nonetheless, I have to choose between either keeping Windows just for DVR or switch to a different video editing software. However there aren't really any viable video editing software on Linux that I know of aside from Kdenlive, which I was never able to get used to :(

VMware also used to be a big issue but nowadays it's properly usable especially on Wayland, however there's the infamous stage where you have to manually set up `vmmon` & `vmnet` which means extra steps unlike on Windows.
If you tend to use VMware often like me, I recommend using the `linux-lts` kernel instead of the main `linux` kernel, I've used the LTS kernel for many months now and I never had any issue with VMware just because there's a new kernel release.

# Conclusion
**I actually enjoyed using Linux** and would love to keep using it, but like I said, lack of (good) DVR support is a detriment for me to fully switch to it.

I have to maintain a Windows-Linux dualboot this entire time and all I have is 512GB of storage on my current machine. Windows & Linux only report "476GB". They're on two separate partitions of 100GB each, so I only have 276GB left for a data partition. I only use one of the OSes on a daily basis, which as you guessed it, it's Linux. The other is just eating my storage ...*most of the time*.

:::div{.box}
**Storage measurements 101**
Windows and Linux actually measure disk capacity in **GiB** (Gibibyte), not **GB** (Gigabyte).
They both abbreviate Gibibyte as **GB** <small>(which is the common abbreviation for Gigabyte!)</small> instead of **GiB**, which can be confusing. *I only know this now thanks to the research I did writing this post.*

512GB equals 476GiB, and 1000GB (1TB) equals 931GiB.
:::

So if I can't do everything I want on Linux, I might as well just go back to Windows for the time being and I'll very likely do so soon.

Maybe I'll go back to maining Linux one day, either if DVR actually becomes usable there or when I have more storage or a capable-enough PC, but that remains to be seen.

**At the end of the day Linux IS better than ever, and can be a viable Windows replacement. For some (like me), it ultimately depends on their needs.**
App support is better than ever, but there are people who rely on proprietary software which still doesn't support Linux, like Adobe for example.
For others, the *Microsoft® Windows® Operating System* still works just fine, and furthermore it's been improved thanks to the "K2" effort, so they have no reason to switch.

As one last TL;DR for those actually interested in trying out Linux but are beginners, my distro recommendations are Kubuntu or Linux Mint.
If you're looking for something more lightweight I would ideally go with something like Xubuntu (I've used it on real hardware before and its been great too).

Anyway that's it from me, no promises but I plan to write more blog posts in the future so expect more coming your way. Take care <3