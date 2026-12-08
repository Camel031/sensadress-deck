# SensaDress smart dressing deck

SensaDress（智慧敷料）is a design proposal for a transparent smart dressing for diabetic foot ulcers. Every 10 minutes the dressing logs wound pH and the temperature difference between the wound and the ankle. It releases the antiseptic PHMB in two ways, a base dose in the foam and an extra dose that dissolves only when the wound turns alkaline. All electronics sit in a reusable ankle module, so the disposable part has no chip or battery.

This repo contains the final presentation for Introduction to Biomedical Engineering (NTNU, Fall 2026, Group 1): a 30-slide web deck and an interactive demo. The slides are in Traditional Chinese. SensaDress is a paper design. No prototype has been built or tested, and the validation plan on the later slides describes future work.

![Cover slide: SensaDress smart dressing, with a concept image of the layered dressing on a foot and the ankle module](docs/images/cover.jpg)

![Slide 17: exploded cross-section of the four dressing layers, the 1 cm² sensor strip and the ankle module](docs/images/cross-section.jpg)

## What is in it

- `index.html`: the deck. Arrow keys or the on-screen buttons move between slides, and the slide number stays in the URL so a link opens on that slide.
- `demo.html`: the interactive demo opened from slide 19, with three tabs. `#anim` animates how the dressing senses and releases the drug, `#phone` shows the app's traffic-light alerts, and `#struct` is a 3D view of the layers.
- `assets/orig_media/`: photos and figures used on the slides.

Each slide with outside facts lists its sources at the bottom (for example the EN 13726 and ISO 10993 standards and the NXP NHS3152 datasheet).

## Viewing it

Clone the repo and open `index.html` in a recent desktop browser. It runs straight from the file, without a build step or a server. The deck is laid out for a 16:9 screen.

## Design in brief

- Sensing: a 1 cm² strip faces the wound bed through an opening in the silicone mesh. The strip has a polyaniline (PANI) pH electrode with an Ag/AgCl reference and one NTC thermistor. A second NTC in the ankle module gives the reference temperature.
- Alerts: the app compares each reading with a baseline taken after every strip change, so it watches relative change rather than absolute values. A red alert needs both ΔpH ≥ +0.4 and a relative temperature rise of at least 2.2 °C, each held for 6 hours.
- Drug release: 0.5% PHMB in the foam acts on contact. PHMB microparticles coated with Eudragit S100 sit on the silicone mesh and dissolve only above about pH 7, and a rise in pH is a common sign of infection in a chronic wound.
- Electronics: an NXP NHS3152 NFC chip and a CR2032 cell live in the ankle module and connect through a five-pin magnetic connector, so the module can be reused across dressings.

## Credits

Group 1: 黃以謙 (Yi-Cian Huang), 古岷富, 張郁晨, 黃祺祐, 陳昱安, 蔡心承. The design and slide content are the group's work. Yi-Cian Huang built this web version of the deck and the demo.

## License

The code (HTML, CSS and JavaScript) is under the MIT License in [LICENSE](LICENSE). The slide text and the group's own diagrams are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credited to the group above. Product photos and figures from other sources in `assets/orig_media/` belong to their owners and are not covered by either license; they are included only to illustrate the comparison slides, with the sources cited on each slide.
