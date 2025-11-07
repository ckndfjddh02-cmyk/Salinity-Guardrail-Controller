# Salinity Guardrail Controller

## Overview

The Salinity Guardrail Controller is a blockchain-based system designed for managing irrigation salinity levels using EC (Electrical Conductivity) sensors and automated flush policies. This smart contract infrastructure provides transparent, auditable guardrails that help prevent soil salinization in agricultural irrigation systems.

## Description

Irrigation salinity guardrails using EC sensors and automated flush policies. This system monitors electrical conductivity and SAR (Sodium Adsorption Ratio) levels in irrigation water and soil, providing on-chain verification and automated control policies that authorize corrective actions when salinity thresholds are exceeded.

## Architecture

The system consists of two primary smart contracts:

### 1. Salinity Oracle (`salinity-oracle.clar`)
- **Purpose**: EC and SAR telemetry ingestion with calibration staking
- **Functions**:
  - Ingest sensor readings from authorized EC sensors
  - Store electrical conductivity measurements
  - Track SAR (Sodium Adsorption Ratio) telemetry data
  - Implement calibration staking mechanisms for data accuracy
  - Maintain historical sensor data for trend analysis

### 2. Control Policy (`control-policy.clar`)
- **Purpose**: On-chain guardrails that authorize flush/blend actions
- **Functions**:
  - Define salinity threshold policies
  - Authorize automated flush operations when EC levels exceed safe limits
  - Control water blending recommendations
  - Enforce action authorization based on sensor data
  - Maintain audit trail of all policy decisions

## Use Cases

- **Agricultural Irrigation Management**: Monitor and control salinity levels in large-scale irrigation systems
- **Soil Health Protection**: Prevent long-term soil degradation due to salt accumulation
- **Automated Response**: Trigger corrective actions (flushing, blending) based on real-time sensor data
- **Compliance & Auditing**: Maintain transparent, immutable records of salinity management actions

## Technical Stack

- **Blockchain**: Stacks (using Clarity smart contracts)
- **Language**: Clarity (.clar)
- **Development Framework**: Clarinet
- **Testing**: Clarinet unit tests

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Basic understanding of Clarity smart contracts
- Node.js and npm (for testing)

### Installation

```bash
# Clone the repository
git clone https://github.com/ckndfjddh02-cmyk/Salinity-Guardrail-Controller.git

# Navigate to project directory
cd Salinity-Guardrail-Controller

# Install dependencies
npm install
```

### Running Tests

```bash
# Check contract syntax
clarinet check

# Run unit tests
clarinet test
```

## Contract Deployment

The contracts are designed to be deployed on the Stacks blockchain. Deployment configuration is available in `Clarinet.toml` for different networks:
- Devnet (local development)
- Testnet
- Mainnet

## Security Considerations

- Sensor data authenticity is protected through calibration staking
- Authorization mechanisms prevent unauthorized policy changes
- All critical actions are recorded on-chain for auditability
- Threshold values should be carefully configured based on crop requirements

## Contributing

Contributions are welcome! Please follow standard Git workflow:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Submit a pull request

## License

MIT License

## Contact

For questions or support, please open an issue in the GitHub repository.

## Acknowledgments

Built with Clarinet and the Stacks blockchain ecosystem.
