The `boldhumanoid` agent uses a central store for all data objects, called `AgentState`.

The `AgentState` class is a single place for state to be shared between all of the threads/modules. Anyone can store `StateObject` subclass instances in there, and anyone can try to read one out. There's only one object of each type in there at a time, so there's only one `CameraFrameState`, one `AgentFrameState`, one `HardwareState` and so on.

For example:

    auto hardwareState = AgentState::get<HardwareState>();

Code is free to subscribe to updates when a particular type of `StateObject` is updated. This is what `StateObserver` subclasses do, and many simple activities can simply be modelled using observers.

    AgentState::registerObserver<HardwareState>(myObserver);

---

This document lists all `StateObject` subclasses and their properties. This information is used internally within the agent, and also made available to remote debuggers.

**NOTE** this is, as was inevitable, out of date now.

----

# CameraFrameState

* `getBallPosition(): Vector2f`
* `getObservedLinePositions(): vector<LineSegment2i>`
* `getGoalPositions(): vector<Vector2f>`
* `isBallVisible(): bool`

----

# AgentFrameState

* `getBallPosition(): Vector3d`
* `getObservedLinePositions(): vector<LineSegment3d>`
* `getGoalPositions(): vector<Vector3d>`
* `isBallVisible(): vector<Vector3d>`

----

# WorldFrameState

* `getPosition(): AgentPosition`
* `getBallPosition(): Vector3d`
* `getObservedLinePositions(): vector<LineSegment3d>`
* `getGoalPositions(): vector<Vector3d>`
* `isBallVisible(): vector<Vector3d>`

----

# HardwareState

* `getCM730State(): CM730Snapshot`
* `getMX28State(unsigned jointId): MX28Snapshot`

----

# BodyState

* `getTorso(): Limb`
* `getLimb(string name): Limb`
* `getJoint(unsigned jointId): Joint`
* `getTorsoHeight(): double`

### Limb : BodyPart

* `id: unsigned`
* `name: string`
* `transform: Affine3d`
* `weight: double`
* `relativeWeight: double`
* `size: Vector3d`
* `joints: vector<Joint>`

### Joint : BodyPart

* `id: int`
* `name: string`
* `transform: Affine3d`
* `angle: double`
* `bodyPart: BodyPart`
* `anchors: pair<Vector3d,Vector3d>`
* `getAxisVec(): Vector3d`

----

# AlarmState

* `getAlarmLed(unsigned jointId): MX28Alarm`

----

# GameState

* `getSecondsRemaining(): int`
* `getPlayMode(): PlayMode`
* `getPlayModeString(): string`
* `getVersion(): uint32`
* `getPlayersPerTeam(): uint8`
* `isFirstHalf(): bool`
* `getNextKickOffTeamNumber(): uint8`
* `isPenaltyShootout(): bool
* `isOvertime(): bool`
* `getSecondsSinceLastDropIn(): uint8`
* `getLastDropInTeamNumber(): uint8`
* `teamInfo1(): TeamInfo`
* `teamInfo2(): TeamInfo`

### TeamInfo

* `getTeamNumber(): uint8`
* `isBlueTeam(): uint8`
* `getScore(): uint8`
* `getPlayer(uint8 index): PlayerInfo`

### PlayerInfo

* `hasPenalty(): bool`
* `getPenaltyType(): PenaltyType`
* `getPenaltyTypeString(): string`
* `getSecondsUntilPenaltyLifted(): uint16`

----

# OptionTreeState

* `getRanOptions(): OptionList`

----

# ParticleState

* `getParticles(): vector<Particle>`