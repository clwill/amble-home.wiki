amble-home is built and tested for **amaran** lights. Every amaran light proven so far speaks the same Bluetooth mesh and the same light commands, on current fixture firmware too, so what matters is not the model but **what the light can do**.

**Aputure lights** (and the SGC tubes) pair in the amaran app as well and share many of the same commands, so they may work, and two do: the Accent B7c and the MC. Two are reported not to, the MT Pro and the MC Pro. The rest are untested and nothing is promised for them; if you run one, a report either way is welcome.

The full model-by-model table is [docs/fixtures.md](https://github.com/clwill/amble-home/blob/main/docs/fixtures.md) in the repository, generated from the amaran app's own fixture tables (94 fixtures at the time of writing).

## What amble-home maps

| From the app | In Home Assistant |
|---|---|
| On/off | on/off |
| Intensity | brightness |
| CCT (color temperature) | color temperature, within the fixture's own range |
| HSI (hue, saturation, intensity) | color, on fixtures that have it |
| Green/magenta | a number from −10 (magenta) to +10 (green), on fixtures that have it |
| the light's current state | read back and shown, about every 15 seconds |

**Brightness in whole percents.** Some fixtures keep tenths of a percent and some keep only whole percents and drop the rest; nothing in the app's tables says which. The box finds out from the fixture's own reply the first time you change its brightness, and from then on sends that fixture the whole percent Home Assistant's slider shows, so 15 % stays 15 % (from 1.1.2; before that it could spring back to 14). It learns this again after each restart, and fixtures that keep fractions are sent exactly what you asked for.

**Not mapped**, on purpose: effects (fire, lightning, paparazzi and the rest), presets, gels, xy color, per-pixel or partition control on tubes and bars, and anything motorized. Those stay in the amaran app; Home Assistant scenes cover the looks you want to recall. A pixel light is driven as one color.

## Tested

These fixtures have been driven from Home Assistant through amble-home with their state read back.

| Model | Family | What was verified |
|---|---|---|
| amaran 100x | bi-color (CCT), COB light | reported by a user on 1.1.5: imported through the account door, then on/off, brightness from 1 to 100 % and CCT from 2700 to 6500 K, each read back from the light |
| amaran 100d (two units) | single color | in the author's studio daily from 2026-10-27 to 2026-11-22 |
| amaran 150c | color (HSI) | in the author's studio daily from 2026-10-27 to 2026-11-16 |
| amaran Ace 25c | color (HSI) | in the author's studio daily since 2026-10-27 |
| Aputure Accent B7c | color (HSI), screw-in bulb | in the author's studio since 2026-11-04: paired in the amaran app after the studio was live, imported through the account door with Refresh on the running box, then driven from Home Assistant through a range of colors and intensities |
| amaran Halo 60x, Halo 100x | bi-color (CCT), COB light | in the author's studio since 2026-11-22: imported through the account door on the running box, then on/off, brightness from 1 to 100 % and CCT from 2700 to 6500 K, each read back from the light |
| amaran T2c | color (HSI), tube | in the author's studio daily since 2026-10-27 |
| amaran T4c (two units) | color (HSI), tube | in the author's studio daily since 2026-10-27 |
| amaran P60c | color (HSI), panel | the bench fixture: on/off, brightness, CCT, color, green/magenta, status read-back |
| amaran Ray 60c | color (HSI), COB light | in the author's studio since 2026-11-16: paired in the amaran app, imported through the account door on the running box, then on/off, brightness from 1 to 100 %, CCT from 2300 to 10000 K and color, each read back from the light |
| Aputure MC | color (HSI), mini light | reported by a user on 1.1.5: imported through the account door, then on/off, brightness from 1 to 100 %, CCT from 3200 to 6500 K and color, each read back from the light |
| amaran Verge Max | bi-color (CCT), panel | imported through the account door; on/off, brightness and CCT read back |

## Should work

Any **amaran** light in the app's tables with the same capability flags as a tested one. Across the amaran range the protocol has not changed per model; only the flags do. That covers the COB lights (the 60/100/200/300 d, x, c and S series, Halo, Ray), the panels, the tubes (T series), the LED mats (F series) and the mini lights. The repository table lists each one as *Expected*, with what it maps.

## Aputure lights: may work, not promised

The amaran app also pairs Aputure's own lights (Light Storm, Electro Storm, Nova, INFINIBAR, INFINIMAT, STORM, the MC and MT minis) and the SGC tubes, and the box imports whatever the app holds. They are outside what the project is built and tested for. The repository table lists them as *Untested*: the app's tables give them the same capability flags as a tested light, and nobody has driven one.

What is known so far:

- **Works:** the Accent B7c (in the author's studio) and the MC (a user's report). Both are in the Tested table above.
- **Needs the experimental option:** the MC Pro. It shows up in Home Assistant but ignores a box that sends from its own mesh address; it obeys only the amaran app's address. From 1.2.0 the Edit page has an option for exactly this, **Send as the amaran app**, under *Advanced (experimental)* ([[Importing]] explains it). With it on, an MC Pro on the author's bench took on/off, brightness and color from Home Assistant and read back correctly, with the amaran app still working beside it ([issue 22](https://github.com/clwill/amble-home/issues/22)). If you are choosing a light, the amaran Ace 25c does the same job without the option.
- **Reported not working:** the MT Pro (a mini pixel tube), by a user's report on [issue 18](https://github.com/clwill/amble-home/issues/18). It behaves as the MC Pro does, so the same option is the thing to try. Nobody has reported an MT Pro with it yet; if you try, please say how it went.
- **Why these two.** The box deliberately uses a mesh address of its own, so that it and the amaran app never get in each other's way, and nearly every light accepts that. These two accept commands from the app's address only. It is not the Bluetooth module: both show *BLE firmware 1.69* on *BLE hardware 2.0* in the amaran app's firmware screen, and so does an amaran P60c that works without the option.

A handful of models have no capability entry in the app's table (*Unknown* in the repository table, 14 at the time of writing). For those the box falls back to on/off and brightness.

**If you run a light that is not in the Tested table, please say so** on an [issue](https://github.com/clwill/amble-home/issues): the model, what you drove from Home Assistant, and what read back. It moves the row to Tested.

## Lights the box cannot drive

This section is research, not test results. It comes from Aputure's and amaran's own documentation; nothing here has been tried.

- **Lights without a Sidus Mesh radio.** Aputure's support pages say Sidus Link controls "all Aputure and amaran lights since the release of the LS 300dII" (2019). Lights older than that generation carry no Bluetooth mesh at all, only a 2.4 GHz remote or nothing: the first-generation Light Storm 120d, 120t and 300d, the amaran AL-series panels (AL-528, AL-H198, AL-M9, AL-MX, AL-MW, Tri-8 and the like), and the HR672 family. They cannot be paired in the amaran app, so they cannot be imported, so amble-home cannot see them. There is no workaround.
- **The Sidus Link Bridge** (discontinued) is a Wi-Fi to mesh gateway for the Sidus Link app, not a light; amble-home neither needs it nor talks to it.
- **Lights paired only in Sidus Link.** amble-home reads your mesh from the **amaran** app's account or database. amaran says every Sidus Mesh light pairs with the amaran app and that an existing Sidus Link setup can be brought across; do that first, then import. Features that exist only in Sidus Link (motorized yokes, electronic mounts) are not mapped either way.
- **Lights not on your mesh.** A light the app shows but that is powered off, switched to a different Bluetooth mode, or paired to another account's mesh is imported but shown as never heard. Check the light's own Bluetooth setting (Sidus BT on) and that it answers in the app.

## Sources for the research section

- Aputure help: [Sidus Link Control & Updating](https://help.aputure.com/en/general-help/sidus-link-control)
- amaran help: [amaran mobile app FAQs](https://help.amarancreators.com/en/amaran-mobile-app/faqs)
