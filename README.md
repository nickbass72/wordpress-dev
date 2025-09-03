# WordPress Docker Development Environment

A containerized WordPress development environment using Mutagen Compose with MariaDB database and real-time file synchronization.

## Prerequisites

- Docker installed on your system
- Mutagen Compose - Required

### Installing Mutagen Compose

#### macOS using Homebrew
```shell
brew install mutagen-io/mutagen/mutagen-compose
```
#### Windows
Download and install from [Mutagen Compose releases](https://github.com/mutagen-io/mutagen/releases)

#### Linux
```shell
curl -L https://github.com/mutagen-io/mutagen-compose/releases/latest/download/mutagen-compose_linux_amd64.tar.gz | tar -xz
sudo mv mutagen-compose /usr/local/bin/
```

Verify installation:
```shell
mutagen-compose version
```

## Getting Started

### 1. Clone and Setup

1. Clone this repository to your local machine
2. Navigate to the project directory

### 2. Environment Configuration

1. Copy the environment template:
```bash
cp .env.dist .env
```
2. Edit the .env file to customize your settings:
```dotenv
   APP_NAME=your-project-name
   HTTP_PORT=8080

   DB_NAME=wordpress
   DB_USER=wordpress
   DB_PASSWORD=your-secure-password
   DB_ROOT_PASSWORD=your-root-password
   DB_PORT=3306
```
### 3. Start the Development Environment

Start all services with file synchronization:
```shell
mutagen-compose up -d
```

This will:
- Start a WordPress container accessible at http://localhost:8080 or your configured port
- Start a MariaDB database container
- Create persistent volumes for WordPress files and database data
- Automatically set up real-time file synchronization between your local wordpress/ directory and the container

### 4. Access Your WordPress Site

- WordPress Frontend: http://localhost:8080
- WordPress Admin: http://localhost:8080/wp-admin
- Database: localhost:3306 accessible from your host machine

## File Synchronization

This project uses Mutagen for real-time two-way file synchronization between your local wordpress/ directory and the WordPress container. The synchronization is automatically configured and starts when you run mutagen-compose up.

### Synchronization Features
- Real-time updates: Changes made locally are immediately reflected in the container
- Proper permissions: Files are automatically assigned correct ownership www-data:www-data
- Smart filtering: Ignores cache files, logs, node_modules, and other non-essential files
- Bidirectional sync: Changes in the container are reflected locally

### Managing Synchronization

Check sync status
mutagen sync list

View sync details and monitor changes
mutagen sync monitor

Force synchronization if needed
mutagen sync flush

## Project Structure
```
project/
├── wordpress/          # WordPress files auto-synced with container
├── .env                # Environment variables not in git
├── .env.dist           # Environment template
├── docker-compose.yaml # Services configuration with Mutagen sync
├── .gitignore          # Git ignore rules
└── README.md           # This file
```
## Development Workflow

1. Start the environment: mutagen-compose up -d
2. Develop: Edit files in the wordpress/ directory - changes sync automatically
3. Access site: Visit http://localhost:8080
4. Stop when done: mutagen-compose down

## Available Commands

### Service Management

Start services with sync
```shell
mutagen-compose up -d
```

Stop services and sync
```shell
mutagen-compose down
```

Restart services
```shell
mutagen-compose restart
```

View logs
```shell
mutagen-compose logs -f
```

View logs for specific service
```shell
mutagen-compose logs -f wordpress
mutagen-compose logs -f db
```
### Container Access

Access WordPress container shell
```shell
mutagen-compose exec wordpress bash
```

Access database container shell
```shell
mutagen-compose exec db bash
```

### Database Management

Connect to MySQL/MariaDB
```shell
mutagen-compose exec db mysql -u wordpress -p wordpress
```

Create database backup
```shell
mutagen-compose exec db mysqldump -u root -p wordpress > backup.sql
```

Restore database backup
```shell
mutagen-compose exec -T db mysql -u root -p wordpress < backup.sql
```

### Service Status

Check running services
```shell
mutagen-compose ps
```

View service configuration
```shell
mutagen-compose config
```

## Troubleshooting

### Common Issues

1. Mutagen Compose not found: Ensure mutagen-compose is installed and in your PATH
2. Port conflicts: If port 8080 is in use, change HTTP_PORT in your .env file
3. Sync issues: Check mutagen sync list and restart with mutagen-compose restart
4. Permission issues: Mutagen handles permissions automatically, but ensure your local wordpress/ directory is writable

### Sync-Related Issues

List all sync sessions
```shell
mutagen sync list
```

Terminate problematic sync sessions
```shell
mutagen sync terminate session-id
```

Check for sync conflicts and status
```shell
mutagen sync monitor
```

### Reset Everything

To completely reset your development environment:
```shell
mutagen-compose down -v  # Stops services, removes volumes, and terminates sync
mutagen-compose up -d    # Recreates everything with fresh sync
```

Warning: This will delete all your WordPress data and database content.

### Emergency Sync Reset

If sync becomes corrupted:
```shell
mutagen sync terminate --all  # Stop all sync sessions
mutagen-compose down          # Stop services
mutagen-compose up -d         # Restart with fresh sync
```
## Why Mutagen Compose is Required

This development environment is built specifically around Mutagen Compose to provide:

- Seamless integration: Native Docker Compose functionality with built-in file synchronization
- Instant feedback: See changes immediately without container rebuilds
- Native performance: Files are properly optimized for container filesystem
- Proper permissions: Automatic handling of www-data ownership
- Development efficiency: Work with your preferred local tools while running in a containerized environment

Important: This project is designed to work exclusively with mutagen-compose. Regular docker-compose will not provide the file synchronization required for proper development workflow.

## Contributing

1. Make changes in the wordpress/ directory changes sync automatically
2. Test your changes locally at http://localhost:8080
3. Commit and push your changes

## Support

- WordPress: WordPress documentation
- Docker: Docker documentation
- Mutagen Compose: Mutagen Compose documentation