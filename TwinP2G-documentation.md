## Data Uploading

TwinP2G supports csv files for uploading data such as renewable energy output timeseries and network loads timeseries. The format of uploaded timeseries files is shown at the corresponding step of the TwinP2G network customization wizard, prompting and guiding the user accordingly. 

### File Format
The supported format usually comes in the form of at least two columns, one with name `'Datetime'`, and the other with name such as `'GR_wind_onshore_generation_actual'`, or `'GR_solar_generation'` for renewable generation timeseries, or `'GR_load'` for loads timeseries.

The time input format of the `'Datetime'` column must be in the form of `YYYY-MM-DD hh:mm:ss+00:00` (e.g. 2018-01-01 09:00:00+00:00). The other column of the values of the timeseries (energy production timeseries or energy load timeseries) must be in the form of float numbers, and in `MWh`. For example:
|Datetime |GR_solar_generation |
|- | -| 
|2018-04-09 05:00:00 | 0 |
|2018-04-09 06:00:00 | 1.175 |
|2018-04-09 07:00:00 | 2.55 |
|... |... | 

for renewable generation input, and:
|Datetime |GR_load |
|- | -| 
|2018-04-09 05:00:00 | 2.566 |
|2018-04-09 06:00:00 | 3.8 |
|2018-04-09 07:00:00 | 6.842 |
|... |... |

for load inputs.
The wizard then checks if at least two columns of the csv file uploaded have the names specified above, and if not, it raises a warning, prompting to upload a file with correct columns names.