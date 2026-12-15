# PIC Documentation

Modern documentation for PIC (Port d'Informació Científica) computing infrastructure, built with MkDocs and Material theme.

## Quick Start

### Installation

```bash
pip install -r requirements.txt
```

### Development

Serve locally with live reload:

```bash
mkdocs serve
```

Access at http://127.0.0.1:8000

### Build

Generate static site:

```bash
mkdocs build
```

Output is in the `site/` directory.

## Structure

```
picdocs/
├── mkdocs.yml              # MkDocs configuration
├── docs/
│   ├── index.md            # Home page
│   ├── getting-started/    # Getting started guides
│   ├── services/           # Service documentation
│   │   ├── user-interfaces/
│   │   ├── distributed-computing/
│   │   ├── storage/
│   │   └── other/
│   ├── tutorials/          # Hands-on tutorials
│   └── experiments/        # Experiment-specific docs
├── requirements.txt        # Python dependencies
└── README.md               # This file
```

## Deployment

Build the site and deploy to your web server:

```bash
mkdocs build
rsync -avz site/ user@server:/var/www/docs/
```

Or use MkDocs GitHub/GitLab Pages integration:

```bash
mkdocs gh-deploy
```

## Contributing

1. Edit markdown files in `docs/`
2. Test locally with `mkdocs serve`
3. Submit changes via GitLab merge request

## License

Internal PIC documentation.
