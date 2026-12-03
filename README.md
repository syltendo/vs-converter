# VS. System Converter

A browser-only tool that builds NES 2.0 images from selected Nintendo VS. System MAME ROM sets.

The converter matches each required ROM component by its SHA-1 digest, assembles PRG and CHR data in the MAME driver's load order, and writes the mapper, VS console, RAM, mirroring, and PPU fields into a NES 2.0 header. It does not include or distribute game ROMs. The selected ZIP is processed locally in the browser and is not uploaded.

## Run locally

Open `index.html` through a local web server or serve the repository with GitHub Pages. The page loads JSZip 3.10.1 from jsDelivr to read ZIP archives.

## Publish with GitHub Pages

The included GitHub Actions workflow deploys the repository root. In the repository settings, choose **Pages → Build and deployment → Source → GitHub Actions**. After that, pushes to `main` deploy automatically.

## Profiles

Profiles are currently embedded in `index.html`. Each profile contains the MAME set name, ordered component SHA-1 digests and sizes, mapper, mirroring, RAM sizes, and VS PPU type. Add a profile only after confirming its ROM region order against MAME source and validating the resulting image in an emulator.

The output header does not emulate mapper-specific protection, coin/DIP behavior, controller wiring, or other arcade hardware. A structurally valid image may still be incompatible with a given emulator or FPGA core.

## License

No source-code license has been selected yet. This does not affect the rights to game ROMs, trademarks, or other third-party content.
