# DPP Bridge

**An open connector between Digital Product Passport applications and federated data spaces.**

DPP Bridge lets any Digital Product Passport (DPP) application publish, share and verify passports through a federated data space, behind one stable API. An application can start on a lightweight placeholder backend on day one, then switch brick by brick (identity, catalogue, contract negotiation, transfer, verification) to real data space components, without changing its own code.

> **Status: design phase.** This repository currently holds the project description. The API specification, the reference SDK and the first adapters will be published here as tagged releases. Issues and discussions are open from the start.

## Why

EU rules such as the Ecodesign for Sustainable Products Regulation (ESPR) and the Construction Products Regulation (CPR) will require a Digital Product Passport for millions of products. Most DPP tools today are centralised platforms that keep product data in one vendor's database, which conflicts with the sovereignty principles of European data spaces and locks small companies in.

Generic data space connectors exist, but they know nothing about passports: an application developer still has to model passports as data products, write access policies and handle credentials. DPP Bridge is the missing layer between the two.

## How it works

```
 DPP application (e.g. SIMPASS)
            │  one stable API: publish · discover · negotiate · transfer · verify
            ▼
 ┌──────────────────────── DPP Bridge ────────────────────────┐
 │  Identity │ Catalogue │ Contracts │ Transfer │ Verification │
 │     each brick runs on one of two interchangeable backends  │
 │  ┌──────────────────────┐      ┌─────────────────────────┐ │
 │  │ Placeholder backend  │ ───► │ Data space adapter      │ │
 │  │ (works on day one)   │      │ (Dataspace Protocol)    │ │
 │  └──────────────────────┘      └─────────────────────────┘ │
 └─────────────────────────────────────────────────────────────┘
            ▼
 Federated data spaces: EDC connectors, federated catalogue,
 Keycloak / OpenID4VCI, wallets, sector domains (e.g. DataWood-X)
```

**The placeholder pattern.** Companies need a passport before their sector has a data space. DPP Bridge gives them a working backend immediately and a safe migration path afterwards: each brick has a precise contract, including error states and asynchronous negotiation, and the same conformance tests run against both backends.

## Planned components

| Component | Content |
|---|---|
| Adapter interface | OpenAPI specification and a TypeScript reference SDK |
| Placeholder backend | Local identity, catalogue, contracts, transfer and proof log |
| Data space adapters | Catalogue, contract negotiation and transfer over the Eclipse Dataspace Protocol, starting with Eclipse Dataspace Components |
| Identity and credentials | DPP attestations issued with OpenID4VCI, presented with OpenID4VP, revoked with Bitstring Status List |
| Verifier | Four checks on a scanned passport: signature, recognised issuer, revocation, consistency with the declared data |
| DPP data product profile | SHACL shapes, DCAT-AP description and ODRL policy templates for the ESPR access levels (public, business partners, authorities) |
| Conformance suite | Automated tests that any adapter must pass, run in CI against the placeholder and real deployments |

## Standards

Eclipse Dataspace Protocol · DCAT-AP · ODRL · W3C Verifiable Credentials 2.0 · OpenID4VCI / OpenID4VP · Bitstring Status List · SHACL · EPCIS 2.0. The data product profile will follow the CEN/CENELEC DPP standards as they are finalised, and will be versioned so that passports already issued keep validating.

## Design principles

- **Build on existing commons.** DPP Bridge sits above generic connectors and contributes fixes upstream instead of replacing them.
- **Frugal by default.** The full stack must run on a modest single server, and its resource use will be measured and published.
- **No lock-in.** Any DPP application and any compliant data space can use it and test their interoperability with the conformance suite.

## First users

SIMPASS, a DPP application for the forest-wood and construction sectors, is the first adopter. The reference data space environment is the Data Space Lab sandbox of IMT Transfert (Institut Mines-Télécom). DataWood-X, the data space initiative of the French forest-wood sector, is the first sector domain targeted.

## Team

- [Kosmio](https://kosm.io), Montpellier, France: architecture, adapter interface, placeholder backend, DPP profile, documentation
- IMT Transfert, France: data space adapters, identity and credentials, conformance tests

## Contributing

Questions, use cases and feedback are welcome in the [issues](https://github.com/Kosmio/DPP-DS-BRIDGE/issues). If you run a data space or build a DPP application and would like to test DPP Bridge, please open an issue to tell us about your context.

## Licence

Code in this repository is released under the [European Union Public Licence v1.2](LICENSE) (EUPL-1.2). Documentation and the DPP data product profile (SHACL shapes, policy templates) are released under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC-BY-4.0).

Adapters contributed upstream to projects that use another licence, such as Eclipse Dataspace Components (Apache-2.0), follow the licence of the receiving project.
