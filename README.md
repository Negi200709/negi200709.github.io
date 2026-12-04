### Notes from the onboarding queue

I'm Negi. Most days I wire identity checks into signup flows with FaceOnLive, then read the cases that come back odd.

| What it handles for me | What I still check by hand |
|---|---|
| Selfie plus ID document, matched and checked | Very old documents |
| Passport, national ID, driver licence, residence permit | Glare or cropped document photos |
| Liveness, so a photo of a photo or a screen replay is rejected | Poor lighting |
| Face match between selfie and document portrait | Identical twins |
| AML, PEP and sanctions screening during onboarding | Anything the score leaves unclear |

The left column runs through the API or SDK in web and mobile apps. The right column is why manual review stays in the loop, and I would not remove it. Most of my notes here are about edge cases: what failed, what I retried, and what I asked the user to reshoot.

Tool I use daily: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=Negi200709)