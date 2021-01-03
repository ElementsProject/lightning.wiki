# c-lightning v0.9.3 planning (~2021.1.10)

## cdecker
 - [ ] Fine-tune the `pay` parameters
   - [ ] Investigate parameters with probes
   - [ ] Integrate some new findings into the routing selection (skew towards channels that are more likely to succeed)
   - [ ] Share some of the information learned across payments
 - [ ] Build a fake MPP recipient plugin and probe MPP parameters
   - [ ] Trampoline routing
 - [ ] Handle logs in a plugin instead of the in-memory log
 - [ ] Stream all logs to plugins (avoiding cycles)

## rustyrussell
- [ ] Offers
- [ ] Track HM invoices paid with secrets included
- [ ] Switch all routing to use common/gossmap
- [ ] Random routing implementation
- [ ] Avoid 100-block rewind on startup
- [ ] Shepherd for pending transactions

## niftynei
- [ ] Dual funding RBF support
- [ ] Dual funding PoDLE implementation
- [ ] no rewind at start
- [ ] balance of accounts plugin
- [ ] Interactive close?

## darosior
- [ ] Hsmtool to take passwords from stdin (https://github.com/ElementsProject/lightning/issues/4186)
- [ ] `hsm_secret` encryption and `hsmtool` cleanups
- [ ] `hsm_secret` encryption fuzz testing
- [ ] Fuzz target for all things JSON parsing

## Backlog
 - [ ] Route blinding
 - [ ] Re-anchoring / Splicing specification + implementation
 - [ ] Decommission as shipped C plugin [#3550](https://github.com/ElementsProject/lightning/issues/3550) (@m-schmoock)


# Shipped in v0.9.2:
- Plugin hook determinate order [#4005](https://github.com/ElementsProject/lightning/issues/4005) (@m-schmoock)
  - Addressed by [#4168](https://github.com/ElementsProject/lightning/pull/4168) (@rustyrussell)
- Add 'reason' to `channel_state_changed` hook [#4027](https://github.com/ElementsProject/lightning/issues/4027) (@m-schmoock)
  - Addressed by [#4126](https://github.com/ElementsProject/lightning/pull/4126)
- Add a `getoutputdescriptor [xpriv=false]` command to the `hsmtool` (@darosior) https://github.com/ElementsProject/lightning/pull/4171
- Fuzz testing coverage (@darosior)
- Dual funding draft impl behind experimental features flag (@niftynei)