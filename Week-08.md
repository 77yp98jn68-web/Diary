# Week 08
### 24.11.2026-02.12.2026

##  Goals for this week

- first Html screens
- collecting ideas 
 

##  Process

What did we do?

This week our task was to build an HTML screen from our Münster app that someone can actually use. We didn't want a static picture. The goal was for people to tap through the start of the app the way they would on their phone.


**From Figma to HTML**

We started with our first Figma concept, the "blueprint" style with a dashed outline of the tower and the labels "Blatt 01" and "Blatt 02". We turned these two screens into a simple HTML page, with buttons that switch between the screens. We kept the code deliberately simple, so we can add the real features step by step later.

**Making it a real web app**

For now we decided on a mobile-only layout, since visitors will use the app on their phones while climbing the tower. On a laptop it's shown at phone width in the middle of the screen, so the design looks the same everywhere.

**New design iteration: "Der Turm erzählt"**

In the meantime our design moved on to a bolder audioguide look: big headlines, a yellow card with a tower silhouette and rounded info cards. We built the two new screens ("Der Turm erzählt" and "Bevor du losgehst") in HTML as well. The "Tour vorladen" checkbox can already be ticked, because offline use inside the tower is important to us.

**Bringing it to life**

Next we wanted the screens to feel less static, but without making them complicated. We added:

- content that fades in one element after another
- the tower growing up from the ground when the screen opens
- the height counting up to 161.53 m
- a pulsing dot next to "Audioguide" as a subtle "live" signal
- buttons that react when you tap them
- the four master builders shown as round initials (HP, UE, BE, AB)

**Next steps**
Fill in the missing info (duration, number of steps), build the actual tour screen behind "Aufstieg starten", and connect the audio for the four master builders.
