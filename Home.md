# Welcome to the lightning development wiki!

This is mainly a TODO List for our upcoming version:

# Aiming for next release (0.9.3 freeze ~2021.1.10):

## Specification

- Offers (@rustyrussell)
- Dual funding draft published (@niftynei)

## Implementation

- Offers first draft (@rustyrussell)
- Track HM invoices paid with secrets included (@rustyrussell)
- Switch all routing to use common/gossmap (@rustyrussell)
- Random routing implementation (@rustyrussell)
- Avoid 100-block rewind on startup (@rustyrussell)
- Shepherd for pending transactions (@rustyrussell)
- ~Dual funding draft impl with multifundchannel support (@niftynei)~
- Dual funding RBF support (@niftynei)
- Dual funding PoDLE implementation (@niftynei)


# Aspirational:

## Specification

## Implementation

- A friendlier hsmtools (descriptors, ..) (@darosior)
- Decommission as shipped C plugin [#3550](https://github.com/ElementsProject/lightning/issues/3550) (@m-schmoock)


# Shipped in v0.9.2:
- Plugin hook determinate order [#4005](https://github.com/ElementsProject/lightning/issues/4005) (@m-schmoock)
  - Addressed by [#4168](https://github.com/ElementsProject/lightning/pull/4168) (@rustyrussell)
- Add 'reason' to `channel_state_changed` hook [#4027](https://github.com/ElementsProject/lightning/issues/4027) (@m-schmoock)
  - Addressed by [#4126](https://github.com/ElementsProject/lightning/pull/4126)
- Add a `getoutputdescriptor [xpriv=false]` command to the `hsmtool` (@darosior) https://github.com/ElementsProject/lightning/pull/4171
- Fuzz testing coverage (@darosior)
- Dual funding draft impl behind experimental features flag (@niftynei)