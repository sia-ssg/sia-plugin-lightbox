# Image Lightbox

A plugin for [Sia](https://github.com/sia-ssg/sia) static site generator.

## Installation

```bash
npm install sia-plugin-lightbox
```

## Usage

Add the plugin to your site's `_config.yml`:

```yaml
plugins:
  enabled: true
  config:
    sia-plugin-lightbox:
      enabled: true
      outputPath: output.json
```

## Configuration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| enabled | boolean | true | Enable or disable the plugin |
| outputPath | string | output.json | Path for generated output |

## Features

- [ ] Add your plugin features here

## Development

```bash
# Clone the repository
git clone <repository-url>
cd sia-plugin-lightbox

# Install dependencies
npm install

# Test the plugin
npm test
```

## License

MIT

## Author

Terry Moore II
