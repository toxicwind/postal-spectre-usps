# postal-spectre-usps

USPS automation presort normalization, permit indicia classification, and spatial
layout ingestion engine. Takes raw OCR text streams from scanned direct-mail
pieces and normalizes them into a typed dossier: presort endorsement lines,
permit indicia, recipient address plates, campaign-finance disclaimers, and
Gutenberg spatial layout zones.

Zero dependencies. Runs on Bun 1.4+ and Node 18+.

## Install

```bash
bun install   # or: npm install
```

No runtime dependencies are installed — the package is intentionally
dependency-free.

## Usage

```js
import { DirectMailParser } from "postal-spectre-usps";

// Presort endorsement header
const presort = DirectMailParser.parsePresortLine(
  "12345678 T0042 P0017 **AUTO** SCH 5-DIGIT 80234"
);
console.log(presort.toJSON());
// { sequenceId: "12345678", trayNumber: "0042", packageNumber: "0017",
//   rateMarking: "AUTO", sortLevel: "SCH 5-DIGIT", destinationZip: "80234", ... }

// Permit indicia
const permit = DirectMailParser.parsePermitIndicia(
  "PRSRT STD\nU.S. POSTAGE PAID\nDENVER CO\nPERMIT NO. 1234"
);
console.log(permit.mailClass); // "USPS MARKETING MAIL"

// Full OCR stream -> typed dossier
const dossier = DirectMailParser.ingestMailer(ocrText, { spatialTokens, canvasDims: [1800, 1200] });
console.log(JSON.stringify(dossier.toJSON(), null, 2));
```

### API

| Export | Description |
|---|---|
| `DirectMailParser` | Static extractor: `parsePresortLine`, `parsePermitIndicia`, `parseAddressPlate`, `parseDisclaimer`, `normalizeLayout`, `ingestMailer` |
| `USPSPresortLine` | Automation presort endorsement line (sequence/tray/package/rate/sort-level/ZIP, carrier-route detection) |
| `PostalPermitIndicia` | Permit number, post-office city/state, mail class, non-profit validation |
| `AddressPlate` | Recipient name, endorsement line, street/city/state, ZIP+4 (`fullZip`) |
| `CampaignDisclaimer` | Sponsor, registered agent, candidate authorization |
| `PostalSpectreDossier` | Normalized multi-dimensional representation of one mail artifact |
| `MailClass` | `USPS MARKETING MAIL`, `NON-PROFIT ORG`, `FIRST-CLASS MAIL`, `PRSRT STD`, `UNKNOWN` |
| `LayoutZone` | Gutenberg spatial quadrants: top-left anchor, top-right permit, center affect, bottom-left disclaimer, bottom-right action |

Type definitions ship alongside the sources (`src/index.d.ts`,
`src/core/postal-indicium.d.ts`).

## Test

```bash
bun test          # 11 tests
node --test tests/*.test.mjs   # same suite under Node
```

## Status

- 11/11 tests pass under both `bun test` and `node --test` (2026-09-30).
- Coverage: 100% lines, 95.45% functions on `src/core/postal-indicium.mjs`.
- Private repo: internal utility, no external API surface.

## License

MIT
