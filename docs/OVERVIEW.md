# MS-CoreML - Overview

Repo owner: ajMobileConsulting (Lou, Digital Done 4 You). Last updated 2026-12-05 by Claude.

## Status

Reference. Upstream commits end 2025-11-06 ("extra sample"). No commits by Lou.

Lou (2026-12-04) asked to keep old and practice repos, not archive them: "some projects we can finish and polish together for iOS review when needed". If this one is picked up, the same iOS standards as the active apps apply (tests, zero warnings, HIG, App Review rules).

## What it is

Smart Media Analyzer: a SwiftUI app that classifies photos (MobileNetV2) and text sentiment (NLTagger / Core ML) using two local Swift packages. This repo is a fork of `sharapovm479/CoreML` (code by Muzaffar Sharapov).

| Question | Answer |
|---|---|
| Who it's for | Reference for Lou (a fork of someone else's project). |
| Why it exists | Productivity / learning: a second Core ML example to compare with LiquidVision-YL. |
| Tech | SwiftUI, async/await, Core ML, NaturalLanguage, SPM packages, XCTest (from the README). |
| Services / data | None. Models run on the device. |
| Where it runs live | Nowhere. |

## File map

| Path | What |
|---|---|
| `CoreMLSmarMediaAnalyzer/` | App target |
| `Packages/` | ImageClassifierKit + SentimentClassifierKit |
| `CoreMLSmarMediaAnalyzerTests/, ...UITests/` | Tests |
| `README.md` | The author's step-by-step project doc |

## More

- [ROADMAP.md](ROADMAP.md) - what is next (no active work)
