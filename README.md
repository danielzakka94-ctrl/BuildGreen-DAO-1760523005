# BuildGreen DAO 🌱🏗️

## Overview

BuildGreen DAO is a decentralized autonomous organization focused on crowdfunding sustainable and eco-friendly construction projects. The platform enables communities to propose, fund, and manage green building initiatives through transparent blockchain-based governance and funding mechanisms.

## Mission

To accelerate the adoption of sustainable building practices by democratizing access to funding for eco-friendly construction projects while ensuring community oversight and environmental impact accountability.

## System Architecture

The BuildGreen DAO consists of two main smart contracts:

### 1. Crowdfunding Contract (`crowdfunding.clar`)
- **Project Creation**: Allows users to propose new green building projects
- **Funding Management**: Handles STX contributions from backers
- **Milestone Tracking**: Manages project phases and fund releases
- **Refund System**: Enables refunds if projects don't reach funding goals
- **Project Verification**: Tracks eco-certification and sustainability metrics

### 2. Governance Contract (`governance.clar`)  
- **DAO Membership**: Manages member registration and voting power
- **Proposal System**: Handles voting on project approvals and policy changes
- **Reputation System**: Tracks member contributions and voting history
- **Community Oversight**: Enables collective decision-making on project disputes

## Key Features

### 🎯 **Project Funding**
- Set funding goals and deadlines for green building projects
- Accept STX contributions from the community
- Automatic fund release based on milestone completion
- Built-in refund mechanism for failed projects

### 🗳️ **Democratic Governance**
- Member-based voting system for project approvals
- Reputation-weighted voting power
- Transparent proposal and voting process
- Community dispute resolution

### 🌿 **Sustainability Focus**
- Eco-certification requirements for all projects
- Carbon footprint tracking and reporting
- Green material usage verification
- Environmental impact scoring

### 💰 **Financial Transparency**
- Public fund tracking and allocation
- Milestone-based fund release
- Transparent fee structure
- Automated refund processing

## Contract Functions

### Crowdfunding Contract
- `create-project`: Create a new funding campaign
- `contribute-funds`: Contribute STX to a project
- `complete-milestone`: Mark project milestone as complete
- `release-funds`: Release funds after milestone completion
- `request-refund`: Request refund for failed projects
- `get-project-info`: Retrieve project details and status

### Governance Contract
- `register-member`: Join the DAO community
- `create-proposal`: Submit new proposals for voting
- `cast-vote`: Vote on active proposals
- `execute-proposal`: Execute approved proposals
- `update-reputation`: Update member reputation scores
- `get-voting-power`: Check member's voting power

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm
- Stacks wallet for testing

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd BuildGreen
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

### Usage Example

#### Creating a New Project
```clarity
(contract-call? .crowdfunding create-project 
  "Solar Community Center" 
  "Building a community center with 100% renewable energy" 
  u1000000  ;; 1000 STX funding goal
  u144      ;; 144 blocks deadline (~24 hours)
  "LEED-Platinum")
```

#### Contributing to a Project
```clarity
(contract-call? .crowdfunding contribute-funds u1 u100000) ;; Contribute 100 STX to project #1
```

#### Voting on Proposals
```clarity
(contract-call? .governance cast-vote u1 true) ;; Vote yes on proposal #1
```

## Project Structure

```
BuildGreen/
├── contracts/
│   ├── crowdfunding.clar      # Main crowdfunding logic
│   └── governance.clar        # DAO governance system
├── tests/
│   ├── crowdfunding_test.ts   # Crowdfunding contract tests
│   └── governance_test.ts     # Governance contract tests
├── settings/
│   ├── Devnet.toml           # Development network settings
│   ├── Testnet.toml          # Testnet settings
│   └── Mainnet.toml          # Mainnet settings
├── Clarinet.toml             # Project configuration
├── package.json              # Node.js dependencies
└── README.md                 # This file
```

## Environmental Impact Categories

Projects are categorized by their environmental benefits:

- **🌟 Carbon Neutral**: Net-zero carbon footprint buildings
- **♻️ Circular Economy**: Buildings using recycled/upcycled materials  
- **💧 Water Conservation**: Rainwater harvesting and greywater systems
- **🌱 Biodiversity**: Green roofs and living walls
- **⚡ Energy Efficiency**: High-performance building envelopes
- **🏡 Affordable Housing**: Sustainable low-income housing solutions

## Governance Model

### Voting Power Calculation
- Base voting power: 1 vote per member
- Reputation multiplier: 1.0x - 3.0x based on contribution history
- Project creation bonus: +0.5x voting power
- Long-term member bonus: +0.1x per 1000 blocks of membership

### Proposal Types
1. **Project Approval**: Approve new funding campaigns
2. **Policy Changes**: Modify DAO operating parameters
3. **Fund Allocation**: Approve emergency fund usage
4. **Member Actions**: Handle disputes and sanctions

## Security Features

- **Multi-signature fund release**: Requires governance approval for large amounts
- **Time-locked proposals**: Minimum voting period before execution
- **Reputation-based limits**: New members have reduced proposal/funding limits
- **Emergency controls**: Ability to pause contracts in case of issues

## Roadmap

### Phase 1 (Current)
- ✅ Core crowdfunding functionality
- ✅ Basic governance system
- ✅ Project milestone tracking

### Phase 2 (Planned)
- 🔄 Integration with environmental certification APIs
- 🔄 Mobile app for project monitoring
- 🔄 Cross-chain funding support

### Phase 3 (Future)
- 📋 AI-powered project impact assessment
- 📋 Carbon credit trading integration
- 📋 Global expansion and multi-language support

## Contributing

We welcome contributions from the community! Please see our contributing guidelines and code of conduct for more information.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue in this repository
- Join our Discord community
- Follow us on Twitter @BuildGreenDAO

---

*Building a sustainable future, one block at a time.* 🌍