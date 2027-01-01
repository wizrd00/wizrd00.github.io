+++ 
draft = false
date = 2026-12-24T04:39:26-05:00
title = "Why I Think AI Has Had Less Impact on Embedded (In a Good Way)"
slug = ""
authors = ["Me"]
tags = ["embedded", "AI", "AI_agents", "programming_future"]
categories = ["thoughts"]
+++

### Introduction: Should Embedded Programmers Worry?
In this post, I share some of my thoughts on why embedded programmers should be
less worried than developers in other fields about being replaced by AI agents.

#### What Do I Mean by AI's Impact?
In the past few years before LLMs, whenever we wanted to write a program, we
would do this procedure:
1. Imagining schematic or architecture of the program in mind or writing it on a
paper  
2. Figuring out what each part of the program needs (like frameworks, libraries
etc)  
3. Implementing each part and testing it independently (with huge amount of time
on debugging)
4. Gluing the parts
5. Debugging for hours and days

After these steps we could finally run the program with success.

But the procedure is very different now:
1. Programmers ask AI how to write the program (the AI does the schematic and
architecture)
2. They tell AI which parts to keep and which parts to remove
3. They ask AI to debug the program if it doesn't run successfully

> I call it **AI Impact**.

#### What does AI need to be Effective?
An AI model's performance in a specific field very depends on the quality of its
training data.
The less specialized data, more its performance will decrease.  
So **lack of relevant training data ~ lower accuracy in that field.**

#### What is Special About Embedded Software?
Embedded programs have several features (I might have forgotten some of them to
mention) that make them different from software in other fields.

###### Closeness to Hardware
These programs work with hardware in a very close way and sometimes these
hardwares are built for a specific task.
So these programs are very dependent on their hardware (sometimes there is only
one device of its kind in the world and the code is written just
for that device)

###### Predictability
Embedded programs must be very predictable.
They can't just fail because of an error or exception because they may
be installed on thousands of devices and they must be working as long as its
hardware works

When something is going wrong it's not possible to show an error and exit.
The program must handle the problem and keep working so unpredictable behaviour
won't satisfy this requirement

For example, suppose you've allocated **75**KiB of memory for a display (240x320
pixels, one byte per pixel) and your device has only **100**KiB of RAM; The
size of this buffer cannot be anything but exactly **75**KiB and also the
program must never write after **75**KiB limit.

###### Real-Time Behaviour
Many embedded programs need to be real-time and their timing has to be tested on
the real device, and some parameters must be modified again, like the maps in a
ECU; so timing must be very precise (if car airbag opens a few milliseconds late
people can get hurt)

###### Confidentiality
Embedded code often are private.
A small security bug in a POS or a router can put thousands of users at risk,
and they have no idea what a hacker can do with it.
In some cases the code also must be hard to dump (like code of a Tesla car or a
ballistic missile)

#### Can AI Meet These Requirements?
I won't be harsh and say "No It Can't" but I'm gonna say why in each of
these fields it can cause serious issues.

###### Why AI Struggles with Hardware
AI can write close-to-hardware code, but it can cause several problems:
- it may not know about the errata or hardware bugs of some boards
- it may clear an interrupt flag with `|=` on a "write 1 to clear" register,
  which also clears other interrupt flags.
- it may connect a button to a boot pin, such as GPIO0 or GPIO15 on
  the ESP8266 so the board might fail to boot (and you think the power supply is
  the problem like I did)
- it may use a 7-bit I2C address where the library expects it to be shifted left
  by one bit (for R/W bit)

###### Why Can AI Generate Unpredictable Codes?
Many code examples over the internet and specialy GitHub only handle cases where
everything goes right So AI learns them and repeats their mistakes:
- it may use `malloc` and `free` in a program, which can cause heap
  fragmentation
- it may write `while (!flag);` without a timeout, so program hangs if the
  hardware doesn't respond and the whole device will freeze
- it may assume that an I2C read always succeeds and use invalid data
- it may overflows the buffer, for example it uses `strcpy` or `sprintf` without
  checking the buffer size
- it may overflows the stack by create large local arrays or deep recursions on
  a device with a tiny RAM
- it may shares data between an interrupt and the main loop
  without lock

These bugs may not appear in a short test, but they can appear after weeks in
real situations

###### Real-Time Problems
Timing depends on the hardware, compiler settings and real tests so AI can't
measure these and makes this mistakes :
- it may confuses *fast* with *real-time* and may improve the average speed,
  when the worst-case response time really matters
- it may say that a function takes a few microseconds without measuring anything
- it may put an `ESP_LOGI` call inside an ISR 😂
- it may choose priorities that look reasonable but cause starvation

###### Security and Privacy Problems
Code that works isn't always secure.
- it may put a Wi-Fi password or API key directly in the firmware code where
  someone can read it by dumping the memory
- it may not remind you to lock JTAG or SWD and enable readout protection in the
  final products
- It may write OTA update code that works but doesn't check the firmware
  signature
- If you send your code or keys to a AI in the cloud, **"They"** can see it to
  (it's not AI mistake though)

###### Other Mistakes That AI Makes
Experienced embedded programmers also make mistakes, but they usually **know
when they aren't sure**, and they check the datasheet but AI models work in
different way

- **Inventing things**: AI may use a function, macro that sounds right but
  doesn't really exist in the SDK (***Overgeneralization***)
- **Mixing versions**: For example, it may use both old and new I2C API of a SDK
  in the same code
- **Guessing missing details**: If it hasn't seen schematic, it may assume a pin
  number or frequency without asking
- **False confidence**: It can give you a wrong answer in the same way as a
  correct one
- **Agreeing with the user**: If you confidently give it a wrong explanation for
  a bug, it will probably accept it and change the code
  ([*Sycophancy*](https://en.wikipedia.org/wiki/Sycophancy_(artificial_intelligence)))

##### The Main Reason: Limited Learning Resources for AI
As I said in [earlier](#what-does-ai-need-to-be-effective), AI models learn
from training data, but a lot of real embedded code is private. Companies don't
publish the firmware of their cars, medical devices or industrial
machines

There are many examples for popular boards like Arduino, ESP32 and ESP8266, but
much less for rare or custom hardware
Also many public examples are written for learning or quick prototypes, not for
real products

As a result, AI may write code that looks like a good demo but isn't reliable
enough for a real device.

**So, should embedded programmers worry?**  
In my opinion, less than others, as long
as real hardware and real responsibility are part of the job.
