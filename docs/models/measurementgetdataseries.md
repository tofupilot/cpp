# MeasurementGetDataSeries


## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | `std::vector<double>` | :heavy_check_mark: | Array of numeric data points for this axis. |
| `units` | `std::optional<std::string>` | :heavy_minus_sign: | Units of this axis. |
| `name` | `NullableField<std::string>` | :heavy_minus_sign: | Name of this axis. |
| `description` | `NullableField<std::string>` | :heavy_minus_sign: | Description of this axis. |
| `validators` | `NullableField<std::vector<MeasurementGetDataSeriesValidators>>` | :heavy_minus_sign: | Validators for this axis. |
| `aggregations` | `NullableField<std::vector<MeasurementGetDataSeriesAggregations>>` | :heavy_minus_sign: | Aggregations computed over this axis. |
