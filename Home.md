
# DAC Marketplace Wiki

Welcome to the comprehensive wiki for DAC Marketplace - a Web3 platform combining real estate management, DAO governance, and blockchain technology.

## Table of Contents

1. [Getting Started](#getting-started)
2. [User Guide](#user-guide)
3. [Developer Documentation](#developer-documentation)
4. [API Reference](#api-reference)
5. [Smart Contracts](#smart-contracts)
6. [Architecture Overview](#architecture-overview)
7. [Deployment Guide](#deployment-guide)
8. [Contributing](#contributing)
9. [Troubleshooting](#troubleshooting)
10. [FAQ](#faq)

## Getting Started

### What is DAC Marketplace?

DAC Marketplace is a decentralized autonomous collective (DAC) platform that combines:
- **Property Management**: AI-powered real estate listings and valuations
- **DAO Governance**: Community-driven decision making
- **Task Marketplace**: Property-related service marketplace
- **RWA Tokenization**: Real World Asset tokenization framework
- **AI Integration**: Smart contract generation and legal analysis

### Quick Start

1. **Access the Platform**: Visit your deployed instance or run locally
2. **Connect Wallet**: Use the wallet connection feature for Web3 functionality
3. **Create Account**: Register with email or connect existing wallet
4. **Explore Features**: Browse properties, participate in governance, or list tasks

### System Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Web3 wallet (MetaMask, WalletConnect compatible)
- Internet connection

## User Guide

### Authentication & Profiles

#### Dual Authentication System
The platform supports both traditional and Web3 authentication:

- **Traditional Auth**: Email/password registration
- **Web3 Auth**: Wallet connection (MetaMask, WalletConnect)
- **Hybrid Mode**: Link both authentication methods

#### Profile Management
- Complete your profile with personal information
- Upload avatar and contact details
- Set notification preferences
- Manage privacy settings

### Property Management

#### Listing Properties
1. Navigate to "Properties" → "Create Listing"
2. Fill in property details:
   - Address and location
   - Property type and features
   - Pricing information
   - High-quality photos
3. Use AI-powered description generation
4. Get automated property valuation
5. Publish listing

#### AI-Powered Features
- **Smart Descriptions**: Generate compelling property descriptions
- **Automated Valuations**: Get market-based property valuations
- **Market Analysis**: Receive insights on local market trends

### DAO Governance

#### Creating Proposals
1. Go to "DAO" → "Create Proposal"
2. Choose proposal type:
   - Budget allocation
   - Feature requests
   - Policy changes
   - Community initiatives
3. Provide detailed description
4. Set voting parameters
5. Submit for community review

#### Voting on Proposals
- Browse active proposals
- Review proposal details and discussion
- Cast your vote (For/Against/Abstain)
- Track voting progress and results

### Task Marketplace

#### Posting Tasks
1. Navigate to "Marketplace" → "Create Task"
2. Define task requirements:
   - Task category (maintenance, inspection, etc.)
   - Budget and timeline
   - Skill requirements
   - Location preferences
3. Review and publish

#### Finding Work
- Browse available tasks by category
- Filter by location, budget, skills
- Submit proposals with quotes
- Communicate with task posters

### Membership System

#### Membership Tiers
- **Basic**: Free tier with limited features
- **Professional**: Enhanced property listing features
- **Enterprise**: Full access including AI tools
- **DAO Member**: Governance participation rights

#### Upgrading Membership
1. Visit "Profile" → "Membership"
2. Compare tier benefits
3. Select desired tier
4. Complete payment process

## Developer Documentation

### Technology Stack

#### Frontend
- **React 18**: Modern React with hooks and concurrent features
- **TypeScript**: Type safety and developer experience
- **Vite**: Fast build tool and development server
- **TailwindCSS**: Utility-first CSS framework
- **shadcn/ui**: High-quality React components
- **React Query**: Server state management
- **Wouter**: Lightweight routing

#### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web application framework
- **TypeScript**: Type-safe backend development
- **Drizzle ORM**: Type-safe database operations
- **PostgreSQL**: Primary database
- **Session Authentication**: Secure user sessions

#### Blockchain
- **Ethereum Compatible**: Works with Ethereum and L2s
- **Polygon zkEVM**: Recommended deployment network
- **ethers.js**: Ethereum library for blockchain interactions
- **Smart Contracts**: Solidity-based contracts

#### AI Integration
- **OpenAI GPT-4**: Advanced language model
- **Anthropic Claude**: Alternative AI provider
- **Custom AI Services**: Property valuation and analysis

### Project Structure

```
dac-marketplace/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/         # Application pages/routes
│   │   ├── hooks/         # Custom React hooks
│   │   ├── lib/           # Utility libraries
│   │   └── services/      # API service layers
├── server/                # Backend Node.js application
│   ├── contracts/         # Smart contract sources
│   ├── blockchain/        # Blockchain deployment scripts
│   ├── services/          # Business logic services
│   ├── middleware/        # Express middleware
│   └── grpc/             # gRPC service definitions
├── proto/                 # Protocol buffer definitions
├── tests/                 # Test suites (unit, integration, e2e)
├── scripts/              # Build and utility scripts
└── shared/               # Shared TypeScript schemas
```

### Environment Setup

#### Development Environment
```bash
# Clone repository
git clone https://github.com/your-username/ThePrometheanSociety.git
cd ThePrometheanSociety

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Start development server
npm run dev
```

#### Required Environment Variables
```env
# Database
DATABASE_URL=postgresql://username:password@host:port/database

# Authentication
SESSION_SECRET=your-secure-session-secret

# AI Services
OPENAI_API_KEY=your-openai-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key

# Blockchain (optional)
ETHEREUM_RPC_URL=your-ethereum-node-url
PRIVATE_KEY=your-deployment-private-key

# Payment Processing (optional)
STRIPE_SECRET_KEY=your-stripe-secret-key
VITE_STRIPE_PUBLIC_KEY=your-stripe-public-key
```

## API Reference

### Authentication Endpoints

#### POST /api/auth/register
Register a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

#### POST /api/auth/login
Authenticate user and create session.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

### Property Endpoints

#### GET /api/properties
Retrieve property listings with optional filtering.

**Query Parameters:**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10)
- `type`: Property type filter
- `minPrice`: Minimum price filter
- `maxPrice`: Maximum price filter
- `location`: Location search

**Response:**
```json
{
  "properties": [
    {
      "id": 1,
      "title": "Beautiful Family Home",
      "price": 450000,
      "location": "San Francisco, CA",
      "type": "Single Family",
      "bedrooms": 3,
      "bathrooms": 2,
      "squareFeet": 1800,
      "images": ["url1", "url2"],
      "createdAt": "2024-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 5,
    "totalItems": 45
  }
}
```

#### POST /api/properties
Create a new property listing.

**Request Body:**
```json
{
  "title": "Beautiful Family Home",
  "description": "A stunning 3-bedroom home...",
  "price": 450000,
  "location": "San Francisco, CA",
  "type": "Single Family",
  "bedrooms": 3,
  "bathrooms": 2,
  "squareFeet": 1800,
  "features": ["garage", "garden", "fireplace"],
  "images": ["base64image1", "base64image2"]
}
```

### DAO Governance Endpoints

#### GET /api/dao/proposals
Retrieve governance proposals.

**Query Parameters:**
- `status`: Filter by proposal status (active, passed, rejected)
- `type`: Filter by proposal type
- `page`: Page number

#### POST /api/dao/proposals
Create a new governance proposal.

**Request Body:**
```json
{
  "title": "Improve Platform UX",
  "description": "Proposal to enhance user experience...",
  "type": "feature_request",
  "requestedAmount": 50000,
  "votingDuration": 7,
  "options": ["Approve", "Reject", "Modify"]
}
```

#### POST /api/dao/vote
Cast a vote on a proposal.

**Request Body:**
```json
{
  "proposalId": 123,
  "vote": "approve",
  "comment": "I support this proposal because..."
}
```

### AI Service Endpoints

#### POST /api/ai/property-description
Generate AI-powered property description.

**Request Body:**
```json
{
  "propertyDetails": {
    "type": "Single Family",
    "bedrooms": 3,
    "bathrooms": 2,
    "squareFeet": 1800,
    "location": "San Francisco, CA",
    "features": ["garage", "garden", "fireplace"]
  }
}
```

#### POST /api/ai/property-valuation
Get AI-powered property valuation.

**Request Body:**
```json
{
  "address": "123 Main St, San Francisco, CA",
  "propertyDetails": {
    "type": "Single Family",
    "bedrooms": 3,
    "bathrooms": 2,
    "squareFeet": 1800,
    "yearBuilt": 1995
  }
}
```

## Smart Contracts

### Core Contracts

#### DAOGovernance.sol
Manages governance proposals and voting mechanisms.

**Key Functions:**
- `createProposal()`: Create new governance proposal
- `vote()`: Cast vote on proposal
- `executeProposal()`: Execute approved proposal
- `getProposal()`: Retrieve proposal details

#### PropertyEscrow.sol
Handles secure property transactions with escrow services.

**Key Functions:**
- `createEscrow()`: Initialize property escrow
- `depositFunds()`: Deposit purchase funds
- `releaseToSeller()`: Release funds to seller
- `refundToBuyer()`: Refund funds to buyer

#### PromToken.sol
Platform governance token with advanced features.

**Key Functions:**
- `transfer()`: Standard ERC20 transfer
- `delegate()`: Delegate voting power
- `snapshot()`: Create voting snapshot
- `mint()`: Mint new tokens (admin only)

#### MembershipNFT.sol
NFT-based membership system with tiered benefits.

**Key Functions:**
- `mintMembership()`: Mint membership NFT
- `upgradeTier()`: Upgrade membership tier
- `getMembershipLevel()`: Get user's membership level
- `renewMembership()`: Renew expired membership

### Contract Deployment

#### Local Development
```bash
# Compile contracts
npm run compile-contracts

# Deploy to local network
npm run deploy-local

# Run contract tests
npm run test-contracts
```

#### Testnet Deployment
```bash
# Deploy to Polygon zkEVM testnet
npm run deploy-testnet

# Verify contracts on explorer
npm run verify-contracts
```

#### Production Deployment
```bash
# Deploy to Polygon zkEVM mainnet
npm run deploy-production

# Update frontend contract addresses
npm run update-contract-addresses
```

## Architecture Overview

### System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Blockchain    │
│   (React)       │◄──►│   (Node.js)     │◄──►│   (Ethereum)    │
│                 │    │                 │    │                 │
│ • User Interface│    │ • API Routes    │    │ • Smart         │
│ • State Mgmt    │    │ • Business      │    │   Contracts     │
│ • Web3 Integration │  │   Logic         │    │ • Token Mgmt    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                        │                        │
         │              ┌─────────────────┐                │
         │              │   Database      │                │
         └──────────────►│   (PostgreSQL)  │◄───────────────┘
                        │                 │
                        │ • User Data     │
                        │ • Properties    │
                        │ • Transactions  │
                        └─────────────────┘
```

### Data Flow

1. **User Interaction**: User interacts with React frontend
2. **API Communication**: Frontend makes requests to Express backend
3. **Business Logic**: Backend processes requests and applies business rules
4. **Database Operations**: Backend reads/writes data to PostgreSQL
5. **Blockchain Integration**: Backend interacts with smart contracts for Web3 features
6. **AI Processing**: Backend calls AI services for intelligent features
7. **Response**: Results flow back through the chain to update UI

### Security Architecture

#### Authentication & Authorization
- Session-based authentication with secure cookies
- JWT tokens for API authentication
- Role-based access control (RBAC)
- Web3 wallet signature verification

#### Data Security
- Input validation and sanitization
- SQL injection prevention via ORM
- XSS protection with Content Security Policy
- HTTPS enforcement in production

#### Smart Contract Security
- Multi-signature wallet controls
- Time-locked governance changes
- Audit trail for all transactions
- Emergency pause mechanisms

## Deployment Guide

### Replit Deployment (Recommended)

1. **Fork the Project**
   - Fork the Replit project to your account
   - All dependencies will be automatically installed

2. **Configure Environment**
   - Add your environment variables in the Secrets tab:
     - `OPENAI_API_KEY`
     - `DATABASE_URL`
     - `SESSION_SECRET`

3. **Deploy**
   - Click the "Deploy" button in Replit
   - Choose your deployment settings
   - Your app will be live with a unique URL

### Manual Deployment

#### Prerequisites
- Node.js 18+ installed
- PostgreSQL database
- Domain name (optional)

#### Steps
1. **Clone Repository**
   ```bash
   git clone https://github.com/your-username/ThePrometheanSociety.git
   cd ThePrometheanSociety
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Build Application**
   ```bash
   npm run build
   ```

5. **Start Production Server**
   ```bash
   npm start
   ```

### Database Setup

#### PostgreSQL Configuration
```sql
-- Create database
CREATE DATABASE dac_marketplace;

-- Create user
CREATE USER dac_user WITH ENCRYPTED PASSWORD 'your_password';

-- Grant permissions
GRANT ALL PRIVILEGES ON DATABASE dac_marketplace TO dac_user;
```

#### Run Migrations
```bash
# Push schema to database
npm run db:push

# Seed initial data (optional)
npm run db:seed
```

## Contributing

### Development Workflow

1. **Fork Repository**
   ```bash
   git clone https://github.com/your-username/ThePrometheanSociety.git
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes**
   - Follow coding standards
   - Write tests for new features
   - Update documentation

4. **Test Changes**
   ```bash
   npm run test
   npm run test:e2e
   ```

5. **Submit Pull Request**
   - Provide clear description
   - Link related issues
   - Ensure CI passes

### Code Standards

#### TypeScript
- Use strict type checking
- Prefer interfaces over types
- Document complex functions
- Use meaningful variable names

#### React Components
- Use functional components with hooks
- Implement proper prop types
- Follow component composition patterns
- Use React.memo for performance optimization

#### Styling
- Use TailwindCSS utility classes
- Follow mobile-first responsive design
- Maintain consistent spacing and typography
- Use CSS variables for theming

### Testing

#### Unit Tests
```bash
# Run unit tests
npm run test:unit

# Run with coverage
npm run test:coverage
```

#### Integration Tests
```bash
# Run integration tests
npm run test:integration
```

#### End-to-End Tests
```bash
# Run e2e tests
npm run test:e2e
```

## Troubleshooting

### Common Issues

#### Database Connection Failed
**Symptoms:** Application fails to start with database connection error

**Solutions:**
1. Verify DATABASE_URL is correct
2. Check database server is running
3. Ensure user has proper permissions
4. Test connection manually:
   ```bash
   psql $DATABASE_URL
   ```

#### Wallet Connection Issues
**Symptoms:** Web3 wallet fails to connect

**Solutions:**
1. Ensure MetaMask is installed and unlocked
2. Check network configuration matches app
3. Clear browser cache and cookies
4. Try different wallet provider

#### AI Features Not Working
**Symptoms:** AI-powered features return errors

**Solutions:**
1. Verify OPENAI_API_KEY is set correctly
2. Check API key has sufficient credits
3. Ensure network allows OpenAI API calls
4. Try alternative AI provider (Anthropic)

#### Smart Contract Deployment Failed
**Symptoms:** Contract deployment transactions fail

**Solutions:**
1. Check network RPC URL is correct
2. Ensure wallet has sufficient gas
3. Verify contract compilation succeeded
4. Check network congestion and gas prices

### Performance Issues

#### Slow Page Loading
**Potential Causes:**
- Large bundle size
- Inefficient database queries
- Missing image optimization
- No caching strategy

**Solutions:**
1. Implement code splitting
2. Optimize database indexes
3. Use image CDN
4. Add Redis caching

#### High Memory Usage
**Potential Causes:**
- Memory leaks in React components
- Large datasets in memory
- Inefficient algorithms

**Solutions:**
1. Use React Developer Tools profiler
2. Implement pagination
3. Optimize data structures
4. Add monitoring

### Debug Mode

#### Enable Debug Logging
```bash
# Set debug environment variable
DEBUG=app:* npm run dev
```

#### Database Query Logging
```bash
# Enable Drizzle query logging
DATABASE_DEBUG=true npm run dev
```

## FAQ

### General Questions

**Q: What blockchain networks are supported?**
A: The platform is built for Ethereum-compatible networks. We recommend Polygon zkEVM for production due to low fees and high throughput.

**Q: Can I customize the platform for my own use?**
A: Yes! The platform is designed to be white-labelable. You can customize branding, features, and deployment configuration.

**Q: Is the platform open source?**
A: Yes, the platform is released under MIT license. You can fork, modify, and distribute according to the license terms.

### Technical Questions

**Q: How do I add a new AI provider?**
A: Implement the AI service interface in `server/services/ai.ts` and add configuration options.

**Q: Can I deploy on other cloud providers?**
A: Yes, the application is containerizable and can run on any Node.js-compatible hosting platform.

**Q: How do I add new smart contract functionality?**
A: Create new contracts in `server/contracts/`, update deployment scripts, and add frontend integration.

### Business Questions

**Q: What are the platform's revenue models?**
A: The platform supports multiple revenue streams including membership fees, transaction fees, tokenization services, and marketplace commissions.

**Q: How does the governance system work?**
A: The DAO governance allows token holders to create and vote on proposals affecting the platform. Voting power is proportional to token holdings.

**Q: What compliance features are included?**
A: The platform includes KYC/AML integration points, regulatory reporting capabilities, and geographic restrictions.

---

## Support

For additional support:
- 📧 Email: support@prometheansociety.com
- 💬 Discord: [Join our community](https://discord.gg/prometheansociety)
- 🐛 Issues: [GitHub Issues](https://github.com/your-username/ThePrometheanSociety/issues)
- 📖 Docs: [Additional Documentation](./DEPLOYMENT.md)

---

*Last updated: January 2025*
*Version: 1.0.0*
