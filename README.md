# PathFinder | Safety-Aware Navigation

A geospatial navigation prototype developed during MadHacks 2025 that explores incorporating historical incident data into route planning and geographic visualization.

## Overview

PathFinder combines interactive mapping, historical incident analysis, and spatial data processing to explore how contextual information could support more informed navigation decisions.

## Features

- Interactive map interface using Google Maps
- Historical incident visualization
- Python-based data collection and preprocessing
- Geospatial data integration
- Route planning interface
- React-based frontend

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, HTML, CSS |
| Mapping | Google Maps APIs |
| Data Processing | Python, Jupyter Notebook |
| Data Collection | Web scraping, CSV, JSON |
| Development | Git, GitHub, npm |

## Project Highlights

- Original project dataset contained 600 processed incident records.
- Integrated geographic data into an interactive mapping interface.
- Collaborated in a hackathon development environment.
- Removed hardcoded API credentials and implemented environment-based configuration.
- Verified that the sanitized React application builds successfully.

## Getting Started

Navigate into the application directory:

```bash
cd saferoute
npm ci
```

Copy `.env.example` to `.env.local` and configure your own appropriately restricted Google Maps browser API key.

```bash
npm start
```

The Python notebooks require separate server-side credentials configured through the `GOOGLE_MAPS_SERVER_API_KEY` environment variable.

## Current Limitations

This is a historical hackathon prototype, not a production navigation or personal safety service.

The public portfolio version excludes the original incident records and historical API credentials. Its dataset template is intentionally empty. Live mapping functionality requires additional configuration and testing.

Legacy dependencies have known security vulnerabilities and require modernization before production deployment.

## Credits

Developed collaboratively at MadHacks 2025 by Fatma Azzab and her hackathon teammates.

## Author

Fatma Azzab  
University of Wisconsin–Madison  
Information Science | Computer Science Certificate

GitHub: https://github.com/cakey23