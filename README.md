# 2027 year workbook

![Cover of the 2027 year workbook: the title, a Begin button, and a wheel of the year around a woodcut-style sunrise over ploughed fields](docs/cover.png)

A one-page workbook that helps you look back at 2026 and plan 2027 in about one hour.

You answer twelve short sections: reflection first, then goals. Your answers become a dated plan for the year, with up to three goals, a weekly rhythm, a year tracker and monthly check-ins.

The page is one HTML file. It needs no account, installation, or build step.
You can also give this to any agent and ask them to get it up and running.

## Start

1. Download `index.html`.
2. Open it in a current browser.
3. Select **Begin**, or select **See a finished example** to look at a complete plan first.

To put it online, serve `index.html` from any static host, such as GitHub Pages.

## The twelve sections

| Part | Section | Minutes |
| --- | --- | ---: |
| Look back | 1. Where you are now | 3 |
| | 2. What matters most to you | 5 |
| | 3. Three things that went well | 5 |
| | 4. One hard thing, seen from outside | 4 |
| | 5. What to put down | 2 |
| | 6. Eight areas of your life | 4 |
| Plan the year | 7. An ordinary Tuesday in December | 3 |
| | 8. Choose your goals | 7 |
| | 9. Make each goal a weekly action | 6 |
| | 10. Plan for the obstacle | 7 |
| | 11. Check that it fits | 3 |
| | 12. Make it last | 5 |
| **Total** | | **54** |

Each section has a short explanation, its source and examples. The times are a budget. They have not been measured with real users.

## What you get

- Up to three goals, each with a weekly action, a time, a place and a smallest version that still counts
- An if–then plan for the most likely obstacle to each goal
- A check of the planned hours against a difficult week, and of goals that compete with each other
- A plan for the first twelve weeks and for each quarter
- A weekly tracker for the year
- Twelve monthly check-ins, on the last Sunday of each month
- A message you can copy and send to one person who will follow your progress

## Saving and privacy

In a normal browser, your answers stay in that browser's `localStorage`, under the key `year-workbook-2027`. They are not sent anywhere. If you clear your browser data, you delete your answers.

The page loads its fonts from Google Fonts. It contains no analytics and no tracking.

## Two ways to run it

The workbook was first made as an artifact, and some features use services that exist only there.

| Feature | As an artifact | As a file or website |
| --- | --- | --- |
| Saving | Private to each person, on all their devices | In one browser only |
| Copy the plan as text | Yes | Yes |
| Calendar file (`.ics`) | Yes | Not yet |
| Printable plan (`.html`) | Yes | Not yet |

## How it works

`index.html` contains the styles, the content and the code. It uses plain JavaScript and no framework.

| Part of the script | What it holds |
| --- | --- |
| `AREAS`, `VALS`, `START`, `KINDS` | Life areas, values, starter goals and types of obstacle |
| `EX` | The example person, Ana, who is not real |
| `SRC` | The list of sources |
| `SEC` | The twelve sections: text, time and form fields |
| `planHTML`, `tracker`, `icsFile` | The finished plan, the tracker and the calendar file |
| `wheel`, `scene`, `areas` | The drawings, made as SVG in code |

The page follows the light or dark setting of your system and works on phones.

### Use it for another year

This version is made for 2027. The constant `Y` sets the year, but some dates and sentences are fixed in the code. To change the year, search the file for `2026`, `2027` and `Date.UTC(Y`.

## The research

Each section uses a method that has studies behind it. Most of the effects are small to medium. Nobody has tested this exact combination.

Main sources:

- **Actions before results.** Williamson and colleagues, 2022. [doi:10.1080/1750984X.2022.2116723](https://doi.org/10.1080/1750984X.2022.2116723)
- **Start something instead of stopping something.** Oscarsson and colleagues, 2020. [doi:10.1371/journal.pone.0234097](https://doi.org/10.1371/journal.pone.0234097)
- **Check your progress.** Harkin and colleagues, 2016. [doi:10.1037/bul0000025](https://doi.org/10.1037/bul0000025)
- **Values before problems.** Critcher, Dunning and Armor, 2010. [doi:10.1177/0146167210369557](https://doi.org/10.1177/0146167210369557)
- **Obstacle and if–then plan.** Wang, Wang and Gai, 2021. [doi:10.3389/fpsyg.2021.565202](https://doi.org/10.3389/fpsyg.2021.565202)
- **Return after a missed session.** Milkman and colleagues, 2021. [doi:10.1038/s41586-021-04128-4](https://doi.org/10.1038/s41586-021-04128-4)
- **Time to form a habit.** Singh and colleagues, 2024. [doi:10.3390/healthcare12232488](https://doi.org/10.3390/healthcare12232488)

One result limits what this workbook can promise. In a 2026 trial, one-time resolution exercises made no clear difference over twelve months ([doi:10.1371/journal.pone.0356164](https://doi.org/10.1371/journal.pone.0356164)). This is why the plan includes monthly check-ins.

The Sources page in the workbook gives the full list and shows which sources were checked, mostly through PubMed abstracts.

## Health note

Section 1 includes a short wellbeing questionnaire. It is not a diagnosis, and this workbook is not medical advice. If you feel unsafe or are thinking about ending your life, call or text 988 in the United States, or call your local emergency number.

## Credits and licence

- **WHO-5 Well-Being Index:** World Health Organization, 2024, [CC BY-NC-SA 3.0 IGO](https://creativecommons.org/licenses/by-nc-sa/3.0/igo/). This licence does not allow commercial use.
- **Satisfaction With Life Scale:** Ed Diener, Robert Emmons, Randy Larsen and Sharon Griffin, 1985.
- **Fonts:** Instrument Serif, EB Garamond and JetBrains Mono, from Google Fonts.

No licence has been chosen for the rest of this project yet. Until a `LICENSE` file is added, normal copyright applies.

Made with love by Jordan Parker
