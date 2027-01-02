# EigenOrbit LLC on GitHub: open research data and code

Research by Aaron Kaphle and EigenOrbit LLC, an independent software company in Texas. Find the data behind each note, run the checks and cite the version you used. [Open the repository](https://github.com/EigenOrbitLLC/research).

The work is AI-assisted, and none of it has been peer reviewed. Run the commands from the top folder of the repository.

## Three Kepler eclipsing-binary candidates

We followed up earlier signals near KIC 11191453, KIC 11862160 and KIC 9016742. All three remain candidates. With Python and NumPy, run check_results.py beside the five tables to reproduce the selected statistics.

[Read the study](https://eigenorbit.ai/research/kepler-three-candidates/) · [Data and code](https://github.com/EigenOrbitLLC/research/blob/main/kepler-three-candidates/README.md) · [Archive on Zenodo](https://doi.org/10.5281/zenodo.25705750) · [Watch the film](https://eigenorbit.ai/research/kepler-three-candidates/watch/)

## KIC 4649469: Planet candidate

The light dips by about 1 percent every 4.57 days. Adam Betka’s automated survey logged this signal and left its source unresolved. Our own search found it independently. We examined Kepler’s raw pixels and proposed KIC 4649469 as a planet candidate on 22 December 2026. As far as we know, we were the first to trace the signal to this star and the first to put it forward as a planet candidate. The 25 December follow-up places the dip at the catalog position. Two stars contribute light there. The object’s mass is unknown. [25 December update](https://doi.org/10.5281/zenodo.25622458).

- Needs Python, NumPy, Astropy and two public Kepler files
- Data and code: https://github.com/EigenOrbitLLC/research/blob/main/kic-4649469/README.md
- Note: https://eigenorbit.ai/research/kic-4649469/
- Archived copy: https://doi.org/10.5281/zenodo.25512036
- Cite: Kaphle, A., & EigenOrbit LLC (2026). KIC 4649469: A transiting planet candidate with a 4.575-day period. Zenodo. https://doi.org/10.5281/zenodo.25512036

## KIC 5879104: Binary-star candidate

Two uneven eclipses, 8.49 days apart, that repeat every 39.794 days. The best fit is two stars on a stretched orbit.

- Check it: `python kic-5879104/reproduce.py`
- Needs Python and NumPy, a few seconds
- Data and code: https://github.com/EigenOrbitLLC/research/blob/main/kic-5879104/README.md
- Note: https://eigenorbit.ai/research/kic-5879104/
- Archived copy: https://doi.org/10.5281/zenodo.25443579
- Cite: Kaphle, A., & EigenOrbit LLC (2026). KIC 5879104: An eccentric eclipsing-binary candidate with a 39.794-day period. Zenodo. https://doi.org/10.5281/zenodo.25443579

## No three in line: 638 new OEIS terms

Count the ways to put dots on a grid so that no three lie on one line. We extend eight sequences in the Online Encyclopedia of Integer Sequences. Its editors have not reviewed the terms yet.

- Check it: `python evidence/verify_all.py`
- Needs Python only, about a minute
- Data and code: https://github.com/EigenOrbitLLC/research/blob/main/oeis/README.md
- Note: https://eigenorbit.ai/research/oeis-no-three-in-line/
- Cite: Kaphle, A., & EigenOrbit LLC (2026). 638 new terms for eight no-three-in-line sequences in the OEIS. EigenOrbit Research. https://github.com/EigenOrbitLLC/research/blob/main/oeis/README.md

## Wormhole crossing time: Correction and Lean proof

A 2026 physics paper by Mehulić and Prokopec has a slip in its crossing-time formulas. We give the corrected formulas. The paper’s conclusions do not change.

- Check it: `python wormhole-traversal-time/check_traversal_time.py`
- Needs Python only, a few seconds
- Data and code: https://github.com/EigenOrbitLLC/research/blob/main/wormhole-traversal-time/README.md
- Note: https://eigenorbit.ai/research/wormhole-traversal-time/
- Cite: Kaphle, A., & EigenOrbit LLC (2026). A note on the traversal-time formulas in Mehulić–Prokopec, Phys. Rev. D 114, 105012 (2026). EigenOrbit Research. https://github.com/EigenOrbitLLC/research/blob/main/wormhole-traversal-time/README.md

## KIC 6432385: Inconclusive

A very faint possible dip every 35.19 days. We tested it again and could not confirm it. The numbers are there for anyone who wants to try.

- Needs Python, NumPy, Astropy and two public Kepler files
- Data and code: https://github.com/EigenOrbitLLC/research/blob/main/kic-6432385/README.md
- Note: https://eigenorbit.ai/research/kic-6432385/
- Cite: Kaphle, A., & EigenOrbit LLC (2026). KIC 6432385: an inconclusive follow-up. EigenOrbit Research. https://github.com/EigenOrbitLLC/research/blob/main/kic-6432385/README.md

## Juneli · जुनेली

Type a Nepali sentence and hear a computer voice read it aloud. The 62 MB model also runs offline on an ordinary processor. Inside Juneli shows how the network turns the text into sound.

[Try Juneli](https://juneli.eigenorbit.ai/) · [नेपाली](https://juneli.eigenorbit.ai/ne/) · [Model and evaluation](https://eigenorbit.ai/software/nepali-voice/) · [Offline model](https://github.com/EigenOrbitLLC/nepali-voice) · [Inside Juneli](https://eigenorbit.ai/software/inside-juneli/) · [Demo code](https://github.com/EigenOrbitLLC/inside-juneli)

## Who to cite

The researcher behind this work is Aaron Kaphle, EigenOrbit LLC. For KIC 4649469, please also cite Adam Betka's survey, which logged the signal before we did.

- **Three Kepler candidates** · Kaphle, A., & EigenOrbit LLC (2026). Photometric follow-up of three eclipsing-binary candidates in Kepler data. Version 1.0.0. https://doi.org/10.5281/zenodo.25705750
- **Juneli model** · Kaphle, A., & EigenOrbit LLC (2026). Juneli: a small Nepali voice. Version 1.0.2. https://doi.org/10.5281/zenodo.25626391
- **Juneli paper** · Kaphle, A. (2026). A Small Open Nepali Voice for Ordinary Processors. EigenOrbit LLC. https://eigenorbit.ai/software/nepali-voice/nepali-voice.pdf

## Which EigenOrbit is this?

More than one company uses the name. This is EigenOrbit LLC, the games and software company in Texas, https://eigenorbit.ai/. It is not affiliated with the others.
