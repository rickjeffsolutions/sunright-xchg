# SunRight Exchange
> Your neighbor's oak tree is a liability — we built the marketplace to prove it

SunRight Exchange is the first platform that lets homeowners, solar installers, and municipalities trade solar access easements like commodities. It ingests LiDAR elevation data and parcel records to calculate exactly how much your neighbor's proposed pergola costs you in kilowatt-hours per year. This is the platform HOA lawyers have been dreading and solar contractors have been begging for.

## Features
- Automated shading analysis with sub-parcel resolution using raw LiDAR point clouds
- Easement valuation engine calibrated against 47,000 real solar lease transactions
- Title integration that writes directly into deed records via county recorder APIs
- Full marketplace with bid/ask spread, escrow, and transfer-on-close. Real money, real property rights.
- Municipal bulk-enrollment tools for cities running solar incentive programs

## Supported Integrations
Regrid, CoreLogic, Nearmap, SolarEdge, Stripe Connect, Salesforce, EagleView, SunSpec Alliance API, TitleVault, CountySync Pro, Aurora Solar, PlotLogic

## Architecture
SunRight Exchange is built on a microservices architecture deployed on Kubernetes, with each domain — parcel ingest, shading compute, marketplace, title — running as an independently scaled service. LiDAR processing jobs run on beefy spot instances and dump results into MongoDB, which handles the full transaction and financial ledger with exactly the consistency guarantees this use case demands. Parcel geometry and easement polygon history are stored long-term in Redis, keeping spatial lookups under 40ms at any scale. The frontend is Next.js talking to a GraphQL gateway — no REST, no compromises.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.