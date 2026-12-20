# Energy implications of data centers
This repository contains code that explores the energy implication of data centers, focusing on the state of Georgia as a case study. The associated blog post can be found [here](https://judyjwxie.github.io/blog/data-center-energy/).

## Analysis overview
The Juputer Notebooks contain three pieces of analysis:

`plot_electricity_demand.ipynb` uses FERC Form 714 data compiled by the [Public Utility Data Liberation (PUDL) Project](https://data.catalyst.coop/preview/pudl/core_ferc714__yearly_planning_area_demand_forecast) to highlight how much recent demand forecasts deveated from historical demand forecasts.

`plot_electricity_profile.ipynb` uses EIA [Form 860](https://www.eia.gov/electricity/data/eia860/) and [Historical State Data](https://www.eia.gov/electricity/data/state/) to visualize the capacity expansion and generation profile by technology.

`compare_capacity_growth.ipynb` uses data center capacity and generation estimates from the EPRI [Powering Intelligence report](https://powering-intelligence.epri.com/nominal-capacity.html). It compares data center growth with historical growth rates of solar, nuclear, and natural gas. 