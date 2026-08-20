# HealthFlow Frontend Claim reference module


> **HealthFlow Payer System — Egypt context**
>
> This repository is maintained under [HealthFlow Payer System](https://github.com/HealthFlow-Payer-System), an Egypt-focused health-insurance platform built on openIMIS foundations. Egypt-specific localization is applied at the assembly and module boundaries; consult the repository-specific configuration and deployment documentation for the capabilities enabled here.

This repository holds the files of the openIMIS Frontend Claim reference module.
It is dedicated to be deployed as a module of [openimis-fe_js](https://github.com/openimis/openimis-fe_js).

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/openimis/openimis-fe-medical_pricelist_js.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/openimis/openimis-fe-medical_pricelist_js/alerts/)

## Main Menu Contributions

None (Administration module providing menu entries to proxied pages for medical items and services price lists)

## Other Contributions

- `core.Boot`: `PriceListLoader`, load the price lists associated to a health facility

## Available Contribution Points

None

## Published Components

None

## Dispatched Redux Actions

- `MEDICAL_PRICELIST_LOAD_{REQ|RESP|ERR}`: loading the pricelist associated to a Health Facility

## Other Modules Listened Redux Actions

- `CLAIM_EDIT_HEALTH_FACILITY_SET`: triggering the load of the price lists (items and services) associated to a health facility

## Configurations Options

None
