# Photocrawler Cloud

Collective intelligence for photo culling. Photocrawler Cloud pools the decisions of many photographers to continually improve the AI behind the Photocrawler desktop app. Built on AWS.

> **Status:** early design. Nothing here is deployed yet, and everything below describes intent, not finished features.

## What it does

Photocrawler is a desktop app that helps photographers cull and organize their libraries. It suggests the best take among similar shots, finds duplicates, and corrects rotation and flips.

Every time photographers choose one frame over another, or undo a bad rotation, they show what good judgment looks like. Today that knowledge stays on each person's computer. Photocrawler Cloud brings it together, from photographers who opt in, and feeds what it learns back into the desktop app. Each contributor's choices help improve the suggestions everyone gets.

Users of the desktop app choose their own AI provider, so what the community teaches has to carry over from one provider to another. That is a central design goal of this project.

It is for photographers who have outgrown their phone but don't run a studio.

## Planned features

- **Photographers vs. the model:** where photographers' picks agree with the model's, where they differ, and what the model should learn from it
- **Rotation and flip accuracy:** how often automatic corrections are right across the community, with every fix feeding back in
- **Shared learning:** opted-in decisions continually improve suggestions for everyone
- **Knowledge by subject:** what makes a keeper differs between a bird in flight and a city skyline, so learning is organized by subject
- **Community:** built around subject matter such as adventure sports, landscapes, cityscapes, birding, and wildlife
- **Best-of galleries:** photos that contributors choose to publish
- **Contributor stats:** backlog cleared, streaks, keeper rate over time, and storage reclaimed from duplicates

## Privacy by design

Everything is opt-in. Photocrawler Cloud never receives your photos unless you choose to publish them. The AI provider you pick for the desktop app is separate, and its own terms cover anything the app sends to it.

| Data | Sent to Photocrawler Cloud? |
| --- | --- |
| Photos | Never, except best-of photos you publish |
| People's names | Never |
| Private or hidden tags | Never |
| Picks and correction results | Opt-in |
| Subject matter | Separate opt-in |
| Camera settings | Separate opt-in |
| Location | Separate opt-in |

You can take part anonymously, or create an identity and link it to your social profiles.

## Repository scope

This repository covers the cloud components only. The Photocrawler desktop app is not open source.

## License

Copyright © 2026 Shane Kenyon. All rights reserved. This code is public for reference only. No license is granted to use, modify, or distribute it.
