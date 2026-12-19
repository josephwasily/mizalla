# Mizalla insurance finder

A demo website that helps people see which insurance they need first, based on age, job, family, loans, income and budget, and compare plans side by side. It covers Egypt (EGP) and Jordan (JOD).

**The insurers and prices are invented.** Nothing here is a real offer.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## Change it

Everything is in `index.html`:

- `INS` lists the demo insurers. Replace it with real insurer prices.
- `JOBS` lists the jobs and their risk levels.
- `needs()` holds the rules that rank each type of cover and set the sample prices.

## Not included yet

- Real prices from insurers
- The AI adviser and AI price lookup, which need a server to keep the AI key private
- An Arabic version
