# Framer Exporter Core

A production-grade framework for exporting and analyzing Framer websites.

## Features

- **Crawler**: Anti-bot bypass, headless Puppeteer management
- **Extractor**: Asset discovery, image optimization, URL rewriting
- **Analyzer**: Performance metrics, bottleneck identification
- **Packager**: ZIP file generation with integrity validation
- **Validator**: Quality checks, hidden content detection
- **Dashboard**: HTML report generation

## Installation

```bash
npm install
```

## Usage

```bash
node src/cli.js <framer-url>
```

## CLI Options

- `--output <path>` - Output directory (default: `./exports`)
- `--quality <level>` - Image quality 0-100 (default: 85)
- `--concurrent <n>` - Concurrent downloads (default: 4)
- `--timeout <ms>` - Request timeout (default: 30000)

## Architecture

```
src/
├── cli.js              - CLI entry point
├── analyzer/           - Performance analysis
├── crawler/            - Website downloading
├── extractor/          - Asset extraction
├── packager/           - ZIP builder
├── dashboard/          - Report generation
└── validator/          - Quality validation
```

## Development

```bash
npm test
npm run lint
npm run build
```

## License

MIT
