The PDM-to-PCM convertion is performed via a Delta-Sigma demodulation, using a series of digital filters.

1. Downsampling and noise removal: CIC
2. Compensate the gain: FIR
3. Remove DC-offset: IIR

For more information, I would recommend you to check those articles:
- [A Beginner's Guide To Cascaded Integrator-Comb (CIC) Filters](https://www.dsprelated.com/showarticle/1337.php)
- [AMD CIC Compiler v4.0 LogiCore PG140](https://docs.amd.com/r/en-US/pg140-cic-compiler/Introduction)
- [PDM Microphones and Sigma-Delta A/D Conversion](https://tomverbeure.github.io/2020/10/04/PDM-Microphones-and-Sigma-Delta-Conversion.html)
- [PDM2PCM IP Cast](https://www.cast-inc.com/interfaces/audio/pdm2pcm)
- [AN150420: MEMS microphones electrical implementation, Infineon](https://www.infineon.com/gated/infineon-an150420-mems-microphones-electrical-implementation-applicationnotes_ae317b2a-767e-49ba-9e0b-5517bb66ed14)