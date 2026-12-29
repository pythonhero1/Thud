# Thud

A concept website for a made-up building and renovation company, by [Oderinde Stephen](https://oderindestephen.com). The first screen is a brick wall. Knock it down to see who's cooking behind it.

[Live site](https://thud-alpha.vercel.app) · [Case study and walkthrough](https://thud-alpha.vercel.app/case-study/)

![Knock here painted on a brick wall, with a hole showing a person behind it](docs/wall.jpg)

## What to try

- **Knock here:** click any brick to knock it out, or press the button to bring down the whole wall. Another button puts it back.
- **What all the noise is for:** scroll through nine weeks of building work, each stage sliding in over the last.
- **Dust forecast:** pick a job to see the dust, the price and when the kettle comes back.
- **Near enough isn't level:** a giant spirit level settles as you scroll, and so does the room.

| Mid-knock | Nine weeks | Dust forecast | Phone |
| --- | --- | --- | --- |
| ![Bricks falling in front of a family](docs/falling.jpg) | ![Six stages of building work side by side](docs/weeks.jpg) | ![A chart of dust by week](docs/dust.jpg) | <img src="docs/phone.jpg" alt="The wall on a phone" width="160"> |

## How it works

- Plain HTML and CSS, with no build step. The wall, the weeks, the forecast and the spirit level use no JavaScript.
- Each brick is a checkbox showing its own slice of one wall picture. "Put the wall back" is a form reset button.
- The bricks are out of the way of keyboards and screen readers, which get the single button instead.
- Browsers without scroll timelines show the weeks one under another.
- The enquiry form is a demo and sends nothing.
- Checked from 320 to 1920 pixels wide, with no problems found by axe.
- Motion switches off for people who ask for less of it.

## Run it

Open `index.html` in a browser. To put it online, deploy the folder as it is, with no framework or build command.

## Credits

Photos from [Pexels](https://www.pexels.com). The wall is assembled from bricks in one of them. The people shown are models. Fonts: Gasoek One and Instrument Sans, both under the SIL Open Font License. Thud is not a real business, and its prices and timings are made up.
