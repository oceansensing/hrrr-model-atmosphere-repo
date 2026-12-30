# hrrr-model-atmosphere-repo

NOAA's High-Resolution Rapid Refresh (HRRR) at 3 km over the lower 48 United States, as gridded data for the oceansensing.org ocean map: the radar reflectivity it forecasts, the precipitation rate, wind gusts, visibility, the 2 m air temperature and dew point, how warm it feels, the cloud ceiling above the ground, smoke near the ground, convective available potential energy, the depth of snow on the ground and the 10 m wind, hourly from a day behind to two days ahead.

Updated hourly.

## Sources and credits

NOAA High-Resolution Rapid Refresh (HRRR) Model, from NOAA's open data on AWS, registry entry <https://registry.opendata.aws/noaa-hrrr-pds/>. The data here is not original, unaltered NOAA data: it is laid on a grid of 0.03° and rounded, the ceiling's height is taken from the model's ground, and how warm it feels is worked out here from the model's temperature, dew point and wind, and is not a NOAA product.
