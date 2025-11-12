# CyclePay - Circular Recurring Payment Automation

## Overview

CyclePay is an innovative Stacks blockchain protocol that creates perpetual payment cycles. It transforms one-time transactions into continuous, self-renewing payment loops, perfect for ongoing financial relationships that require predictable, circular payment patterns.

## 🔄 What is CyclePay?

CyclePay creates self-perpetuating payment cycles that rotate continuously, like a wheel that never stops turning. Each cycle represents an ongoing financial commitment that executes automatically at regular intervals, ensuring seamless, uninterrupted payment flows.

## ✨ Core Capabilities

- **Perpetual Cycles**: Self-renewing payment loops
- **Custom Periods**: Any rotation interval (minimum 1 day)
- **Cycle Control**: Pause, spin, or break cycles
- **Full Transparency**: Complete rotation history tracking
- **Minimal Surcharge**: Only 0.5% platform fee
- **Synchronized Operations**: Rotate multiple cycles together

## 📋 Cycle Phases

Payment cycles exist in three phases:

- **SPINNING (1)**: Active and rotating on schedule
- **PAUSED (2)**: Temporarily stopped by initiator
- **BROKEN (3)**: Permanently terminated

## 🚀 Primary Functions

### For Initiators

#### `initiate-cycle`
Creates a new perpetual payment cycle.
```clarity
(initiate-cycle beneficiary-principal transfer-quantum period-length-blocks)
```

#### `pause-cycle`
Temporarily halts a spinning cycle.
```clarity
(pause-cycle cycle-id)
```

#### `spin-cycle`
Restarts a paused cycle.
```clarity
(spin-cycle cycle-id)
```

#### `break-cycle`
Permanently terminates a cycle.
```clarity
(break-cycle cycle-id)
```

### For Platform Users

#### `rotate-cycle`
Processes a mature cycle rotation (anyone can rotate).
```clarity
(rotate-cycle cycle-id)
```

#### `synchronized-rotations`
Rotates multiple cycles in one transaction.
```clarity
(synchronized-rotations (list cycle-id-1 cycle-id-2 ...))
```

### Query Functions

- `inspect-cycle`: Get cycle details
- `inspect-initiator-cycles`: Get all cycles for an initiator
- `assess-cycle-maturity`: Check if cycle is ready to rotate
- `inspect-cycle-enumerator`: Total cycles created
- `inspect-platform-surcharge`: Current surcharge rate
- `inspect-platform-vault`: Platform vault balance

## 💡 Ideal For

- **Ongoing Services**: Continuous service subscriptions
- **Perpetual Agreements**: Long-term financial commitments
- **Circular Economies**: Community rotating savings
- **Maintenance Contracts**: Regular upkeep payments
- **Loyalty Programs**: Recurring reward distributions

## 🔧 Platform Specifications

- **Minimum Period**: 144 blocks (~1 day)
- **Platform Surcharge**: 50 basis points (0.5%)
- **Max Cycles Per Initiator**: 100
- **Synchronized Limit**: 20 cycles per transaction

## 🛡️ Security Framework

- Initiator-only cycle management
- Pre-rotation balance verification
- Phase-based operation validation
- Immutable rotation records
- Complete circular audit trail

## 📊 Cycle Data Model

Each cycle contains:
- Initiator and beneficiary principals
- Transfer quantum and period length
- Next rotation block height
- Current cycle phase
- Total quantum transferred
- Rotation cycle count
- Cycle birth timestamp

## 🎯 Getting Started

1. Deploy CyclePay contract
2. Call `initiate-cycle` with beneficiary, quantum, and period
3. Cycles mature at intervals for rotation
4. Anyone can call `rotate-cycle` when mature
5. Manage cycle lifecycle with pause/spin/break

## ⚡ Efficiency Optimization

Use `synchronized-rotations` to process multiple mature cycles in a single transaction, optimizing gas usage and execution speed.

## 🔐 Overseer Privileges

Platform overseer can:
- Calibrate platform surcharge (maximum 10%)
- Empty platform vault

## 📝 Event Publishing

CyclePay publishes events for:
- Cycle initiation
- Cycle rotation
- All events include comprehensive details and block heights

---

**Creating perpetual payment cycles on Stacks**