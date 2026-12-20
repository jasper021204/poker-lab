# Poker Lab

Free browser-based NLHE simulator and completed-hand review tool.

[Open Poker Lab](https://jasper021204.github.io/poker-lab/)

## V0.5: independent postflop review bridge

- The existing nine-seat simulator, manual/automatic VPIP, local history, and experimental river CFR remain available.
- For newly completed hands, eligible heads-up street-start snapshots can be copied from the GTO laboratory. Pot and effective stack are normalized to actual big blinds. Multiway, side-pot, all-in and incomplete scenarios are excluded.
- Open the original [WASM Postflop](https://wasm-postflop.pages.dev/) in a separate tab and manually enter the copied parameters, choose both ranges, bet sizes and rake. VPIP is context only, not a solved range. No automatic result import, external table connection or automatic transmission of hand data.
- Existing histories without street-start snapshots cannot be reconstructed reliably by this version.

## Upstream engine and licensing

[WASM Postflop](https://github.com/b-inary/wasm-postflop) and [postflop-solver](https://github.com/b-inary/postflop-solver) are Wataru Inariba's AGPL-3.0-or-later projects. The Rust engine uses discounted CFR. Upstream development was suspended in October 2023. Poker Lab's MIT-licensed code links to the separately hosted upstream app; it does not bundle, modify or redistribute its engine. A future bundled distribution must separately address AGPL corresponding-source and license obligations.

## Performance and validation

Upstream README reports a Windows Ryzen 7 3700X / Chrome 108 benchmark: at 6 threads, target exploitability 0.5% took 33.4 s (32-bit mode) or 42.2 s (16-bit mode), using 1.25 GB or 660 MB respectively. At target 0.1%, the reported bet frequency, equity and EV were close to PioSOLVER and GTO+ in that benchmark. These are upstream results, not independent tests or iPhone measurements.

The local capability check reports WebAssembly, Worker and cross-origin isolation availability for Poker Lab only. The external app must be checked separately. On a phone, try small trees, single-thread mode if available, and compression if available. Start with river, then turn, then flop. Verify achieved exploitability and ranges in the actual solve. Do not equate a requested target with achieved accuracy.

Local JavaScript syntax and snapshot tests cover heads-up position, BB normalization, board truncation, and exclusion of unfinished/multiway/side-pot/incomplete/all-in scenarios. Actual Safari execution, external solver availability, deployment, speed, memory, and independent numerical validation are not yet verified. This release is a review bridge, not a locally integrated WebAssembly binary or a complete multiway/all-street GTO engine.

Use only for simulations and completed-hand review, or environments explicitly permitting assistance. No fees or paid API required by Poker Lab.
