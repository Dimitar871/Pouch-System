# PauchSystem - Pouch Packaging Solutions

Professional packaging line options showcasing three different approaches to automated pouch packaging systems.

## Overview

This website presents three comprehensive solutions for pouch packaging operations:

1. **Solution 1: Basic Conveyor System** - Cost-effective traditional approach
2. **Solution 2: Robotic Integration** - High-automation with robotic arms
3. **Solution 3: Modular Hybrid System** - Best of both worlds with phased scaling

## Features

- Detailed system specifications and cost estimates
- Interactive comparison matrix
- Phase-by-phase implementation guides
- Equipment specifications and recommendations
- Professional design with gradient themes

## Local Development

### Prerequisites
- Node.js 18.x or higher
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start the development server
npm start
```

The application will be available at `http://localhost:3000`

## Deployment on Render

This application is configured for easy deployment on Render:

1. Push your code to a Git repository (GitHub, GitLab, or Bitbucket)
2. Connect your repository to Render
3. Render will automatically detect the `render.yaml` configuration
4. The app will be deployed as a static web service

### Manual Deployment Steps

1. Go to [Render Dashboard](https://dashboard.render.com/)
2. Click "New +" and select "Web Service"
3. Connect your repository
4. Render will automatically use the settings from `render.yaml`
5. Click "Create Web Service"

The build and start commands are already configured in `package.json` and `render.yaml`.

## Technology Stack

- Pure HTML5 with embedded CSS
- No JavaScript frameworks required
- Responsive design using CSS Grid and Flexbox
- Static file serving with `serve` package

## Project Structure

```
PauchSystem/
├── index.html                      # Main landing page with overview
├── solution1_conveyor_system.html  # Conveyor-based solution details
├── solution2_robotic_system.html   # Robotic integration solution
├── solution3_hybrid_system.html    # Modular hybrid approach
├── package.json                    # Node.js dependencies and scripts
├── render.yaml                     # Render deployment configuration
├── .gitignore                      # Git ignore rules
└── README.md                       # This file
```

## License

ISC

## Contact

For questions or support, please contact the project maintainers.
