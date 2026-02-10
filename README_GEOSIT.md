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

## Species and size bins

Each species maps to one or more size bins in the optics lookup tables and corresponding GEOS-IT mixing ratio fields:

| Species | Code | Optics file | Radius bins | GEOS-IT variables | Output labels |
|---------|------|-------------|-------------|-------------------|---------------|
| Sulfate | SU | `optics_SU.v1_3.nc` | 2 (0.157, 0.599 µm) | `SO4` | `SO4` (bin 1), `SO4002` (bin 2) |
| Nitrate | NI | `optics_NI.v2_5.nc` | 3 (0.156, 2.10, 6.86 µm) | `NO3AN1`, `NO3AN2`, `NO3AN3` | `NO3AN1`, `NO3AN2`, `NO3AN3` |
| Sea Salt | SS | `optics_SS.v3_3.nc` | 5 | `SS001`–`SS005` | `SS001`–`SS005` |
| Dust | DU | `optics_DU.v14_2.nc` | 5 | `DU001`–`DU005` | `DU001`–`DU005` |
| Black Carbon (hydrophobic) | BCPHO | `optics_BC.v1_3.nc` | 1 | `BCPHOBIC` | `BCPHOBIC` |
| Black Carbon (hydrophilic) | BCPHI | `optics_BC.v1_3.nc` | 1 | `BCPHILIC` | `BCPHILIC` |
| Organic Carbon (hydrophobic) | OCPHO | `optics_OC.v1_3.nc` | 1 | `OCPHOBIC` | `OCPHOBIC` |
| Organic Carbon (hydrophilic) | OCPHI | `optics_OC.v1_3.nc` | 1 | `OCPHILIC` | `OCPHILIC` |

Note: Sulfate uses a single GEOS-IT field (`SO4`) for both optics bins. Bin 1 output keeps the default `SO4` label; bin 2 is labeled `SO4002` to distinguish it.

## species_optics.py

Processes GEOSIT aerosol fields into per-species optical properties and AOD at a given band.

Usage:

```bash
python species_optics.py \
  --species SU \
  --size_bin 001 \
  --band sw01 \
  --start 2010-01-01T00 \
  --end 2010-01-01T00
```

Key options:
- `--species` Species code (SU, OCPHO, OCPHI, BCPHO, BCPHI, SS, DU, NI).
- `--size_bin` Size bin index: SS/DU use 001–005, NI uses 001–003, SU uses 001–002. Default `001`.
- `--band` Band ID, e.g., sw01, lw01.
- `--start`, `--end` Datetime range (YYYY-MM-DDTHH) at 3-hour steps.
- `--datadir` Top data dir (default `$HOME/Data`).
- `--outdir` Output base (default `/CERES/sarb/dfillmor/`; falls back to `$HOME/Data/Output` if missing).
- `--file_pattern` GEOSIT pattern (default `GEOSIT/YYYY/MM/GEOS.it.asm...`).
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
- SS/DU are run for bins 001–005; NI for bins 001–003; SU for bins 001–002; BC/OC have no bins.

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
- `--species` List to include; defaults to all species: SO4, SO4002, OCPHOBIC, OCPHILIC, BCPHOBIC, BCPHILIC, NO3AN1–3, SS001–005, DU001–005.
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

Plots a single species or total AER file with auto levels capped at 1.0 using 0.05 steps and extra fine low-end levels. Coastlines are enabled but skipped if resources are unavailable. PNG output at 720 DPI.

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
- PNG (720 DPI) and PDF written to the chosen outdir, named `<SPECIES>_<BAND>_<YYYYMMDDTHH>`.

## Difference plots (plot_diff.py)

Computes and plots the difference in Extinction Column Optical Depth between two species/runs. Uses a symmetric RdBu_r (red-white-blue) colormap centered on zero.

Usage:

```bash
python plot_diff.py --species_a SO4 --species_b SO4002 --band sw05 --datetime 2008-07-01T00
python plot_diff.py --species_a NO3AN_ALL --species_b NO3AN1 --band sw05 --datetime 2008-07-01T00
```

Key options:
- `--species_a`, `--species_b` Species labels for the two files to difference (A minus B).
- `--band` Band ID.
- `--datetime` Single time (YYYY-MM-DDTHH).
- `--datadir`, `--outdir`, `--ceres` Same as plot_geosit.py.

Output:
- PNG (720 DPI) and PDF named `<SPECIES_A>_minus_<SPECIES_B>_<BAND>_<YYYYMMDDTHH>`.

## Notes and tips

- If your home cache dirs are read-only, set `MPLCONFIGDIR` and `CARTOPY_USER_BACKGROUNDS`/`CARTOPY_DATA_DIR` to writable locations (the script defaults to `/tmp` for these).
- external_mix will not fail the whole run when a timestep is missing species files; it logs and continues.

## Related GEOS-ESM repositories

The aerosol optics lookup tables used by this pipeline are generated and hosted by upstream GEOS-ESM projects:

- **[GEOS-ESM/GEOSmie](https://github.com/GEOS-ESM/GEOSmie)** — Generates the aerosol optics lookup tables (`optics_SU.v1_3.nc`, `optics_DU.v14_2.nc`, etc.) from Mie calculations for the GOCART2G aerosol module. The output files are hosted at the [NCCS AerosolOptics portal](https://portal.nccs.nasa.gov/datashare/iesa/aerosol/AerosolOptics/).
- **[GEOS-ESM/GOCART](https://github.com/GEOS-ESM/GOCART)** — The GOCART aerosol model (Fortran) that produces the aerosol mixing ratio fields (SO4, DU, SS, BC, OC, NI) consumed by this pipeline.
- **[GEOS-ESM/AeroApps](https://github.com/GEOS-ESM/AeroApps)** — Aerosol applications for mission support and atmospheric radiative transfer (primarily Fortran).
