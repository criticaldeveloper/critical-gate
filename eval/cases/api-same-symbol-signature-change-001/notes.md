Generalized from repeated Tamagotchi 2.10.1 API-surface findings. The existing `PetStage`
symbol remains exported while gaining an optional internal application prop. Declaration identity
must be matched before deciding whether a signature change is policy-relevant; it must not appear
as independent removed and added exports.
