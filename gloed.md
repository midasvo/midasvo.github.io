---
layout: page
title: Gloed
permalink: /gloed/
description: "Control Home Assistant lights from Android. Choose a mood from Quick Settings or put a favourite lamp on your home screen. Dutch interface, Android 8 and up."
image: /assets/images/gloed/og.png
image_width: 1200
image_height: 630
---

Gloed is a little Android app I made for the lights at home. If you already have your lamps in Home Assistant, you can use it too. The interface is in Dutch.

[Download the APK](https://github.com/midasvo/gloed/releases/latest){: .cta .cta-primary } [Source on GitHub](https://github.com/midasvo/gloed){: .cta .cta-secondary }
{: .home-cta }

<figure>
  <div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:3%">
    <img src="/assets/images/gloed/home.png" width="400" height="889" style="width:100%;height:auto;border-radius:4% / 2%" alt="Thuis shows the reading light at 80 percent and five other lights switched off">
    <img src="/assets/images/gloed/film.png" width="400" height="889" style="width:100%;height:auto;border-radius:4% / 2%" alt="Film is set to dim the lights by the sofa and the reading chair to 15 percent">
  </div>
  <figcaption>Tap a lamp to switch it. Tap Film and you can see exactly which lights will dim before you confirm. These are demo lights.</figcaption>
</figure>

## Getting started

You'll need Android 8 or newer. You can play with the lamp on the first screen without connecting anything. To use your own lights, tap **Home Assistant koppelen**, enter the HTTPS address of your Home Assistant server and sign in through your browser. The GitHub address in the login prompt identifies Gloed. Your password goes to Home Assistant.

Open **Lampen indelen** to put your favourite lamps at the top. Call the light by the sofa whatever you like. Everyone else keeps their own names, even if you share a Home Assistant login on two phones.

## From the sofa

You can put Gloed next to the torch in Android's Quick Settings. Pull down twice, edit the tiles and drag Gloed into place. Tap the sun to choose **Gezellig** for warm light, **Film** for a dimmer room, **Helder** for full brightness or **Alles uit** to switch lights off. You can change the selection before you apply it.

For a single lamp, add the lamp widget to your home screen. The widget shows when it last saw the lamp. Open Gloed for live updates.

## Updates

I publish signed APKs on [GitHub Releases](https://github.com/midasvo/gloed/releases). For automatic update checks, add `https://github.com/midasvo/gloed` in [Obtainium](https://github.com/ImranR98/Obtainium) and leave prereleases off. If you've tried the beta, stable installs alongside it. You'll need to sign in and set up your favourites again.

[Why I built Gloed](/blog/gloed) · [Report a problem](https://github.com/midasvo/gloed/issues)
