# Worked example: Moon Tide v1.0.0

This case illustrates the workflow. The game and test counts are specific to this project.

## Product slice

The cat chef cooks and sells a dish during the day, gathers ingredients and defends a harbor at night, banks the ingredients, and advances through three days. The web game uses Three.js and JavaScript. The iPhone app bundles it offline in a WKWebView, with SwiftUI for the surrounding app interface and persistent save data.

## Observable checks

| User action | Expected result |
| --- | --- |
| Select scallop and seaweed, cook, sell | The recipe is discovered and the balance increases by 9 coins |
| Gather food at night and deposit it | The bag empties and the warehouse and night quota increase |
| Close and reopen the app after a daytime checkpoint | Progress, recipes, and equipment remain available |
| Lose during the night and retry | The night's unbanked loot rolls back; daytime upgrades remain |

## Evidence

- The iOS release source passed 23 Node.js rule tests. The separately published web demo contains an earlier 17-test suite; both suites cover the core cooking and night loop.
- Five deliberately planted faults caused the relevant tests to fail: lost warehouse deposit, bell without day progression, broken combo damage, stuck lantern equipment, and retained loot on retry.
- Playwright completed the three-day browser campaign.
- iPhone 17 Pro and 17 Pro Max simulator UI checks covered cooking, sale, equipment, night transition, pause, achievements, and save restoration. Physical iPhone thermal behavior, performance, and haptics were not verified.
- iOS 1.0.0 build 1 was submitted to Apple review on December 20, 2026. Submission is distinct from approval and public release.

The playable web version and its tests are published separately at [Yu-0312/moontide-game](https://github.com/Yu-0312/moontide-game).
