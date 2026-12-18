# RunGetMeasurements


## Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `std::string` | :heavy_check_mark: | Measurement ID. |
| `name` | `std::string` | :heavy_check_mark: | Measurement name. |
| `outcome` | `Outcome` | :heavy_check_mark: | Measurement validation result. |
| `units` | `NullableField<std::string>` | :heavy_minus_sign: | Units of measurement. Not present for multi-dimensional measurements (units are per data series). |
| `validators` | `std::optional<std::vector<RunGetValidators>>` | :heavy_minus_sign: | Structured validation rules with outcome and expected values. |
| `aggregations` | `NullableField<std::vector<RunGetAggregations>>` | :heavy_minus_sign: | Aggregations computed over this measurement. |
| `measured_value` | `std::optional<nlohmann::json>` | :heavy_minus_sign: | The actual measured value. |
| `x_axis` | `NullableField<RunGetXAxis>` | :heavy_minus_sign: | X axis of a multi-dimensional measurement. Null when it was created without one: its points are then read by index. Absent on other measurements. |
| `y_axis` | `std::optional<std::vector<RunGetYAxis>>` | :heavy_minus_sign: | Y axis series of a multi-dimensional measurement, in the order they were sent. Absent on other measurements. |
| `data_series` | `std::optional<std::vector<RunGetDataSeries>>` | :heavy_minus_sign: | Use x_axis and y_axis instead. The same series as one list: the X axis first when there is one, then the Y series. |
