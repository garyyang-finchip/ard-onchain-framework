# Vendored fixtures (tests only)

Real reference contracts of the companion drafts, copied verbatim so that the adapters are exercised against the code they will meet on chain. Nothing here is part of the ERC assets.

| Directory | Source | Commit |
|---|---|---|
| `skill-token/` | github.com/garyyang-finchip/skill-token-standard — `contracts/SkillToken.sol`, `contracts/interfaces/` | 359ad64aa698c7c206bee9329a9a5ec05f12a685 |
| `task-token/` | github.com/garyyang-finchip/task-token-standard — `contracts/TaskToken.sol`, `contracts/TaskVault.sol`, `contracts/interfaces/` (ERC-165 id `0xc319d532`) | e1d0bc6504a7b7a128fabcab4640ab1e266c6a5d |
| `task-token-admission/` | github.com/garyyang-finchip/task-token-standard — `contracts/TaskToken.sol`, `contracts/TaskVault.sol`, `contracts/interfaces/` (with `ITaskAdmission.sol`) at the revision that added `admissionAuthorityOf(uint256)` (ERC-165 id `0xeff5638b`) | 9e056ef7ec2bf93eca1be23de37c5a737477e10b |
| `aid/` | github.com/garyyang-finchip/aid-standard — `assets/erc-aid/contracts/AIDRegistry.sol`, `interfaces/`, `mocks/MockIdentityRegistry8004.sol` | 32ce5f7b671fa556dffc7677229d372b318b2caf |
