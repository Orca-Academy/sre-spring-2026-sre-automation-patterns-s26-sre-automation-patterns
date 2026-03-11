# Simple Website Application

This is a lightweight, customizable static website served by nginx. No authentication required.

## Features

- Simple HTML page served via nginx
- Fully customizable via ConfigMap
- No database or backend dependencies
- Lightweight resource usage (32Mi RAM, 50m CPU)
- Health check endpoint at `/health`

## Customization

The website can be customized using the following ConfigMap parameters in `env-college-tour-app`:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `greeting.message` | Main heading text | "Hello Developer!" |
| `page.description` | Description text below heading | "Welcome to our website" |
| `background.color` | Page background color (CSS color) | "#2ECC71" or "blue" |
| `environment.name` | Environment label displayed | "DEV", "TEST", "PROD" |
| `app.version` | Application version displayed | "1.0.0" |

## Environment-Specific Configurations

### Dev (Green)
- **Greeting**: "Hello Developer!"
- **Background**: #2ECC71 (Green)
- **Environment**: DEV

### Test (Orange)
- **Greeting**: "Hello Tester!"
- **Background**: #F39C12 (Orange)
- **Environment**: TEST

### Acceptance (Purple)
- **Greeting**: "Hello Acceptance Team!"
- **Background**: #9B59B6 (Purple)
- **Environment**: ACCEPTANCE

### Production (Red)
- **Greeting**: "Hello Production!"
- **Background**: #E74C3C (Red)
- **Environment**: PRODUCTION

## How to Update

To change the content, simply edit the ConfigMap in the appropriate overlay:

```bash
# For dev environment
deployments/overlays/dev/college-tour-app/configmap.yaml

# For test environment
deployments/overlays/test/college-tour-app/configmap.yaml

# etc.
```

ArgoCD will automatically detect the changes and redeploy the application with the new configuration.

## Routes

Each environment is accessible via:
- `college-tour-dev1.apps.ofocp.nl`
- `college-tour-dev2.apps.ofocp.nl`
- `college-tour-dev10.apps.ofocp.nl`

(Routes are dynamically configured via ApplicationSet)

## Architecture

1. **Init Container**: Generates the HTML page from ConfigMap parameters
2. **Nginx Container**: Serves the generated static HTML
3. **No Auth**: The website is publicly accessible, no authentication required
4. **No Database**: Completely stateless, no database dependency

