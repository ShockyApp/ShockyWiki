---
title: Safety
nav_order: 2
---

# Safety

Shockers give real electric shocks. Read this before you use one, and make sure everyone who wears one or controls one has read it too.

{: .warning }
Never put a shocker on the neck, head or chest, or anywhere near the heart or spine. A shock there can affect your heartbeat, breathing, sight or hearing, or make you pass out.

## Where to wear it

![Front and back of a body. Green ticks on the upper arms, forearms, front of the hips, thighs and calves. Red crosses on the neck, over the heart and down the spine.](images/placement.svg)

- **Only on the arms, the legs or the front of the hips**, such as the upper arm, the thigh or the upper inner thigh.
- **Not on the genitals.** A shocker pushes its current through two small metal prongs, which can burn thin, sensitive skin. Nobody has tested these shockers there, and they aren't made for it.
- **Never** on the neck, the head, the chest, near the heart, or along the spine. That includes wearing one as a collar.
- Don't touch the metal contacts while it's on.
- Wear it on clean, dry skin that isn't broken or irritated. Move it to a different spot now and then, and stop if the skin gets sore or red.

## Who shouldn't use one

Don't use a shocker if you:

- have a pacemaker, a defibrillator or any other implanted electronic device
- have a heart condition, epilepsy or seizures
- are pregnant
- are under 18
- have been drinking or taking drugs

If you aren't sure, ask a doctor first.

## When to use it

- Not in water, such as in the bath, the shower or a pool, and not when you're sweating heavily.
- Not while sleeping, driving or operating machinery.
- Preferably not alone. Have someone with you who can unplug the ESP32 if something goes wrong (see [below](#stopping)). Never use it alone if you couldn't take it off yourself, like when you're tied up.

## Start low

- Try it on yourself first, with **Vibrate** and then a low shock intensity, before anyone else controls it.
- Use the lowest intensity and shortest duration that does what you want. Raise it slowly.
- Set limits everywhere other people or apps can send commands: on [share links](Share-links.md), [API keys](API.md) and in [Shocky OSC](VRChat.md). Nothing they send can go over those limits.

## Consent

- Everyone involved has to be an adult who agrees to it, and can change their mind at any time.
- Agree on limits before you start, and on a word or sign that means stop.
- A share link lets other people control the shocker. Give links only to people you trust, keep shock off unless you want it, and **Pause** or **Revoke** a link the moment you want it to stop.

## Stopping

Shocky doesn't have an emergency stop that works everywhere at once. Plan how you'll stop it before you start.

**Have someone with you who can cut the ESP32's power.** Show them where it is and how to unplug it before you start. If you get hurt, pass out or can't reach it, they can stop everything at once.

**Keep the ESP32 where you can unplug it.** The ESP32 sends the radio signal for the whole time a command runs. Pull its USB cable or switch off its power, and the signal stops, and the shocker with it. Good setups:

- The ESP32's USB charger in a power strip with a switch, within reach of the person wearing the shocker and the person with them.
- The ESP32 on a desk or shelf next to you, not behind furniture or in another room.

Other ways to stop:

- **Stop** on the shocker's card, on the website or on a share link. It always works, even on a paused link.
- **Stop** in [Shocky OSC](VRChat.md), top right. Closing Shocky OSC also stops anything it started.
- Turn the shocker off with its power button, or take it off.

## If something goes wrong

Stop at once and take the shocker off if you feel pain that isn't what you expected, dizziness, a racing or irregular heartbeat, trouble breathing, or changes to your sight or hearing. If any of these don't pass quickly, or someone passes out, **call emergency services**.

## What Shocky does for you

- The ESP32 stops every shocker the moment it loses its connection to the server.
- Every command ends with 300 ms of "vibrate at 0", so the shocker stops.
- Nothing runs longer than 30 seconds. The server and the ESP32 both enforce this.
- **Stop** always works, even on a paused share link, and doesn't count towards any rate limit.

These help, but they don't replace the rules above. You're responsible for how you use Shocky.
