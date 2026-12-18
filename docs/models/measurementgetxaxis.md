# MeasurementGetXAxis

X axis of a multi-dimensional measurement. Null when it was created without one: its points are then read by index. Absent on other measurements.

## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | `std::vector<double>` | :heavy_check_mark: | Array of numeric data points for this axis. |
| `units` | `std::optional<std::string>` | :heavy_minus_sign: | Units of this axis. |
| `name` | `NullableField<std::string>` | :heavy_minus_sign: | Name of this axis. |
| `description` | `NullableField<std::string>` | :heavy_minus_sign: | Description of this axis. |
| `validators` | `NullableField<std::vector<MeasurementGetXAxisValidators>>` | :heavy_minus_sign: | Validators for this axis. |
| `aggregations` | `NullableField<std::vector<MeasurementGetXAxisAggregations>>` | :heavy_minus_sign: | Aggregations computed over this axis. |
