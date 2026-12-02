# FrankenStocks — Tasks

- [x] 1. Write build plan and spec (requirements, design, tasks)
- [x] 2. Scaffold repo: README, MIT LICENSE, .kiro/ at root
- [x] 3. Implement the Terminal shell (header, screen, command line, palette)
  - _Requirements: 1.1, 1.2, 1.3_
- [x] 4. Implement P100 index with market snapshot + LAST EDITION fallback
  - _Requirements: 2.1, 2.2, 2.3_
- [x] 5. Implement quote pages P201–P203 (Coinbase stats, % change)
  - _Requirements: 3.1, 3.2, 3.3_
- [x] 6. Implement ASK composer behind a replaceable interface
  - _Requirements: 4.1, 4.2, 4.3_
- [x] 7. Implement P300 attestations (eth_call attestationCount, fallback = 4)
  - _Requirements: 5.1, 5.2, 5.3_
- [x] 8. Command parser hardening: unknown command → PAGE NOT FOUND
  - _Requirements: 6.2_
- [x] 9. Visual verification: screenshots of P100, P201, P300 (online + offline)
  - _Requirements: 6.1_
- [x] 10. Kiro CLI pass: regenerate/refine parser + data layer from this spec,
        keep session artefacts in .kiro/
- [ ] 11. Swap ASK composer for an LLM-backed implementation (same interface)
  - _Requirements: 4.3_
- [ ] 12. Publish: public GitHub repo + GitHub Pages live URL
- [ ] 13. Demo video (< 3 min, YouTube) and Devpost submission (Frankenstein)
