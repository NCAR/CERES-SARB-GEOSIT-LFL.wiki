# GEOSIT Workflow Guide

This project builds aerosol optics and mixed AOD outputs from GEOSIT 3-hourly data, then plots them. The scripts support both local paths (under `$HOME/Data`) and production paths (under `/CERES/sarb/dfillmor`).

## Directory layout

- **Local (default)**
  - Input GEOSIT: `$HOME/Data/GEOSIT/YYYY/MM/GEOS.it.asm.aer_inst_3hr_glo_L288x180_v24.GEOS5294.<SPECIES>_<BAND>.YYYY-MM-DDTHH00.V01.nc4`
  - Optics: `$HOME/Data/Optics/MERRA2/optics_*.nc`, bands files in the same tree
  - Outputs (species_optics): `$HOME/Data/GEOSIT/...` (subsampled L288x180_v24 per-species files)
  - Plots (default): `$HOME/Plots`
- **Production (`--ceres`)**
  - Input GEOSIT: `/CERES_prd/GMAO/GEOSIT/...`
  - Optics/bands: `/CERES/sarb/dfillmor/Optics/...`
  - Outputs (species_optics): `/CERES/sarb/dfillmor/GEOSIT_alpha_4/...`
  - Mix input/output (external_mix): `/CERES/sarb/dfillmor/GEOSIT_alpha_4/...`

## species_optics.py

Processes GEOSIT aerosol fields into per-species optical properties and AOD at a given band.

Usage:

```bash
python species_optics.py \
  --species SO4 \
  --band sw01 \
  --start 2010-01-01T00 \
  --end 2010-01-01T00
```

Key options:
- `--species` Species code (e.g., SU/SO4, OCPHO/OCPHI, BCPHO/BCPHI, SS, DU, NI). NI is hard-wired to the first size bin; SS/DU need `--size_bin`.
- `--size_bin` Size bin (001–005) for SS/DU (ignored for others).
- `--band` Band ID, e.g., sw01, lw01.
- `--start`, `--end` Datetime range (YYYY-MM-DDTHH) at 3-hour steps.
- `--datadir` Top data dir (default `$HOME/Data`).
- `--outdir` Output base (default `/CERES/sarb/dfillmor/`; falls back to `$HOME/Data/Output` if missing).
- `--file_pattern` GEOSIT pattern (default `GEOSIT/2010/01/GEOS.it.asm...`).
- `--aerosol` Aerosol YAML (default `aerosol.yaml`).
- `--ceres` Switch to production paths and `aerosol_ceres.yaml`.
- Logging: `--logfile`, `--debug`.

Outputs:
- Per-species subsampled files: `...L288x180_v24.GEOS5294.<SPECIES>_<BAND>.YYYY-MM-DDTHH00.V01.nc4` in the chosen data dir.
- Interpolated optics files alongside the optics input (`*_interp.nc`).

Helper script (all bands, all species):

```bash
./run_species_optics.sh --start 2010-01-01T00 --end 2010-01-01T21
./run_species_optics.sh --ceres --bands sw01,lw01
```

Flags:
- `--bands` Comma list or `all` (default all sw01–sw14, lw01–lw12).
- Extra args are passed through to `species_optics.py`.
- SS/DU are run for bins 001–005; NI is fixed to the first bin.

## external_mix.py

Sums per-species AOD into a total AER file for each band/time.

Usage:

```bash
python external_mix.py \
  --band sw01 \
  --start 2010-01-01T00 \
  --end 2010-01-01T21
```

Key options:
- `--band` Band ID, e.g., sw01.
- `--start`, `--end` Datetime range (YYYY-MM-DDTHH) at 3-hour steps.
- `--datadir` Base dir (default `$HOME/Data`).
- `--file_pattern` Pattern under datadir (`GEOSIT/...GEOS5294.*_band.YYYY-MM-DDTHH00.V01.nc4`).
- `--species` List to include; defaults to all actual file species (SO4, OCPHOBIC, OCPHILIC, BCPHOBIC, BCPHILIC, NO3AN1, SS001-005, DU001-005). Aliases: SU→SO4, OCPHO→OCPHOBIC, OCPHI→OCPHILIC, BCPHO→BCPHOBIC, BCPHI→BCPHILIC, NI→NO3AN1.
- `--ceres` Switch base to `/CERES/sarb/dfillmor/` and pattern `GEOSIT_alpha_4/...`.
- Logging: `--logfile`, `--debug`.

Behavior:
- Skips any `_AER_` files; sums only per-species files.
- Warns and skips times with no matching files.
- Writes `AER_<BAND>` file replacing `*_<` with `AER_` in the pattern.

Helper script (all bands, optional cleanup):

```bash
./run_external_mix.sh --start 2010-01-01T00 --end 2010-01-01T21
./run_external_mix.sh --ceres --bands sw01,lw01 --no-clean
```

Flags:
- `--bands` Comma list or `all` (default all sw01–sw14, lw01–lw12).
- `--no-clean` Skip deleting preexisting `AER_<BAND>` files; by default they are removed before mixing.
- Extra args are passed through to `external_mix.py`.

## Plotting (plot_geosit.py)

Plots a single species or total AER file with auto levels capped at 1.0 using 0.05 steps and extra fine low-end levels. Coastlines are enabled but skipped if resources are unavailable.

Usage:

```bash
python plot_geosit.py --species SO4 --band sw01 --datetime 2010-01-01T00
python plot_geosit.py --species AER --band sw01 --datetime 2010-01-01T00 --ceres
```

Key options:
- `--species` Species code (AER for total or per-species code).
- `--band` Band ID, e.g., sw01.
- `--datetime` Single time (YYYY-MM-DDTHH).
- `--datadir` Base data dir (default `$HOME/Data`), `--ceres` switches to `/CERES/sarb/dfillmor/GEOSIT_alpha_4`.
- `--outdir` Plot output dir (default `$HOME/Plots`; falls back to `./Plots` if unwritable).
- Logging: `--logfile`, `--debug`.

Output:
- PNG/PDF written to the chosen outdir, named `<SPECIES>_<BAND>_<YYYYMMDDTHH>`.

## Notes and tips

- If your home cache dirs are read-only, set `MPLCONFIGDIR` and `CARTOPY_USER_BACKGROUNDS`/`CARTOPY_DATA_DIR` to writable locations (the script defaults to `/tmp` for these).
- NI uses the first size bin by design; SS/DU require `--size_bin` in species_optics.
- external_mix will not fail the whole run when a timestep is missing species files; it logs and continues.
