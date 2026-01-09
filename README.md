A blockchain-based system for managing shared solar panel installations where multiple contributors can participate in power generation and receive proportional revenue distributions based on their contributions.

## Overview

This smart contract manages decentralized solar microgrids where participants can:

- Register as contributors with specific capacity allocations
- Track real-time energy production from solar panels
- Monitor individual and collective power generation metrics
- Receive automated revenue distributions proportional to energy contributions
- Withdraw accumulated earnings transparently
- View comprehensive microgrid performance analytics

## Core Features

### Contributor Management
- Registration with capacity stakes (measured in watts)
- Active/inactive status tracking
- Individual production monitoring
- Ownership verification and access controls

### Energy Tracking
- Real-time production logging per contributor
- Cumulative generation metrics
- Grid-wide production aggregation
- Historical data preservation

### Revenue Distribution
- Proportional allocation based on actual energy produced
- Automated calculation and distribution
- Transparent withdrawal mechanism
- Balance tracking for each participant

### Microgrid Analytics
- Total capacity monitoring
- Active contributor counts
- Grid-wide production statistics
- Individual performance metrics

## Smart Contract Architecture

The contract maintains:
- **Contributor Registry**: Maps principals to contributor profiles with capacity and production data
- **Revenue Pools**: Tracks earnings for each participant
- **Grid State**: Aggregates total capacity, production, and participant counts
- **Administrative Controls**: Contract owner permissions for critical operations

## Usage Workflow

1. **Grid Initialization**: Deploy contract with administrator designation
2. **Contributor Onboarding**: Register participants with their solar panel capacities
3. **Production Recording**: Log energy generation data per session
4. **Revenue Distribution**: Execute proportional payments based on contributions
5. **Earnings Withdrawal**: Contributors claim their accumulated revenue
6. **Analytics Access**: Query grid and individual performance data

## Technical Specifications

- Written in Clarity smart contract language
- Deployed on Stacks blockchain
- No external dependencies or trait implementations
- Pure on-chain data management
- Immutable ownership and contribution records

## Data Types

- Capacity: uint (watts)
- Energy Production: uint (watt-hours)
- Revenue: uint (micro-STX)
- Status: boolean (active/inactive)

## Security Considerations

- Owner-only functions for sensitive operations
- Contributor authentication for withdrawals
- Input validation on all public functions
- Overflow protection on arithmetic operations
- Status checks before state modifications

## Development

Built with Clarinet CLI for Stacks blockchain development.

### Commands

```bash
# Check contract syntax
clarinet check

# Run test suite
clarinet test

# Deploy to devnet
clarinet integrate
```

## License

MIT
