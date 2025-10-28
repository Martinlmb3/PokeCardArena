# Fly.io Deployment Guide for PokeCardArena

This document summarizes the complete deployment process of the PokeCardArena Laravel + Inertia + React application on Fly.io with Supabase PostgreSQL database.

## Deployment Summary

- **App Name**: pokecardarena-polished-grass-1409
- **Live URL**: https://pokecardarena-polished-grass-1409.fly.dev/
- **Region**: Ashburn, Virginia (US) - `iad`
- **Database**: Supabase PostgreSQL (External)
- **Deployment Date**: October 28, 2025

## Prerequisites

Before deploying, ensure you have:
- A Fly.io account
- A Supabase project with PostgreSQL database
- Git repository with your Laravel project
- PHP 8.2+, Node.js, and Composer installed locally

## Step-by-Step Deployment Process

### 1. Install Fly CLI

On Windows, run in PowerShell (as Administrator):
```powershell
iwr https://fly.io/install.ps1 -useb | iex
```

Verify installation:
```bash
flyctl version
```

### 2. Authenticate with Fly.io

```bash
flyctl auth login
```

This opens a browser window for authentication.

### 3. Configure Supabase Database

#### Create Supabase Project
1. Go to https://supabase.com
2. Create a new project named "PokeCardArena"
3. Note down the database credentials from Project Settings → Database

#### Your Supabase Configuration
```env
DB_CONNECTION=pgsql
DB_HOST=db.muwmnjaiojudykupjrti.supabase.co
DB_PORT=5432
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=PokeCardArena
```

#### Test Local Connection
Update your local `.env` file with Supabase credentials and run:
```bash
php artisan config:clear
php artisan migrate
```

### 4. Launch Fly.io Application

```bash
flyctl launch --name pokecardarena --no-deploy --region iad
```

This command:
- Creates a new Fly.io app
- Auto-detects Laravel framework
- Generates `fly.toml` configuration
- Creates Fly deployment files in `.fly/` directory
- Installs `fly-apps/dockerfile-laravel` package

**Important**: Use `--no-deploy` flag to configure environment variables before first deployment.

### 5. Configure Environment Secrets

Set your Supabase database credentials as Fly secrets:
```bash
flyctl secrets set \
  DB_CONNECTION=pgsql \
  DB_HOST=db.muwmnjaiojudykupjrti.supabase.co \
  DB_PORT=5432 \
  DB_DATABASE=postgres \
  DB_USERNAME=postgres \
  DB_PASSWORD=PokeCardArena \
  --app pokecardarena-polished-grass-1409
```

The `APP_KEY` is automatically set during launch from your local `.env` file.

### 6. Fix PSR-4 Autoloading Issues

**Problem**: Model files with lowercase names don't comply with PSR-4 standard.

**Solution**: Rename model files to match class names:
```bash
git mv app/Models/pokemon.php app/Models/Pokemon.php
git mv app/Models/pokemaster.php app/Models/Pokemaster.php
git mv app/Models/pokedex.php app/Models/Pokedex.php
```

Commit the changes:
```bash
git add -A
git commit -m "Fix: Rename model files to match PSR-4 autoloading standard"
```

### 7. Deploy to Fly.io

```bash
flyctl deploy --app pokecardarena-polished-grass-1409
```

This will:
1. Build Docker image with PHP 8.2, Apache, Node.js
2. Install Composer dependencies
3. Install npm dependencies
4. Build Vite assets (`npm run build`)
5. Run database migrations on Supabase
6. Deploy to Fly.io infrastructure
7. Start the application

### 8. Verify Deployment

Your app should be accessible at:
```
https://pokecardarena-polished-grass-1409.fly.dev/
```

Monitor deployment:
```
https://fly.io/apps/pokecardarena-polished-grass-1409/monitoring
```

## Key Files Created

### fly.toml
Main Fly.io configuration file defining app settings, environment, and services.

### .fly/
Directory containing:
- PHP-FPM configuration
- Nginx configuration
- Supervisor configuration
- Deployment scripts

### .dockerignore
Specifies files to exclude from Docker build.

## Deployment Architecture

```
┌─────────────────────────────────────┐
│   Fly.io (pokecardarena-polished)   │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  Laravel 12 + Inertia        │  │
│  │  React Frontend (Vite)       │  │
│  │  PHP 8.2 + Apache            │  │
│  └──────────────────────────────┘  │
│                                     │
│  Environment:                       │
│  - 1GB RAM                         │
│  - shared-cpu-1x                   │
│  - Region: iad (Ashburn, VA)       │
└─────────────┬───────────────────────┘
              │
              │ PostgreSQL Connection
              ▼
┌─────────────────────────────────────┐
│        Supabase PostgreSQL          │
│                                     │
│  Host: db.muwmnjaiojudykupjrti.    │
│        supabase.co                  │
│  Database: postgres                 │
│  Port: 5432                        │
└─────────────────────────────────────┘
```

## Environment Configuration

### Critical Environment Variables

| Variable | Value | Description |
|----------|-------|-------------|
| `APP_ENV` | `production` | Laravel environment |
| `APP_KEY` | `base64:...` | Laravel encryption key |
| `APP_DEBUG` | `false` | Debug mode (false in production) |
| `DB_CONNECTION` | `pgsql` | Database driver |
| `DB_HOST` | `db.muwmnjaiojudykupjrti.supabase.co` | Supabase host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_DATABASE` | `postgres` | Database name |
| `DB_USERNAME` | `postgres` | Database user |
| `DB_PASSWORD` | `PokeCardArena` | Database password |
| `SESSION_DRIVER` | `database` | Session storage |
| `QUEUE_CONNECTION` | `database` | Queue driver |
| `CACHE_STORE` | `database` | Cache driver |

## Common Commands

### View Logs
```bash
flyctl logs --app pokecardarena-polished-grass-1409
```

### SSH into Container
```bash
flyctl ssh console --app pokecardarena-polished-grass-1409
```

### Scale Application
```bash
flyctl scale count 2 --app pokecardarena-polished-grass-1409
```

### Update Secrets
```bash
flyctl secrets set KEY=VALUE --app pokecardarena-polished-grass-1409
```

### Restart Application
```bash
flyctl apps restart pokecardarena-polished-grass-1409
```

### Check Status
```bash
flyctl status --app pokecardarena-polished-grass-1409
```

## Troubleshooting

### Issue 1: Class Not Found Errors

**Error**: `ERROR: Pokemaster class not found!`

**Cause**: Model filenames don't match class names (PSR-4 violation)

**Solution**: Rename files to match class names exactly:
- `pokemon.php` → `Pokemon.php`
- `pokemaster.php` → `Pokemaster.php`
- `pokedex.php` → `Pokedex.php`

### Issue 2: Database Connection Failed

**Error**: `SQLSTATE[08006] could not translate host name`

**Cause**: Incorrect Supabase credentials or host

**Solution**: Verify credentials in Supabase dashboard and update secrets:
```bash
flyctl secrets set DB_HOST=<correct-host> --app pokecardarena-polished-grass-1409
```

### Issue 3: Assets Not Loading

**Error**: Mixed content warnings or 404 on assets

**Cause**: Missing `APP_URL` configuration

**Solution**: Add to `app/Providers/AppServiceProvider.php`:
```php
if ($this->app->environment('production')) {
    \Illuminate\Support\Facades\URL::forceScheme('https');
}
```

### Issue 4: Build Timeout

**Error**: Build exceeds time limit

**Solution**: Fly.io builds use Depot for faster builds. If timeout occurs:
- Reduce node_modules by removing unused packages
- Use `.dockerignore` to exclude unnecessary files
- Consider splitting build into stages

## Cost Estimation

### Fly.io Free Tier
- **Trial**: $5 one-time credit
- **Hobby Plan**: $5/month + usage

### Resources Used
- **App**: shared-cpu-1x, 1GB RAM (~$3-5/month)
- **Database**: Supabase free tier (external)

**Total Estimated Cost**: $3-5/month (after trial credit)

## Database Management

### Run Migrations
Migrations run automatically on deployment. To run manually:
```bash
flyctl ssh console --app pokecardarena-polished-grass-1409
php artisan migrate
```

### Access Supabase Data
1. Go to https://supabase.com
2. Select your project
3. Navigate to Table Editor or SQL Editor
4. View/edit data directly

### Backup Database
Use Supabase's built-in backup features:
1. Project Settings → Database → Backups
2. Or export via SQL:
```bash
flyctl proxy 5432 --app pokecardarena-polished-grass-1409-db
pg_dump -h localhost -U postgres postgres > backup.sql
```

## CI/CD Integration (Optional)

### GitHub Actions Workflow

Create `.github/workflows/fly-deploy.yml`:
```yaml
name: Deploy to Fly.io

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

Generate deploy token:
```bash
flyctl tokens create deploy -x 999999h
```

Add `FLY_API_TOKEN` to GitHub repository secrets.

## Maintenance

### Regular Updates
```bash
# Update dependencies
composer update
npm update

# Rebuild assets
npm run build

# Deploy
flyctl deploy --app pokecardarena-polished-grass-1409
```

### Monitor Performance
- Visit: https://fly.io/apps/pokecardarena-polished-grass-1409/monitoring
- Check metrics: CPU, Memory, Network
- Review logs for errors

### Scale as Needed
```bash
# Increase memory
flyctl scale memory 2048 --app pokecardarena-polished-grass-1409

# Add more instances
flyctl scale count 3 --app pokecardarena-polished-grass-1409
```

## Additional Resources

- **Fly.io Laravel Docs**: https://fly.io/docs/laravel/
- **Fly.io CLI Reference**: https://fly.io/docs/flyctl/
- **Supabase Docs**: https://supabase.com/docs
- **Laravel Deployment**: https://laravel.com/docs/deployment

## Support

For issues with:
- **Fly.io**: https://community.fly.io/
- **Supabase**: https://github.com/supabase/supabase/discussions
- **Laravel**: https://laravel.com/support

---

**Deployment Date**: October 28, 2025
**Deployed By**: Claude Code Assistant
**Version**: 1.0.0
