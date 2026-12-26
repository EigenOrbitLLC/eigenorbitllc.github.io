# EigenOrbit LLC on GitHub: open research data and code

EigenOrbit LLC is an independent games and software company in Texas. This page lists the research we have published on GitHub: https://github.com/EigenOrbitLLC/research

The work is AI-assisted, and none of it has been peer reviewed. Run the commands from the top folder of the repository.

## KIC 4649469: Planet candidate

A star that gets about 1 percent dimmer every 4.57 days. We found it with our own search, studied this one star down to Kepler’s raw pixels, and as far as we know were the first to put it forward as a planet candidate. Adam Betka’s automated survey had logged the signal earlier and put it on hold. It is not confirmed.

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

## Who to cite

The researcher behind this work is Aaron Kaphle, EigenOrbit LLC. For KIC 4649469, please also cite Adam Betka's survey, which logged the signal before we did.

## Which EigenOrbit is this?

More than one company uses the name. This is EigenOrbit LLC, the games and software company in Texas, https://eigenorbit.ai/. It is not affiliated with the others.
