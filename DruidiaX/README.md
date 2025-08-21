# DruidiaX 🌲✨

**A Mystical DeFi Protocol on Stacks Blockchain**

DruidiaX is an enchanted decentralized finance protocol that transforms traditional staking into a magical journey through an ancient forest sanctuary. Channel the power of nature spirits, weave essence through sacred rituals, and earn starlight rewards in this immersive blockchain experience.

## 🌟 Overview

DruidiaX reimagines DeFi through the lens of mystical forest magic, where users become druids managing essence pools, participating in sacred rituals, and ascending through spirit tiers to unlock greater rewards and abilities.

### Key Features

- **🧙‍♂️ Spirit Tier System**: Progress from Woodland Sprite to Ancient Treant
- **⭐ Starlight Rewards**: Tiered reward mechanism with nature harmony multipliers
- **🌙 Sacred Rituals**: Community governance through mystical ceremonies
- **🌿 Nature Bonds**: Mentorship system with bonus rewards
- **🕯️ Circle Channeling**: Collaborative energy pooling for ritual outcomes
- **⚡ Emergency Systems**: Timelock protection mechanisms

## 🎯 Core Mechanics

### Spirit Tiers & Essence Requirements

| Spirit Tier | Minimum Essence | Nature Harmony | Special Abilities |
|-------------|----------------|----------------|------------------|
| **Woodland Sprite** | 100 STX | 1.0x multiplier | Basic essence weaving |
| **Forest Guardian** | 1,000 STX | 1.25x multiplier | Sacred ritual creation |
| **Ancient Treant** | 10,000 STX | 1.5x multiplier | Maximum nature power |

### Core Functions

#### 🌱 Essence Weaving (Staking)
```clarity
(weave-forest-essence amount)
```
- Stake STX to join the mystical ecosystem
- Minimum: 100 STX (Woodland Sprite tier)
- Automatically determines and assigns spirit tier
- Contributes to total sanctuary essence

#### 🍃 Essence Unweaving (Unstaking)
```clarity
(unweave-forest-essence amount)
```
- Withdraw staked STX from your essence pool
- Sacred Grove Slumber: 100-block cooldown between withdrawals
- Maintains tier status based on remaining essence

#### ⭐ Starlight Calculation (Rewards)
```clarity
(calculate-starlight-yield druid)
```
- Rewards calculated based on:
  - Your essence pool share
  - Spirit tier multiplier
  - Current moonlight cycle distribution
- Higher tiers receive proportionally greater rewards

## 🌙 Sacred Ritual System

### Creating Rituals
Only Forest Guardians and Ancient Treants can inscribe sacred rituals:

```clarity
(inscribe-sacred-ritual "Ancient words of power...")
```

- Duration: ~10 days (1,440 blocks)
- Creates community decision-making opportunities
- Enables circle channeling participation

### Circle Channeling
Participate in active rituals by channeling light or shadow energy:

```clarity
(channel-circle-energy ritual-id light-or-shadow)
```

- One-time participation per ritual
- Contribution based on your nature power
- Influences ritual outcomes through energy balance

## 🤝 Nature Bond System

### Mentorship Mechanics
```clarity
(weave-nature-bond mentor-address)
```

- Apprentices can bond with mentors
- Bonus calculated as 1% of total sanctuary essence
- Creates lasting relationships within the druid community
- Enhances reward potential for both parties

## 🛡️ Security Features

### Sacred Grove Protection
- **Withdrawal Cooldown**: 100 blocks between essence unweaving
- **Emergency Hibernation**: Forest Elder can initiate 24-hour timelock
- **Tiered Access**: Higher-tier functions require minimum essence commitment

### Emergency Systems
```clarity
(initiate-emergency-wilting) ; Forest Elder only
(execute-emergency-wilting)  ; After 24-hour timelock
```

## 📊 Economic Model

### Reward Distribution
- **Pool-based**: Your share of total essence determines base rewards
- **Tier Multipliers**: Higher tiers receive enhanced rewards
- **Nature Harmony**: Bonus multipliers for advanced spirit tiers
- **Moonlight Cycles**: Regular distribution periods

### Fee Structure
- **Minimum Entry**: 100 STX (Woodland Sprite)
- **Sacred Grove Slumber**: Natural cooldown mechanism
- **No Platform Fees**: Pure mystical economics

## 🚀 Getting Started

### Prerequisites
- Stacks wallet with STX
- Understanding of Clarity smart contracts
- Appreciation for mystical forest aesthetics ✨

### Step-by-Step Guide

1. **Enter the Sanctuary**
   ```clarity
   (weave-forest-essence 100000000) ; 100 STX minimum
   ```

2. **Check Your Spirit Tier**
   - Automatically assigned based on essence amount
   - View through contract read functions

3. **Participate in Sacred Rituals**
   - Monitor active rituals
   - Channel energy to influence outcomes

4. **Form Nature Bonds**
   - Connect with mentors or apprentices
   - Earn bonus starlight rewards

5. **Harvest Starlight**
   - Calculate and claim your rewards
   - Reinvest to advance spirit tiers

## 🔧 Technical Architecture

### Smart Contract Structure
```
DruidiaX Contract
├── Constants (Spirit tiers, cooldowns, multipliers)
├── Data Variables (Global sanctuary state)
├── Data Maps (Individual druid records)
├── Core Functions (Weaving, unweaving, rewards)
├── Ritual System (Sacred ceremonies, channeling)
├── Nature Bonds (Mentorship mechanics)
└── Emergency Systems (Elder protection functions)
```

### Key Data Structures
- **Druid Essence Pools**: Individual STX stakes
- **Spirit Tiers**: Progression levels (1-3)
- **Sacred Rituals**: Community governance events
- **Nature Bonds**: Mentor-apprentice relationships
- **Circle Channeling**: Ritual participation tracking
