# Noob Dash 🚀

**Modern Cloud Hosting Control Panel with LXC Container Virtualization**

![Noob Dash](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)

---

## Features

### 🎮 User Features
- **LXC Container Management** - Create, start, stop, restart, and delete containers
- **Web Terminal** - Full-featured xterm.js terminal access
- **VNC Desktop** - Browser-based noVNC desktop access
- **Resource Monitoring** - Real-time CPU, RAM, and disk usage graphs
- **Coin Economy** - Earn coins through AFK, ads, referrals, and daily rewards
- **Resource Store** - Purchase RAM, CPU, disk, and server slots

### 🔐 Authentication
- Email/Password login & registration
- OAuth support (Google, Discord, GitHub, +20 providers)
- JWT authentication with refresh tokens
- Password reset via email
- API key authentication

### 💰 Economy System
- AFK earning (timer-based rewards)
- Ad-based earning (Linkvertise integration)
- Referral system with bonuses
- Daily login rewards with streak bonuses
- Anti-abuse protection

### 🛠️ Admin Panel
- User management (ban, promote, add coins)
- Server management across all nodes
- Node management and monitoring
- Coupon code creation and management
- Activity logs and audit trail

### 🔒 Security
- Rate limiting (Redis-based)
- Input validation
- Secure container isolation
- Token-based access for terminal/VNC
- Anti-abuse system

---

## Tech Stack

### Backend
- **Node.js** with Express.js
- **Prisma ORM** for database operations
- **MariaDB** for data persistence
- **Redis** for caching and queues
- **Socket.IO** for WebSocket communication
- **Passport.js** for OAuth authentication

### Frontend
- **Next.js 14** (React Framework)
- **Tailwind CSS** for styling
- **Zustand** for state management
- **Chart.js** for graphs
- **xterm.js** for terminal
- **noVNC** for VNC access

### Infrastructure
- **LXC** for container virtualization
- **Node Agent** for secure LXC operations
- **Nginx** reverse proxy support

---

## Quick Start

### Prerequisites
- Node.js >= 18.0.0
- MariaDB >= 10.6
- Redis >= 6.0
- LXC >= 5.0 (for container nodes)

### Installation

```bash
# Clone repository
git clone https://github.com/your-org/noob-dash.git
cd noob-dash

# Install dependencies
npm run install:all

# Setup configuration
cp backend/config.yml.example backend/config.yml
# Edit config.yml with your settings

# Setup database
cd backend
npx prisma migrate dev
npx prisma db seed

# Start development servers
cd ..
npm run dev
```

### Default Credentials
- **Email:** admin@noobdash.com
- **Password:** Admin123!@#

**⚠️ Change the admin password immediately!**

---

## Project Structure

```
noob-dash/
├── backend/
│   ├── src/
│   │   ├── config/          # Configuration loaders
│   │   ├── controllers/     # Route controllers
│   │   ├── middleware/      # Express middleware
│   │   ├── routes/          # API routes
│   │   ├── services/        # Business logic
│   │   ├── websocket/       # WebSocket handlers
│   │   ├── agents/          # Node agent scripts
│   │   └── index.js         # Entry point
│   ├── prisma/
│   │   ├── schema.prisma    # Database schema
│   │   └── seed.js          # Database seeder
│   └── config.yml.example   # Configuration template
├── frontend/
│   └── src/
│       ├── app/             # Next.js pages
│       ├── components/      # React components
│       ├── lib/             # Utilities and API client
│       ├── stores/          # Zustand stores
│       └── styles/          # CSS styles
└── docs/
    └── DEPLOYMENT.md        # Deployment guide
```

---

## API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register new user |
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/auth/logout` | Logout |
| POST | `/api/v1/auth/refresh` | Refresh token |
| POST | `/api/v1/auth/password/reset` | Request password reset |

### Servers
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/servers` | List user's servers |
| POST | `/api/v1/servers` | Create server |
| GET | `/api/v1/servers/:id` | Get server details |
| PUT | `/api/v1/servers/:id` | Update server |
| DELETE | `/api/v1/servers/:id` | Delete server |
| POST | `/api/v1/servers/:id/start` | Start server |
| POST | `/api/v1/servers/:id/stop` | Stop server |
| POST | `/api/v1/servers/:id/restart` | Restart server |

### Economy
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/economy/afk` | Claim AFK reward |
| POST | `/api/v1/economy/daily` | Claim daily reward |
| POST | `/api/v1/economy/ad` | Claim ad reward |
| GET | `/api/v1/economy/referrals` | Get referral info |

### Store
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/store` | List store items |
| POST | `/api/v1/store/:id/purchase` | Purchase item |

### Coupons
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/coupons/redeem` | Redeem coupon |

### Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/admin/stats` | Dashboard stats |
| GET | `/api/v1/admin/users` | List all users |
| PUT | `/api/v1/admin/users/:id` | Update user |
| GET | `/api/v1/admin/servers` | List all servers |
| GET | `/api/v1/admin/coupons` | List coupons |
| POST | `/api/v1/admin/coupons` | Create coupon |

---

## Configuration

See `backend/config.yml.example` for all configuration options:

```yaml
app:
  name: "Noob Dash"
  url: "http://localhost:3000"
  port: 4000

database:
  host: "localhost"
  port: 3306
  name: "noob_dash"
  user: "noob_dash"
  password: "secure-password"

redis:
  host: "localhost"
  port: 6379

jwt:
  secret: "generate-a-secure-random-string"

economy:
  afk:
    coins_per_minute: 1
    max_daily: 500
  referral:
    bonus_for_referrer: 500
    bonus_for_referee: 250
  daily_login:
    base_reward: 100
    streak_bonus: 50
```

---

## Screenshots

### Dashboard
Modern dashboard with server overview, resource usage graphs, and quick actions.

### Server Management
Create and manage LXC containers with customizable resources.

### Web Terminal
Full xterm.js terminal access directly in your browser.

### VNC Desktop
Browser-based desktop access using noVNC.

---

## Development

### Running Tests
```bash
cd backend
npm test
```

### Code Style
```bash
npm run lint
```

### Database Commands
```bash
# Generate Prisma client
npx prisma generate

# Create migration
npx prisma migrate dev --name migration_name

# Reset database
npx prisma migrate reset

# Open Prisma Studio
npx prisma studio
```

---

## Deployment

See [DEPLOYMENT.md](docs/DEPLOYMENT.md) for complete deployment instructions including:
- Production setup
- Nginx configuration
- SSL certificates
- LXC node configuration
- Security hardening

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## Security

- Never commit sensitive information (passwords, API keys)
- Use environment variables for secrets
- Enable HTTPS in production
- Regularly update dependencies
- Review security advisories

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## Support

- **Documentation:** https://docs.noobdash.com
- **Issues:** https://github.com/your-org/noob-dash/issues
- **Discord:** https://discord.gg/noobdash

---

## Acknowledgments

- [LXC](https://linuxcontainers.org/) for container virtualization
- [xterm.js](https://xtermjs.org/) for terminal emulation
- [noVNC](https://novnc.com/) for VNC access
- [Next.js](https://nextjs.org/) for the React framework
- [Prisma](https://prisma.io/) for database ORM
