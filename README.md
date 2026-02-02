# Database Query Skill for Clawdbot

A powerful Clawdbot skill that enables database querying with automatic SSH tunnel management. Perfect for accessing databases behind SSH tunnels with zero manual tunnel management.

## 🚀 Features

- **Automatic SSH Tunnel Management**: Establishes and closes SSH tunnels automatically
- **Multiple Database Support**: Configure and query multiple databases from a single config
- **Flexible Connection**: Direct connections or SSH-tunneled connections
- **Easy Configuration**: Simple JSON-based configuration
- **Clean Resource Management**: Automatic tunnel cleanup prevents resource leaks

## 📋 Requirements

- Python 3.6+
- MySQL client (`mysql` command)
- SSH client (usually pre-installed)

### Install Dependencies

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install mysql-client

# macOS
brew install mysql-client

# CentOS/RHEL
sudo yum install mysql
```

## 🔧 Installation & Setup

### 1. Install the Skill

```bash
# Install via clawdhub (recommended)
clawdhub install db-query

# Or manually download and extract the skill package
```

### 2. Configure Databases

```bash
# Create config directory
mkdir -p ~/.config/clawdbot

# Copy example configuration
cp /usr/lib/node_modules/clawdbot/skills/db-query/scripts/config.example.json ~/.config/clawdbot/db-config.json

# Edit configuration
nano ~/.config/clawdbot/db-config.json
```

### 3. Configuration Format

```json
{
  "databases": [
    {
      "name": "Production User Database",
      "host": "localhost",
      "port": 3306,
      "database": "user_db",
      "user": "db_user",
      "password": "your_password_here",
      "ssh_tunnel": {
        "enabled": false
      }
    },
    {
      "name": "Staging Environment",
      "host": "localhost",
      "port": 3306,
      "database": "staging_db",
      "user": "staging_user",
      "password": "your_password_here",
      "ssh_tunnel": {
        "enabled": true,
        "ssh_host": "staging.example.com",
        "ssh_user": "deploy",
        "ssh_port": 22,
        "local_port": 3307,
        "remote_host": "localhost",
        "remote_port": 3306
      }
    }
  ]
}
```

### 4. SSH Authentication (for tunnels)

**Option 1: SSH Key Authentication (Recommended)**
```bash
# Generate SSH key
ssh-keygen -t ed25519

# Copy to remote host
ssh-copy-id deploy@staging.example.com
```

**Option 2: Password Authentication**
The skill will prompt for SSH password when needed.

## 📖 Usage

### List Configured Databases

```bash
python3 /usr/lib/node_modules/clawdbot/skills/db-query/scripts/db_query.py --list
```

### Query a Database

```bash
python3 /usr/lib/node_modules/clawdbot/skills/db-query/scripts/db_query.py \
  --database "Production User Database" \
  --query "SELECT * FROM users LIMIT 10"
```

### Custom Configuration Path

```bash
python3 /usr/lib/node_modules/clawdbot/skills/db-query/scripts/db_query.py \
  --config /path/to/custom-config.json \
  --database "Staging Environment" \
  --query "SHOW TABLES"
```

## 🎯 Command Line Options

| Option | Description |
|--------|-------------|
| `--database` | Database name/description (partial match, case-insensitive) |
| `--query` | SQL query to execute |
| `--config` | Custom config file path (default: `~/.config/clawdbot/db-config.json`) |
| `--list` | List all configured databases |
| `--help` | Show help message |

## 🏗️ How It Works

1. **Database Discovery**: Finds database by matching the provided name against config entries
2. **SSH Tunnel Setup**: If SSH tunnel is configured, automatically establishes the connection
3. **Query Execution**: Runs the SQL query using MySQL client
4. **Automatic Cleanup**: Closes SSH tunnel after query completion

## 🔒 Security Notes

- Store passwords securely in your config file
- Use SSH key authentication instead of passwords when possible
- Limit database user permissions to only what's needed
- Consider using environment variables for sensitive credentials

## 🐛 Troubleshooting

### MySQL Client Not Found
```bash
# Install MySQL client
sudo apt install mysql-client  # Ubuntu/Debian
brew install mysql-client      # macOS
```

### SSH Connection Issues
- Verify SSH credentials and host accessibility
- Check firewall rules on both local and remote machines
- Ensure local ports for tunnels are not already in use

### Database Connection Errors
- Verify database credentials and network connectivity
- Check if database server is running
- Ensure proper database permissions

## 📝 Examples

### Basic Query
```bash
python3 /usr/lib/node_modules/clawdbot/skills/db-query/scripts/db_query.py \
  --database "Production" \
  --query "SELECT COUNT(*) FROM users"
```

### Complex Query with Joins
```bash
python3 /usr/lib/node_modules/clawdbot/skills/db-query/scripts/db_query.py \
  --database "Staging" \
  --query "SELECT u.name, o.created_at FROM users u JOIN orders o ON u.id = o.user_id WHERE u.status = 'active' LIMIT 5"
```

### Database Schema Exploration
```bash
python3 /usr/lib/node_modules/clawdbot/skills/db-query/scripts/db_query.py \
  --database "Production" \
  --query "DESCRIBE users"
```

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

This skill is part of the Clawdbot ecosystem.

---

**Made with ❤️ for the Clawdbot community**
